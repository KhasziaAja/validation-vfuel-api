### Validation & V-Fuel API
**A High-Throughput Data Egress, Real-Time Provenance Validation, and Cascading Revocation Interface Specification for Foundation Model Pipelines**

*[日本語版はこちら (README.ja.md)](./README.ja.md)*

> **Maturity tags:** [Defined] = defined in this specification (a definition, not an empirical or legal guarantee); [Hypothesis] = design hypothesis whose mechanism or security property is not yet established; [Not implemented] = no implementation or complete protocol is specified yet; [Needs empirical validation] = requires measurement, calibration, or legal/operational validation. Tags qualify confidence only and do not change the intended meaning of a claim. Where a tag cites `ISSUES.en.md`, read the claim as conditional until that issue is resolved.

> **Core hypothesis [Hypothesis]:** A lineage grade is capped by its weakest ancestor, and revocation propagates downstream; if these two invariants can be enforced at the egress (API), contamination spread and lineage laundering can be stopped. Falsifiability conditions are stated in Section 4.

*"Refining primary data is only half the architecture. Without a deterministic, high-throughput egress interface designed to enforce lineage invariants, contain poisoning cascades, and calibrate downstream training weights [Hypothesis], purified data cannot safely fuel foundation models at scale."*

--------------------------------------------------------------------------------

#### 1. Overview & Problem Statement
As foundation models, autonomous agents, and Retrieval-Augmented Generation (RAG) systems ingest web-scale corpora at petabyte velocity, training pipelines face acute **Model Collapse (Autotoxicity)** caused by unverified synthetic sludge and poisoned inputs.

While upstream cryptographic provenance oracles verify physical reality and causal labor at the point of origin, an architectural gap remains at the **consumption boundary**:

1. **Latency vs. Throughput Mismatch:** Foundation model pipelines require both millisecond-latency single-record validation (Fast-Path Validation) and petabyte-scale bulk ingestion (High-Throughput V-Fuel Ingestion) without verification bottlenecks.
2. **Lineage Laundering:** Unverified or synthetic records (Assurance Level C) can be trivially re-hashed or lightly processed inside high-trust enclaves to masquerade as primary physical records (Assurance Level A).
3. **Poisoning & Unlearning Cascades:** When delayed data poisoning, copyright infringement, or regulatory deletion requests emerge post-ingestion, downstream models lack a standardized revocation and unlearning signal whose tamper resistance and downstream enforcement are established [Hypothesis] (see `ISSUES.en.md` Issue #07, "Verifiable Unlearning Compliance").

**Validation & V-Fuel API** defines the open egress interface specification connecting upstream cryptographic provenance ledgers to downstream AI training and inference engines.

--------------------------------------------------------------------------------

#### 2. Core Capabilities & Architectural Scope
The protocol operates strictly as an **egress validation and distribution layer**—providing cryptographic verification receipts, streaming manifests, and consumer-side weighting profiles rather than centralizing raw payload storage or dictating model architectures.

```text
[Upstream Cryptographic Provenance Oracles]
    │  (Signed V-Fuel Manifests & Recursive ZKP Receipts)
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    VALIDATION & V-FUEL API GATEWAY                      │
│                                                                         │
│  1. Fast-Path Validation (target: O(1) proof verification) [Hypothesis]  │
│     └─ Target sub-10ms verification (see ISSUES #01)        │
│                                                                         │
│  2. High-Throughput V-Fuel Ingestion (Arrow / Parquet / gRPC)           │
│     └─ Permutation watermarking [Hypothesis] & CDC cursors [Hypothesis]       │
│                                                                         │
│  3. Cascading Revocation Webhook (Quarantine -> Hard Revocation)        │
│     └─ Threshold-multisig poisoning isolation & Merkle-DAG propagation  │
│                                                                         │
│  4. Stateless Metering & Quota Control [Hypothesis]                     │
│     └─ Lock-free header verification; double-spend open (ISSUES #10)       │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
[Foundation Model Training Pipelines]         [RAG & Autonomous Agents]
 (Assurance-Level-to-Weight Loss Calibration)            (Real-Time Grounding Check)
```

--------------------------------------------------------------------------------

#### 3. Core Mathematical Model (Public Reference Skeleton) [Defined]
The equations in this section are definitions [Defined]. Their parameters, calibration, and the performance/security properties of mechanisms implementing them carry the separate tags noted below; a defined equation does not by itself establish those properties.
##### 3.1 V-Fuel Validity Gate ($V_{\text{fuel}}$)
For any queried record $r$ at evaluation timestamp $t$, the API computes the composite validity and purity gate $V_{\text{fuel}}(r, t)$:

$$V_{\text{fuel}}(r, t) = \mathbb{I}\left( \text{Rev}(r, t) = 0 \right) \cdot \mathbb{I}\left( t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}}) \right) \cdot T_{\text{hash}}(r) \cdot \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right)$$

