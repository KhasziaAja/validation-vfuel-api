### 02. High-Throughput Ingestion, Delta-Sync Cursors, and Cascading Revocation

*[日本語版 (02_streaming_revocation.ja.md)](./02_streaming_revocation.ja.md)*

**Document ID** : VFUEL-API-02

**Scope** : Public Tier 1 Specification (MIT License)

**Engineering Note** : AI-Assisted Structural Engineering

This document defines the transport protocols for petabyte-scale bulk data ingestion (High-Throughput V-Fuel Ingestion), stateless Change Data Capture (CDC) synchronization cursors, lossless subscriber watermarking (Patch-VF-01), and the two-stage threshold revocation webhook protocol (Patch-VF-02).

--------------------------------------------------------------------------------

#### 1. High-Throughput V-Fuel Ingestion Architecture
To avoid egress bandwidth bottlenecks when streaming multi-million-record datasets to foundation model training clusters, the protocol decouples **cryptographic manifest streaming** from **content-addressable binary payload transfer**.

```text
[Validation & V-Fuel API Gateway]
  ├─ Control & Proof Plane (gRPC / HTTP2 Stream)
  │   ├─ Apache Arrow IPC RecordBatches (Receipts, Tier_eff, Recursive SNARKs)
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
To prevent unauthorized scraping and commercial repackaging of V-Fuel corpora without altering a single bit of scientific, financial, or textual payloads:
1. **Bit-Exact Payload Preservation:** Underlying data records $r \in B$ within a batch $B$ of size $N$ are never modified, rounded, or injected with synthetic noise.
2. **Cryptographic Permutation Ordering:** For subscriber identity $u$ and batch session nonce $\nu$, the gateway applies a keyed pseudo-random permutation $\pi_{u, \nu}$ to the delivery order of records within the Arrow RecordBatch or Parquet row group:
$$\text{Stream}_{u}(B) = \pi_{u, \nu}(B), \quad H(\pi_{u, \nu}) \ge \log_2(N!) - \epsilon_{\text{coll}}$$
3. **Canary Seed Allocation:** Each subscriber stream includes a deterministic subset of valid, low-frequency primary records (Canary Seeds) unique to subscriber $u$'s allocation schedule, enabling mathematical attribution if leaked corpora appear in unauthorized third-party datasets. *(Note: Permutation key derivation and canary allocation schedules reside in [Foundry Core / Proprietary Calibration].)*

--------------------------------------------------------------------------------

#### 2. Stateless Delta-Sync Cursor Protocol (CDC)
Continual learning pipelines require deterministic synchronization of newly ingested records, tier upgrades (re-distilled records promoted from Tier 3 to Tier 1), and revocation state changes without duplicate ingestion or missed updates.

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
| `UPGRADE` | Existing record re-audited via full re-distillation audit, elevating $\text{Tier}_{\text{eff}}$. | Re-sample or adjust loss weight $\mathcal{L}_{\text{weight}}(r, t)$ upward. |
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
│ - Latency: Sub-second Webhook push                                │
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
* `LEGAL_ERASURE_GDPR`: Statutory erasure request executed via record-level cryptographic key destruction (Patch-VF-05).
* `QUARANTINE_PRECAUTION`: Provisional Stage 1 hold pending multi-party quorum verification.

##### 3.3 Consumer Verification & Anti-Replay Rules
Downstream consumers **MUST** enforce the following checks before executing unlearning routines:
1. **Monotonic Nonce Check:** Reject any webhook payload whose `monotonic_nonce` is less than or equal to the last processed nonce for the same `root_target_hash`.
2. **Stage Separation Enforcement:** Never execute weight-erasure or gradient-ascent unlearning upon receiving `QUARANTINE` (`rev_code: 1`). Unlearning is permitted strictly upon cryptographic verification of `HARD_REVOKED` (`rev_code: 2`).
3. **Merkle-DAG Lineage Traversal:** Consumers maintaining local lineage indexes must invalidate all descendant records $c$ where $\text{root\_target\_hash} \in \text{Ancestors}(c)$.

*(Note: Calibration values for $\theta_{\text{soft}}$, $\theta_{\text{hard}}$, and the escrow dispute duration $\Delta T_{\text{escrow}}$ are governed dynamically within [Foundry Core / Proprietary Calibration].)*