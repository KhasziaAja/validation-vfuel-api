### Security Policy & Institutional Access Protocol (SECURITY.en.md)

*[日本語版 (SECURITY.ja.md)](./SECURITY.ja.md)*

**Document ID** : VFUEL-API-SEC
**Scope** : Public Specification & Foundry Core Boundary Governance
**Engineering Note** : AI-Assisted Structural Engineering

#### 1. Public / Foundry Core Architectural Security Boundary

To neutralize scraping exploitation, Sybil revocation attacks, and lineage laundering without compromising open protocol interoperability, the **Validation & V-Fuel API** enforces a strict separation between **Public Specifications** and **Proprietary Foundry Core Calibration (\[Foundry Core / Proprietary Calibration\])**.

| Layer | Visibility | Governed Components |
| ------ | ------ | ------ |
| **Public Spec** | **Open (MIT License)** | Egress architecture, 4 system boundaries, defense logic (Patch-VF-01 – 05), structural equations ($V_{\text{fuel}}, \text{Assurance}_{\text{eff}}, \text{Rev}, \mathcal{L}_{\text{weight}}$), REST/gRPC schemas, CDC cursors, and webhook verification rules. |
| **Foundry Core** | **Restricted / Proprietary** | Dynamic revocation thresholds ($\theta_{\text{soft}}, \theta_{\text{hard}}$), escrow dispute window durations ($\Delta T_{\text{escrow}}$), assurance-level-specific TTLs, decay constants ($\lambda_{\text{decay}}, \beta$), permutation watermark derivation keys ($\pi_{u,\nu}$), and dynamic metering rates ($c_{\text{base}}, c_{\text{bulk}}$). |

#### 2. Vulnerability Reporting Policy (Coordinated Disclosure)

We welcome security disclosures from cryptographers, distributed systems researchers, and ML safety engineers targeting the **Public Specification** or reference verification circuits.

##### 2.1 In-Scope Vulnerability Classes

* **Cryptographic Soundness Flaws:** Forgery vectors in recursive SNARK folding circuits (Patch-VF-03) or threshold multi-signature revocation proofs (Patch-VF-02).
* **Invariant Bypasses:** Methods allowing Assurance Level C inputs to bypass the Weakest-Link Provenance Invariant (Patch-VF-04) without full re-distillation anchoring.
* **Replay & State Desynchronization:** Exploits enabling monotonic nonce rollbacks or Exactly-Once violations in stateless CDC cursors (`sync_cursor`).
* **Metering Double-Spend Exploits:** Cryptographic attacks allowing concurrent quota replay across distributed gateways (Issue #10).

##### 2.2 Out-of-Scope Reports

* Requests seeking disclosure of \[Foundry Core / Proprietary Calibration\] constants, watermark keys, or internal upstream oracle mappings.
* Model performance degradation resulting from downstream consumers ignoring `weight_profile.json` or `HARD_REVOKED` directives.

##### 2.3 Reporting Procedure

* **DO NOT** open public GitHub issues for exploitable cryptographic or protocol vulnerabilities.
* Encrypt reports using the Security Response PGP key below and transmit via institutional security channels.
* Acknowledge receipt within **48 hours**; structural patches are coordinated prior to public advisory publication.

#### 3. Institutional Access & Enterprise Ingestion Provisioning (Foundry Core)

Foundation model laboratories, sovereign research consortia, and enterprise RAG operators requiring high-throughput bulk ingestion (`> 100,000 req/s`), regional zero-egress cloud peering (S3 / GCS / R2), or TEE clean-room unlearning attestation (Issue #07) must undergo institutional onboarding.

##### 3.1 Onboarding Requirements

1. **Cryptographic Subscriber Identity:** Provisioning of hardware-backed signing keys for `X-VFuel-Subscriber-ID` binding and lossless permutation watermark attribution (Patch-VF-01).
2. **Revocation Compliance SLA:** Contractual commitment to enforce sub-second `QUARANTINE` freezes and `HARD_REVOKED` lineage purges across active training clusters.
3. **Stake Collateralization:** Posting of refundable SLA collateral subject to automated cryptographic slashing upon confirmed watermark leakage or unauthorized corpus redistribution.

#### 4. Cryptographic Contact & PGP Fingerprint

All sensitive vulnerability disclosures and institutional provisioning inquiries must be encrypted against the following primary key:

```text
Key ID:      0x8F9E2A1B4C7D6E5F
Fingerprint: 4A91 8C2E 7B04 D3F6 9120  E5B8 8F9E 2A1B 4C7D 6E5F
UID:         V-Fuel Protocol Security & Calibration Governance <security@vfuel-spec.org>
Key Type:    Ed25519 / Curve25519 (Hybrid Post-Quantum Key Exchange Ready)
```