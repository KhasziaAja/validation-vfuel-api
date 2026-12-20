### 02. High-Throughput Ingestion, Delta-Sync Cursors, and Cascading Revocation

*[日本語版 (02_streaming_revocation.ja.md)](./02_streaming_revocation.ja.md)*

**Document ID** : VFUEL-API-02

**Scope** : Public Specification (MIT License)

**Engineering Note** : AI-Assisted Structural Engineering

This document defines the transport protocols for petabyte-scale bulk data ingestion (High-Throughput V-Fuel Ingestion), stateless Change Data Capture (CDC) synchronization cursors [Hypothesis] (exactly-once delivery unresolved: `ISSUES.en.md` Issue #05), permutation-based subscriber watermarking (Patch-VF-01) [Hypothesis] (attribution under shuffling/sub-sampling unresolved: Issue #02), and the two-stage threshold revocation webhook protocol (Patch-VF-02) [Defined] (as a protocol).

--------------------------------------------------------------------------------

#### 1. High-Throughput V-Fuel Ingestion Architecture
To avoid egress bandwidth bottlenecks when streaming multi-million-record datasets to foundation model training clusters, the protocol decouples **cryptographic manifest streaming** from **content-addressable binary payload transfer**.

```text
[Validation & V-Fuel API Gateway]
  ├─ Control & Proof Plane (gRPC / HTTP2 Stream)
  │   ├─ Apache Arrow IPC RecordBatches (Receipts, Assurance_eff, Recursive SNARKs)
  │   └─ Lossless Permutation Ordering (Patch-VF-01)
  │
  └─ Data Payload Plane (Decoupled Zero-Egress Transport)
      ├─ Direct Cloud Peering (S3 / GCS / R2 Content-Addressable URIs)
      └─ Distributed P2P / IPFS Content-Addressed Storage Meshes
```

##### 1.1 Supported Wire Formats
* **Streaming Mode (`gRPC` + `Apache Arrow IPC`):** Recommended for continuous learning pipelines and real-time ETL workers. Streams columnar RecordBatch frames containing cryptographic metadata, recursive proof receipts, and content-addressable payload pointers (URI).
* **Snapshot Batch Mode (`Apache Parquet` + `Merkle-ZKP Manifest`):** Recommended for offline pre-training epochs. Delivers partitioned Parquet files accompanied by a root manifest signed by the issuing provenance oracle.

##### 1.2 Lossless Permutation Watermarking (Patch-VF-01)
To deter and, conditionally, attribute unauthorized scraping and commercial repackaging of V-Fuel corpora without altering the payload records themselves [Hypothesis] (see `ISSUES.en.md` Issue #02):
1. **Bit-Exact Payload Preservation [Defined]:** Underlying data records $r \in B$ within a batch $B$ of size $N$ are specified not to be modified, rounded, or injected with synthetic noise. (Canary records in item 3 are additional records; the delivered stream therefore differs from the original corpus by insertion and ordering, even though each original record is bit-exact.)
2. **Cryptographic Permutation Ordering:** For subscriber identity $u$ and batch session nonce $\nu$, the gateway applies a keyed pseudo-random permutation $\pi_{u, \nu}$ to the delivery order of records within the Arrow RecordBatch or Parquet row group:
$$\text{Stream}_{u}(B) = \pi_{u, \nu}(B), \quad H(\pi_{u, \nu}) \ge \log_2(N!) - \epsilon_{\text{coll}}$$
3. **Canary Seed Allocation:** Each subscriber stream includes a deterministic subset of valid, low-frequency primary records (Canary Seeds) unique to subscriber $u$'s allocation schedule, enabling attribution — conditional on order/canary information surviving the leak [Hypothesis] — if leaked corpora appear in unauthorized third-party datasets. Attribution after adversarial shuffling or sub-sampling is unresolved (see `ISSUES.en.md` Issue #02, "Formalizing Bit-Exact Lossless Subscriber Tracing"). *(Note: Permutation key derivation and canary allocation schedules reside in [Foundry Core / Proprietary Calibration].)*

--------------------------------------------------------------------------------

#### 2. Stateless Delta-Sync Cursor Protocol (CDC)
Continual learning pipelines require deterministic synchronization of newly ingested records, assurance-level upgrades (re-distilled records promoted from Assurance Level C to Assurance Level A), and revocation state changes without duplicate ingestion or missed updates. That exactly-once property is a requirement, not an established guarantee [Hypothesis] [Not implemented]: it remains unresolved across DAG branches and network partitions (see `ISSUES.en.md` Issue #05, "Exactly-Once Consistency in Stateless CDC Cursors Across DAG Branches"). Cursor authenticity, retention/expiry of tombstones, and protection against cursor rollback are likewise not yet specified, so consumers should not rely on exactly-once semantics until Issue #05 is resolved.

##### 2.1 Hybrid Logical Clock & DAG Topological Cursor
The API encodes synchronization state into an opaque, stateless base64url cursor token (`sync_cursor`) maintained by the consumer:

```json
{
  "cursor_version": "1.0",
  "hlc_timestamp": "2026-11-27T14:30:00.128Z#0042",
  "dag_epoch": 849201,
  "tier_filter": [1, 2],
  "state_digest": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}
```

##### 2.2 Delta Event Types (`op_type`)
When polling or streaming with a valid `sync_cursor`, the gateway emits ordered delta events:

| `op_type` | Event Semantics | Consumer Pipeline Action |
| ------ | ------ | ------ |
| `INSERT` | Newly anchored V-Fuel record passing $V_{\text{fuel}}(r, t) > 0$. | Append record to active training/RAG ingestion queue. |
| `UPGRADE` | Existing record re-audited via full re-distillation audit, elevating $\text{Assurance}_{\text{eff}}$. | Re-sample or adjust loss weight $\mathcal{L}_{\text{weight}}(r, t)$ upward. |
| `QUARANTINE` | Record or ancestor reached $\text{Rev}(r, t) = 1$ (Soft-Freeze). | Immediately halt new batch sampling; hold in staging buffer. |
| `REVOKE` | Record or ancestor reached $\text{Rev}(r, t) = 2$ (HardRevoked). | Purge from storage and schedule machine unlearning / exclusion. |
| `RESTORE` | Dispute upheld ($\text{Dispute}(r) = 1$ and dispute accepted); record returned to $\text{Rev} = 0$. | Release staging hold and resume normal ingestion. |

--------------------------------------------------------------------------------

#### 3. Two-Stage Cascading Revocation Webhook (Patch-VF-02)
To neutralize adversarial "forced unlearning" (lobotomy) attacks while rapidly containing genuine data poisoning or legal deletion mandates, revocation events execute across two strictly separated phases.

```text
[Anomaly / Poisoning / Legal Deletion Signal]
                    │
                    ▼  (Signer Weight W_sig >= θ_soft)
┌───────────────────────────────────────────────────────────────────┐
│ STAGE 1: QUARANTINE (Rev = 1 / Soft-Freeze)                       │
│ - Latency target: sub-second Webhook push [Needs empirical validation] │
│ - Effect: Halts new ingestion & RAG retrieval (V_fuel -> 0)       │
│ - Constraint: MUST NOT trigger destructive model unlearning       │
└───────────────────┬───────────────────────────────────────────────┘
                    │
                    ├─── [Dispute Upheld (Dispute = 1 / Accepted)] ──► RESTORE (Rev = 0)
                    │
                    ▼  (W_sig >= θ_hard AND ΔT_escrow elapsed AND Dispute = 0)
┌───────────────────────────────────────────────────────────────────┐
│ STAGE 2: HARD REVOCATION (Rev = 2 / Cascading Lineage Purge)      │
│ - Proof: Threshold Multi-Signature + Monotonic Nonce              │
│ - Effect: Traverses Merkle-DAG downstream; invalidates all child  │
│           nodes and mandates unlearning / cryptographic shredding │
└───────────────────────────────────────────────────────────────────┘
```

##### 3.1 Webhook HTTP Payload Specification
The gateway delivers signed JSON events via HTTP POST with Ed25519 / Dilithium hybrid signatures in the `X-VFuel-Signature` header:

```json
{
  "event_id": "rev_01JDR8X9K2M4N6P8Q0R2S4T6V8",
  "protocol_version": "1.0",
  "timestamp": "2026-11-27T14:32:10.004Z",
  "monotonic_nonce": 1948273,
  "revocation_stage": "HARD_REVOKED",
  "rev_code": 2,
  "root_target_hash": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "cascade_scope": "DESCENDANTS_ALL",
  "reason_code": "POISONING_CONFIRMED",
  "threshold_proof": {
    "quorum_met": true,
    "signer_set_root": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "aggregated_signature": "base64:..."
  },
  "escrow_window": {
    "triggered_at": "2026-11-27T08:32:10.004Z",
    "finalized_at": "2026-11-27T14:32:10.004Z",
    "dispute_status": "NONE"
  }
}
```

##### 3.2 Standardized Reason Codes (`reason_code`)
* `POISONING_CONFIRMED`: Adversarial backdoor, label flip, or synthetic model-collapse contamination verified across upstream lineage.
* `PROVENANCE_FALSIFIED`: Upstream hardware or causal attestation invalidated upon post-audit inspection.
* `LEGAL_ERASURE_GDPR`: Statutory erasure request executed via record-level cryptographic key destruction (Patch-VF-05) [Hypothesis] (as to legal adequacy). Whether this satisfies statutory erasure (e.g., GDPR) is unverified (see `ISSUES.en.md` Issue #09); the code records that shredding was performed, not that legal compliance was achieved. Routing statutory erasure through threshold/escrow stages could delay it — a separate immediate path is 要判断 (to be decided).
* `QUARANTINE_PRECAUTION`: Provisional Stage 1 hold pending multi-party quorum verification.

##### 3.3 Consumer Verification & Anti-Replay Rules
Downstream consumers **MUST** enforce the following checks before executing unlearning routines:
1. **Monotonic Nonce Check:** Reject any webhook payload whose `monotonic_nonce` is less than or equal to the last processed nonce for the same `root_target_hash`.
2. **Stage Separation Enforcement:** Never execute weight-erasure or gradient-ascent unlearning upon receiving `QUARANTINE` (`rev_code: 1`). Unlearning is permitted strictly upon cryptographic verification of `HARD_REVOKED` (`rev_code: 2`).
3. **Merkle-DAG Lineage Traversal:** Consumers maintaining local lineage indexes must invalidate all descendant records $c$ where $\text{root\_target\_hash} \in \text{Ancestors}(c)$.

*(Note: Calibration values for $\theta_{\text{soft}}$, $\theta_{\text{hard}}$, and the escrow dispute duration $\Delta T_{\text{escrow}}$ are governed dynamically within [Foundry Core / Proprietary Calibration].)*

## Grounding & Verification Requirements (batch 4 B-2)

Status note (2026-12-20): the claims below remain [Hypothesis] / [Unverified]. This section does not ground them; it specifies exactly what evidence would be required before any of them may be stated as established, and cites only official sources verified on 2026-12-20. No legal conclusion is asserted.

### B2-6. Statutory erasure must not wait behind threshold/escrow stages
- Official text verified: GDPR Article 17 (right to erasure "without undue delay") in Regulation (EU) 2016/679, EUR-Lex https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679 (checked 2026-12-20). Whether cryptographic shredding satisfies erasure in a given deployment remains [Unverified] and jurisdiction-specific.
- Design requirement [Defined as a requirement; Not implemented]: statutory erasure is a separate path from toxicity revocation. (1) An erasure request authenticated by the competent authority/controller signature triggers immediate record-level key destruction, without waiting for theta_soft/theta_hard quorum or the escrow dispute window; (2) disputes about an erasure are handled after execution (audit log, receipt, and remedy), never as a pre-execution gate; (3) the anti-"forced unlearning" protections of the two-stage protocol apply to anomaly/poisoning revocation only, and must not be usable to delay a statutory mandate; (4) each erasure emits a receipt recording scope, method, and timestamp, explicitly not asserting legal compliance.
- Grounding still required: counsel review per jurisdiction of (a) shredding sufficiency, (b) residual commitments/lineage metadata linkability, (c) model-weight unlearning obligations, if any.