* $\mathbb{I}(\text{Rev}(r, t) = 0) \in \{0, 1\}$: Binary revocation gate. Drops immediately to $0$ if record $r$ or any ancestor node enters Quarantine ($\text{Rev}=1$) or HardRevoked ($\text{Rev}=2$).
* $\mathbb{I}(t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}})) \in \{0, 1\}$: Temporal freshness gate enforcing assurance-level-specific Time-To-Live bounds.
* $T_{\text{hash}}(r) \in [0, 1]$: Upstream cryptographic provenance score, intended to be verified via $O(1)$-verifier recursive SNARK folding (Patch-VF-03) [Hypothesis] [Needs empirical validation]. Prover throughput keeping up with ingestion is unresolved (see `ISSUES.en.md` Issue #01, "Resolving Prover Bottlenecks in Recursive SNARK Folding"); current revocation/TTL freshness is a separate state lookup, not covered by the static folded proof alone.
* $\eta_{\text{assurance}}(\text{Assurance}_{\text{eff}}) \in (0, 1]$: Effective assurance level ceiling multiplier (Assurance Level A: $1.0$; Assurance Level B and Assurance Level C calibrated via [Foundry Core / Proprietary Calibration]).

##### 3.2 Weakest-Link Provenance Invariant (Patch-VF-04)
To prevent lineage laundering (promoting Assurance Level C inputs into Assurance Level A outputs via trivial post-processing) — conditional on the ancestor set being complete and correctly anchored [Defined] (as a rule; Hypothesis as a system property) — the effective assurance level $\text{Assurance}_{\text{eff}}(r)$ — Assurance Level A (strongest), B, or C (weakest), encoded numerically as $\{1, 2, 3\}$ ($1$ = A, $2$ = B, $3$ = C) in the formula below — is pulled down to the weakest link: it is bounded by the lowest-assurance ancestor in its Merkle-DAG parent set $\mathcal{P}(r)$:

$$\text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right)$$

##### 3.3 Two-Stage Cascading Revocation (Patch-VF-02)
To mitigate adversarial "forced unlearning" (lobotomy) attacks via spoofed revocation alerts [Hypothesis] [Needs empirical validation] — escrow-window sizing is unresolved (see `ISSUES.en.md` Issue #03, "Optimal Sizing of the Quarantine Escrow Window") and downstream unlearning compliance cannot yet be verified (Issue #07) — revocation state transitions $\text{Rev}(r, t) \in \{0: \text{Valid},\; 1: \text{Quarantine},\; 2: \text{HardRevoked}\}$ require multi-party threshold signatures $W_{\text{sig}}(r, t)$ and an escrow dispute window $\Delta T_{\text{escrow}}$:

$$\text{Rev}_{\text{local}}(r, t) = \begin{cases} 0 \text{ (Valid)} & \text{if } W_{\text{sig}}(r, t) < \theta_{\text{soft}} \\[8pt] 1 \text{ (Quarantine)} & \text{if } \theta_{\text{soft}} \le W_{\text{sig}}(r, t) < \theta_{\text{hard}} \;\lor\; \left( W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} < \Delta T_{\text{escrow}} \right) \\[8pt] 2 \text{ (HardRevoked)} & \text{if } W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} \ge \Delta T_{\text{escrow}} \;\land\; \text{Dispute}(r) = 0 \end{cases}$$

