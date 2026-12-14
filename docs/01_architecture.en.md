### 01. Egress Architecture, System Boundaries, and Defense Patches
*[日本語版 (01_architecture.ja.md)](./01_architecture.ja.md)*

**Document ID** : VFUEL-API-01  
**Scope** : Public Specification (MIT License)  
**Engineering Note** : AI-Assisted Structural Engineering

This document defines the architectural scope, non-goals, four system responsibility boundaries, five adversarial defense patches (Patch-VF-01 through Patch-VF-05), and the formal mathematical structure governing the **Validation & V-Fuel API**.

--------------------------------------------------------------------------------

#### 1. Capabilities, Non-Goals, and System Boundaries
##### 1.1 Core Capabilities (In-Scope)
* **Millisecond Real-Time Provenance Validation (Fast-Path Validation) [Hypothesis] [Needs empirical validation]:** Designed to evaluate queried record hashes against upstream cryptographic receipts and return composite validity ($V_{\text{fuel}}$) and effective assurance rank ($\text{Assurance}_{\text{eff}}$) with a target of sub-10ms latency via $O(1)$-verifier proof checking. This is a target, not a measured guarantee: prover throughput is unresolved (`ISSUES.en.md` Issue #01), and current revocation/TTL freshness requires a state lookup beyond the static folded proof.
* **High-Throughput Bulk & Streaming Ingestion (High-Throughput V-Fuel Ingestion):** Delivers multi-million-record datasets via Apache Arrow, Parquet, and gRPC streams using stateless Change Data Capture (CDC) cursors [Hypothesis] — exactly-once delivery across branches and partitions is unresolved (`ISSUES.en.md` Issue #05, "Exactly-Once Consistency in Stateless CDC Cursors") — and batched Merkle inclusion proofs.
* **Two-Stage Cascading Revocation (Cascading Revocation Webhook) [Defined] (as a protocol; Hypothesis as a protection):** Propagates threshold-multisig poisoning alerts and Merkle-DAG lineage invalidations to downstream training pipelines, separating immediate ingestion freezes (Quarantine) from confirmed unlearning directives (HardRevoked). Escrow sizing (`ISSUES.en.md` Issue #03), verifiable downstream unlearning (Issue #07), and sub-second external revocation bridging (Issue #08) remain unresolved.
* **Consumer-Side Weighting Calibration (Assurance-Level-to-Weight Mapping) [Defined] (as a format; Needs empirical validation):** Provides standardized sampling ratios and loss function weight profiles (`weight_profile.json`) parameterized by assurance level, temporal freshness, and synthetic contamination ratio. Whether the ratios and constants are well calibrated for any domain is unresolved (`ISSUES.en.md` Issue #06).
* **Lock-Free Stateless Metering (Stateless Metering & Quota) [Hypothesis] [Not implemented]:** Intended to verify verification quotas and billing credits via cryptographic API headers and zero-knowledge vouchers without central database lock contention. Lock-free signature checking does not by itself prevent concurrent voucher replay (double-spend) across edge gateways; that resistance is unresolved (`ISSUES.en.md` Issue #10, "Offline Double-Spend Resistance in Lock-Free Stateless Metering"), so quota enforcement is conditional on a replay-detection/slashing or state mechanism not yet specified.

##### 1.2 Intentional Non-Goals (Out-of-Scope)
* **No Enforcement of Internal Model Training:** The API supplies calibrated loss weight profiles, but cannot audit or enforce whether external foundation model engines actually apply those weights inside proprietary GPU clusters.
* **No Real-Time Purification of Raw Sludge:** The API operates strictly as an egress pipeline for pre-distilled V-Fuel records; it does not ingest unverified raw web scrapes for real-time auditing.
* **No Semantic, Political, or Moral Censorship:** Verification attests exclusively to physical/causal provenance and lineage integrity, never ideological alignment.
* **No Unbounded Binary Payload Hosting:** The API serves cryptographic receipts, stream manifests, and content-addressable pointers (URI), decoupling verification bandwidth from raw binary storage.
* **No Decryption of ZKP-Shielded Payloads:** Zero-knowledge proofs verify structural compliance without exposing underlying sensitive text or proprietary R&D telemetry.

##### 1.3 Four System Responsibility Boundaries
| Boundary Interface | Inside API Scope (Provider Responsibility) | Outside API Scope (External Responsibility) | Standardized I/O Contract |
| ------ | ------ | ------ | ------ |
| **① Audit vs. Distribution** <br> *(Upstream Oracle to Egress)* | High-speed indexing of signed V-Fuel receipts, bulk streaming, CDC cursor management, revocation dispatch. | Raw telemetry collection, physical alibi auditing, triple-filter distillation scoring logic. | **V-Fuel Manifest & Schema v1.0** <br> *(Ingests signed metadata receipts only)* |
| **② Provider vs. Consumer** <br> *(API Gateway to AI Engine)* | Effective assurance rank ($\text{Assurance}_{\text{eff}}$), reference `weight_profile.json`, client-side verification SDK. | Downstream training execution, hyperparameter tuning, final model inference liability. | **Validation REST/gRPC & Arrow Stream** <br> *(Consumer-enforced weighting contract)* |
| **③ Public Open vs. Foundry Core Closed** <br> *(Public Spec vs. Foundry Core)* | **Public:** Endpoint definitions, JSON/Protobuf schemas, $O(1)$ verifier SDK, Webhook payload specs. | **Foundry Core:** Dynamic fee pricing, anti-scraping rate limits, permutation watermark seed keys. | **Metering & Auth Header Protocol** <br> *(Stateless header validation)* |
| **④ Metadata vs. Payload** <br> *(Receipt vs. Raw Binary)* | Hash integrity, ZKP validity, Merkle-DAG ancestry, TTL and revocation status. | External S3/IPFS/P2P storage availability, payload-level encryption key custody. | **Content-Addressable URI & ZKP Receipt** <br> *(Decoupled pointer binding)* |

--------------------------------------------------------------------------------

#### 2. Adversarial Threat Model & Five Defense Patches
To neutralize economic exploitation, denial-of-service vectors, lineage laundering, and regulatory attacks at the egress boundary, the protocol integrates five structural defense patches:

```text
[Upstream Signed Receipts & Merkle-DAG Ancestry]
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Patch-VF-04: Weakest-Link Provenance Invariant                          │
│  └─ Caps effective rank: Assurance_eff(r) = max(Assurance_proc(r), max Assurance_eff(p))   │
└──────────────────────┬──────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Patch-VF-03: Recursive Proof Folding (target O(1) verification) [Hyp.] │
│  └─ Aims to bound deep-DAG verification cost (ISSUES #01)    │
└──────────────────────┬──────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Patch-VF-02: Two-Stage Threshold Cascading Revocation                   │
│  └─ Quarantine (Soft-Freeze) -> Escrow Window -> HardRevoked (Multisig) │
└──────────────────────┬──────────────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Patch-VF-01 & 05: Permutation Tracing & Cryptographic Shredding [Hyp.]  │
│  └─ Bit-exact records; attribution/GDPR adequacy open (#02/#09)     │
└──────────────────────┬──────────────────────────────────────────────────┘
                       │
                       ▼
        [Calibrated V-Fuel Egress Stream & Validation Receipt]
```

##### 2.1 Patch-VF-01: Lossless Permutation Watermarking & Canary Seeds
* **Attack Vector (Sybil Scraping & Reselling):** Malicious data brokers deploy distributed Sybil accounts to extract V-Fuel corpora and repackage them commercially, bypassing upstream metering fees.
* **Defense Mechanism [Defined] (in part; Hypothesis in part):** During bulk streaming (Arrow / Parquet), the gateway is specified to leave each delivered payload record bit-exact (zero numerical distortion of the records themselves) [Defined] while applying a subscriber-bound cryptographic permutation $\pi_{u, \nu}$ to record ordering and injecting subscriber-specific canary records (note: canary injection adds records, so the delivered stream is not identical to the original corpus). Attribution of a leaked dataset to subscriber ID $u$ and batch nonce $\nu$ is [Hypothesis]: it is conditional on the permutation order and/or canary subset surviving the leak, and resistance to shuffling or sub-sampling by the adversary is unresolved (see `ISSUES.en.md` Issue #02, "Formalizing Bit-Exact Lossless Subscriber Tracing"). "Mathematically attributed" should therefore be read only for order-/canary-preserving leaks, not as an unconditional guarantee.

##### 2.2 Patch-VF-02: Two-Stage Threshold Cascading Revocation
* **Attack Vector (Lobotomy / Forced Unlearning Attack):** Adversaries spoof revocation alerts or replay historical revocation signatures to trick competing foundation models into executing destructive unlearning on valid Assurance Level A corpora.
* **Defense Mechanism:** Revocation is decoupled into Quarantine ($\text{Rev}=1$, immediate halt of new ingestion) and HardRevoked ($\text{Rev}=2$, confirmed unlearning directive). Transitioning to HardRevoked requires multi-party threshold signatures ($W_{\text{sig}} \ge \theta_{\text{hard}}$) from independent validator nodes plus survival through an escrow dispute window ($\Delta T_{\text{escrow}}$).

##### 2.3 Patch-VF-03: Recursive Proof Folding ($O(1)$ Verification)
* **Attack Vector (Deep-DAG Verification Zip-Bomb):** Attackers submit validation queries referencing artificially deep, cyclic, or heavily branched Merkle-DAG ancestries to exhaust verifier CPU/memory during recursive inclusion checks.
* **Defense Mechanism [Hypothesis] [Needs empirical validation]:** Recursive traversal of ancestor hashes at query time is prohibited by design. If upstream lineage updates are folded via incremental recursive SNARKs (e.g., Nova/Halo2 folding schemes) into a constant-size proof, verifier work is intended to be $O(1)$ in ancestry depth; this does not by itself guarantee end-to-end latency, because prover throughput (`ISSUES.en.md` Issue #01) and current revocation/TTL freshness lookups are outside the static proof check.

##### 2.4 Patch-VF-04: Weakest-Link Provenance Invariant
* **Attack Vector (Assurance-Level Laundering):** Low-assurance or synthetic-contaminated records (Assurance Level C) are routed through a lightweight formatting script inside an Assurance Level A enclave to acquire a forged Assurance Level A provenance label.
* **Defense Mechanism [Defined] (as a rule; Hypothesis as a system property):** The effective assurance level $\text{Assurance}_{\text{eff}}(r)$ of any derived artifact is defined to be pulled down to the weakest link — bounded by the lowest-assurance ancestor in its parent set $\mathcal{P}(r)$ (Assurance Level A is strongest and C is weakest; the numeric encoding $1$ = A, $2$ = B, $3$ = C means $\max$ selects the weakest, i.e. lowest, level), conditional on the declared parent/ancestor set being complete:

$$\text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right)$$

Upgrading a record's assurance level requires a full, independent upstream re-distillation audit with a newly anchored root proof [Defined] (as a requirement; whether the audit in fact re-establishes the claimed assurance is Hypothesis / Needs empirical validation).

##### 2.5 Patch-VF-05: Pointer Separation & Cryptographic Shredding
* **Attack Vector (Copyright & GDPR Erasure Liability):** Hosting raw copyrighted or personal data on an immutable Merkle ledger violates statutory erasure rights ("Right to be Forgotten").
* **Defense Mechanism:** Raw payloads reside exclusively on external content-addressable storage (URI), while ledger metadata is encrypted per record with an individual symmetric key. Fulfilling a statutory deletion request destroys the record-specific decryption key (Cryptographic Shredding), which is designed to render the underlying payload computationally unrecoverable — conditional on all key/ciphertext copies actually being destroyed — while preserving the cryptographic integrity of the Merkle-DAG structure [Hypothesis]. Whether residual hashes/commitments satisfy statutory erasure (e.g., GDPR) is a legal question that remains unverified (see `ISSUES.en.md` Issue #09, "Statutory Erasure Compliance (GDPR) Under Immutable Hash Ledgers"); this mechanism is shredding-compatible in structure, not established as legally compliant. Note also that routing statutory erasure through the threshold-signature/escrow revocation path could delay it; a separate immediate-erasure path is a design decision still to be made (要判断).

--------------------------------------------------------------------------------

#### 3. Formal Mathematical Structure
##### 3.1 Composite V-Fuel Validity Gate ($V_{\text{fuel}}$)
$$V_{\text{fuel}}(r, t) = \mathbb{I}\left( \text{Rev}(r, t) = 0 \right) \cdot \mathbb{I}\left( t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}}) \right) \cdot T_{\text{hash}}(r) \cdot \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right)$$

##### 3.2 Two-Stage Revocation State Transition ($\text{Rev}(r, t)$)
$$\text{Rev}_{\text{local}}(r, t) = \begin{cases} 0 \text{ (Valid)} & \text{if } W_{\text{sig}}(r, t) < \theta_{\text{soft}} \\[8pt] 1 \text{ (Quarantine)} & \text{if } \theta_{\text{soft}} \le W_{\text{sig}}(r, t) < \theta_{\text{hard}} \;\lor\; \left( W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} < \Delta T_{\text{escrow}} \right) \\[8pt] 2 \text{ (HardRevoked)} & \text{if } W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} \ge \Delta T_{\text{escrow}} \;\land\; \text{Dispute}(r) = 0 \end{cases}$$

The case distinction above defines only the **local** state of $r$, driven by signatures against $r$ itself. The revocation state $\text{Rev}(r, t)$ used by the $V_{\text{fuel}}$ gate is the transitive closure over the full ancestry $\text{Anc}(r)$ (all ancestors of $r$ in the Merkle-DAG; $\mathcal{P}(r)$ denotes the immediate parents):

$$\text{Rev}(r, t) = \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}_{\text{local}}(u, t) = \max\left( \text{Rev}_{\text{local}}(r, t),\; \max_{p \in \mathcal{P}(r)} \text{Rev}(p, t) \right)$$