The case distinction above defines only the **local** state of $r$, driven by signatures against $r$ itself. The revocation state $\text{Rev}(r, t)$ used by the $V_{\text{fuel}}$ gate is the transitive closure over the full ancestry $\text{Anc}(r)$ (all ancestors of $r$ in the Merkle-DAG; $\mathcal{P}(r)$ denotes the immediate parents):

$$\text{Rev}(r, t) = \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}_{\text{local}}(u, t) = \max\left( \text{Rev}_{\text{local}}(r, t),\; \max_{p \in \mathcal{P}(r)} \text{Rev}(p, t) \right)$$

where the maximum over an empty parent set is $0$. Hence $\text{Rev}(r, t) = 0$ if and only if $r$ and every ancestor are Valid; any ancestor in Quarantine forces $\text{Rev}(r, t) \ge 1$ and any HardRevoked ancestor forces $\text{Rev}(r, t) = 2$, so the gate $\mathbb{I}(\text{Rev}(r, t) = 0)$ drops to $0$ even when no signature targets $r$ itself. This is the same ancestor-maximum form as the $T_{\text{lineage}}$ gate in the Data Lineage & Provenance Spec (Layer 1.8), $\mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right)$; since $\text{Rev}$ is already ancestor-closed, that maximum equals $\text{Rev}(r, t)$ and the two gates coincide.

##### 3.4 Consumer Loss Weighting Profile (Assurance-Level-to-Weight Mapping)
Downstream training engines calibrate gradient updates using the reference loss weight function $\mathcal{L}_{\text{weight}}(r, t)$:

$$\mathcal{L}_{\text{weight}}(r, t) = \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right) \cdot \exp\left( -\lambda_{\text{decay}} \cdot \frac{t - t_{\text{issue}}(r)}{\text{TTL}(\text{Assurance}_{\text{eff}})} \right) \cdot \left( 1 - \rho_{\text{syn}}(r) \right)^{\beta}$$

where $\rho_{\text{syn}}(r) \in [0, 1)$ represents the upstream synthetic contamination ratio across the record's ancestry. This weighting profile is [Defined] as a formula; its sampling quotas, decay constants, and contamination thresholds are [Needs empirical validation] and remain empirically uncalibrated (see `ISSUES.en.md` Issue #06, "Empirical Domain Calibration of Assurance-Level-to-Weight Mapping").

--------------------------------------------------------------------------------

#### 4. Scope, Limitations & Failure Boundaries
##### Intentional Exclusions (What This API Does Not Do)
1. **No Raw Sludge Ingestion:** The API is strictly an egress interface for pre-distilled, cryptographically anchored V-Fuel records; it does not accept unverified raw web scrapes for real-time purification.
2. **No Semantic or Moral Censorship:** Verification attests exclusively to physical/causal provenance and lineage integrity, never ideological or normative alignment.
3. **No Unbounded Payload Hosting:** The API serves lightweight cryptographic receipts, Arrow/Parquet stream manifests, and content-addressable pointers (URI), decoupling verification bandwidth from bulk binary storage.
4. **No Decryption of ZKP-Shielded Payloads:** Zero-knowledge proofs verify structural compliance without exposing underlying proprietary R&D or sensitive raw text.

##### Falsifiability & System Failure Conditions
The architectural validity of this specification is falsified if:
1. **Prover Latency Inversion:** Recursive SNARK folding overhead permanently bottlenecks real-time streaming throughput ($T_{\text{prove}} \gg T_{\text{ingest}}$).
2. **Undetectable Lineage Laundering:** Adversaries construct valid Assurance Level A proofs over synthetic or ungrounded inputs without physical cost expenditure.
3. **Revocation Weaponization:** Spoofed or Sybil-driven revocation webhooks successfully trigger unauthorized unlearning of valid foundation corpora.
4. **Egress Bandwidth Asphyxiation:** Centralized distribution costs permanently exceed verification metering utility without viable P2P/direct-mount offloading.