where the maximum over an empty parent set is $0$. Hence $\text{Rev}(r, t) = 0$ if and only if $r$ and every ancestor are Valid; any ancestor in Quarantine forces $\text{Rev}(r, t) \ge 1$ and any HardRevoked ancestor forces $\text{Rev}(r, t) = 2$, so the gate $\mathbb{I}(\text{Rev}(r, t) = 0)$ drops to $0$ even when no signature targets $r$ itself. This is the same ancestor-maximum form as the $T_{\text{lineage}}$ gate in the Data Lineage & Provenance Spec (Layer 1.8), $\mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right)$; since $\text{Rev}$ is already ancestor-closed, that maximum equals $\text{Rev}(r, t)$ and the two gates coincide.

##### 3.3 Lossless Permutation Entropy & Stateless Metering [Defined] (as formulas; Hypothesis as mechanisms)
The entropy bound and metering equation below are definitions. The attribution property of the permutation (Issue #02) and double-spend resistance of stateless metering (Issue #10) in `ISSUES.en.md` remain unresolved.
For a streamed batch $B$ of size $N$ delivered to subscriber $u$ under batch nonce $\nu$:

$$\text{Stream}_{u}(B) = \pi_{u, \nu}(B), \quad H(\pi_{u, \nu}) \ge \log_2(N!) - \epsilon_{\text{coll}}$$

Stateless per-request verification credit consumption $C_{\text{req}}$ is evaluated directly from signed request headers:

$$C_{\text{req}} = c_{\text{base}} + c_{\text{bulk}} \cdot N \cdot \mathbb{I}(\text{Mode} = \text{Stream})$$

**Public vs. Foundry Core Calibration Boundary:**  
Exact threshold values $(\theta_{\text{soft}}, \theta_{\text{hard}})$, escrow window durations ($\Delta T_{\text{escrow}}$), assurance-level TTL bounds, rank multipliers $\eta_{\text{assurance}}$, permutation seed derivation keys, and dynamic metering rates $(c_{\text{base}}, c_{\text{bulk}})$ are maintained exclusively within [Foundry Core / Proprietary Calibration].