--------------------------------------------------------------------------------

#### 5. Public / Foundry Core Repository Architecture
To mitigate adversarial reverse-engineering, scraper sybil attacks, and threshold gaming [Hypothesis] — whether non-public calibration in fact prevents gaming, and at what cost to third-party verifiability, is not established here — the specification separates public interface standards from proprietary operational controls:

| Layer | Licensing & Visibility | Included Specifications & Components |
| ------ | ------ | ------ |
| **Public Spec** | **Public (MIT License)** | ・System boundaries, 5 adversarial defense patches (Patch-VF-01–05), and reference math skeleton<br>・Arrow/Parquet streaming ingestion, CDC delta-sync cursors, and two-stage revocation webhook specs<br>・Standard JSON/Protobuf schemas, consumer weight_profile.json, and stateless metering headers<br>・Open engineering and legal challenges (ISSUES.en.md #01–#10) |
| **Foundry Core** | **Private (Proprietary)** | ・Dynamic revocation thresholds $(\theta_{\text{soft}}, \theta_{\text{hard}})$ and escrow windows $\Delta T_{\text{escrow}}$ via [Foundry Core / Proprietary Calibration]<br>・Assurance-level-specific $\text{TTL}$, weighting coefficients $(\eta_{\text{assurance}}, \lambda_{\text{decay}}, \beta)$, and metering rates $(c_{\text{base}}, c_{\text{bulk}})$<br>・Cryptographic seed generation keys for Lossless Permutation Watermarking (Patch-VF-01) |

--------------------------------------------------------------------------------

#### 6. Repository Structure
* [docs/01_architecture.en.md](./docs/01_architecture.en.md) / [docs/01_architecture.ja.md](./docs/01_architecture.ja.md): System capabilities, limitations, 4 architectural boundaries, and adversarial red-teaming defense patches (Patch-VF-01–05).
* [docs/02_streaming_revocation.en.md](./docs/02_streaming_revocation.en.md) / [docs/02_streaming_revocation.ja.md](./docs/02_streaming_revocation.ja.md): High-throughput Arrow/Parquet/gRPC ingestion, CDC delta-sync cursors, and two-stage cascading revocation protocols.
* [docs/03_schema_consumer.en.md](./docs/03_schema_consumer.en.md) / [docs/03_schema_consumer.ja.md](./docs/03_schema_consumer.ja.md): Validation REST/gRPC APIs, JSON/Protobuf schemas, consumer weight_profile.json, and stateless metering headers.
* [ISSUES.en.md](./ISSUES.en.md) / [ISSUES.ja.md](./ISSUES.ja.md): Open cryptographic, distributed systems, ML safety, and legal challenges (Issue #01–#10).
* [SECURITY.en.md](./SECURITY.en.md) / [SECURITY.ja.md](./SECURITY.ja.md): Vulnerability disclosure policy and institutional access guidelines for Foundry Core integration.
* [LICENSE](./LICENSE): MIT License standard text.

--------------------------------------------------------------------------------

#### 7. Contributing & Institutional Access
Pull requests and formal proofs are welcomed for parallel recursive SNARK folding pipelines, lossless permutation tracing bounds, and cross-protocol revocation bridges (C2PA / W3C VC). Refer to [ISSUES.en.md](./ISSUES.en.md) for active tasks.

For enterprise foundation model ingestion pipelines, high-quota validation access, or [Foundry Core / Proprietary Calibration] integration inquiries, refer to [SECURITY.en.md](./SECURITY.en.md).

--------------------------------------------------------------------------------

*Note on Authorship: The foundational axioms, adversarial defense topology, and boundary conditions of this specification were designed by the human architect, with AI assistance utilized for structural formalization, mathematical notation formatting, and bilingual technical translation.*