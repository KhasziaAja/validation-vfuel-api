### 03. Validation API Endpoints, Schemas, and Consumer Weighting Profiles

[*日本語版 (03_schema_consumer.ja.md)*](./03_schema_consumer.ja.md)

**Document ID** : VFUEL-API-03
**Scope** : Public Specification (MIT License)
**Engineering Note** : AI-Assisted Structural Engineering

This document defines the REST/gRPC API endpoints for Fast-Path Validation, the standardized V-Fuel cryptographic receipt JSON schema, the lock-free stateless metering header protocol (Stateless Metering & Quota) [Hypothesis] (double-spend resistance unresolved: `ISSUES.en.md` Issue #10), and the downstream consumer training profile (`weight_profile.json`) implementing Assurance-Level-to-Weight Mapping [Defined] (as a format; Needs empirical validation) (Issue #06).

#### 1. Fast-Path Validation API Specification

External crawlers, RAG pipelines, and pre-training data loaders query the Fast-Path Validation endpoint to verify whether a candidate record $r$ satisfies $V_{\text{fuel}}(r, t) > 0$, with a target of sub-10ms latency via $O(1)$-verifier recursive SNARK checking (Patch-VF-03) [Hypothesis] [Needs empirical validation] (prover throughput unresolved: `ISSUES.en.md` Issue #01; current revocation/TTL freshness is a separate state lookup).

##### 1.1 Endpoint Definition

* **REST Endpoint** : `POST /v1/validate/fast-path`
* **gRPC Service** : `vfuel.api.v1.ValidationService/VerifyBatch`
* **Target Latency** : $< 10\text{ ms}$ (p99) for single or micro-batched ($N \le 64$) hash queries [Needs empirical validation]. This is a design target under unspecified measurement conditions, not a measured or guaranteed bound (see `ISSUES.en.md` Issue #01).

##### 1.2 Stateless Metering & Quota Headers (Stateless Metering & Quota)

To avoid central database locking bottlenecks during high-concurrency validation [Hypothesis], callers attach a blind-signed cryptographic quota voucher (`X-VFuel-Quota-Voucher`) to each request. Header/signature verification can be lock-free, but preventing concurrent replay of the same voucher (double-spend) across gateways is unresolved (`ISSUES.en.md` Issue #10, "Offline Double-Spend Resistance in Lock-Free Stateless Metering"); until a replay-detection/slashing or state mechanism is specified, quota enforcement — as opposed to signature checking — must be read as conditional. Note that sending a subscriber ID header alongside the voucher also limits unlinkability claims. Credit consumption follows the linear metering equation:

$$
C_{\text{req}} = c_{\text{base}} + c_{\text{bulk}} \cdot N \cdot \mathbb{I}(\text{Mode} = \text{Stream})
$$

###### Request Headers

```http
POST /v1/validate/fast-path HTTP/1.1
Host: api.vfuel-spec.org
Content-Type: application/json
X-VFuel-Subscriber-ID: sub_8f9e2a1b4c7d6e5f
X-VFuel-Quota-Voucher: vch_v1.eyJub25jZSI6Ijk4NzY1NDMyMTAiLCJjcmVkaXRzIjo1MDAwfQ.sig_base64...
```

###### Response Headers

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-VFuel-Credits-Consumed: 1
X-VFuel-Voucher-Change: vch_v1.eyJub25jZSI6Ijk4NzY1NDMyMTEiLCJjcmVkaXRzIjo0OTk5fQ.sig_base64...
X-VFuel-Proof-Latency-Ms: 3.4
```

*(Note: Unit credit rates $c_{\text{base}}$, $c_{\text{bulk}}$, and double-spend slashing thresholds are governed dynamically within [Foundry Core / Proprietary Calibration].)*

#### 2. Standardized V-Fuel Receipt JSON Schema (v1.1)

Every validated record returned by the API or bundled inside Apache Arrow / Parquet manifests conforms to the following JSON schema [Defined] (with binary equivalents defined in `vfuel_receipt.proto`).

##### 2.1 JSON Schema Definition

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://vfuel-spec.org/schemas/vfuel-receipt-v1.1.json",
  "title": "V-Fuel Cryptographic Validation Receipt",
  "type": "object",
  "required": [
    "schema_version",
    "record_hash",
    "issued_at",
    "expires_at",
    "validity_gate",
    "effective_tier",
    "revocation_state",
    "provenance_metrics",
    "recursive_zkp_receipt",
    "payload_pointer",
    "calibration_binding",
    "revocation_registry_version",
    "as_of"
  ],
  "properties": {
    "schema_version": { "type": "string", "const": "1.1.0" },
    "record_hash": {
      "type": "string",
      "pattern": "^sha256:[a-f0-9]{64}$",
      "description": "Content-addressable SHA-256 digest of the bit-exact underlying payload."
    },
    "issued_at": { "type": "string", "format": "date-time" },
    "expires_at": { "type": "string", "format": "date-time" },
    "validity_gate": {
      "type": "object",
      "required": ["is_valid", "v_fuel_score"],
      "properties": {
        "is_valid": { "type": "boolean" },
        "v_fuel_score": { "type": "number", "minimum": 0.0, "maximum": 1.0 }
      }
    },
    "effective_tier": {
      "type": "integer",
      "enum": [1, 2, 3],
      "description": "Effective Assurance Level encoded numerically (1 = A, strongest; 2 = B; 3 = C, weakest), pulled down to the weakest link by the Weakest-Link Provenance Invariant (Patch-VF-04). Field name retained for schema compatibility."
    },
    "revocation_state": {
      "type": "object",
      "required": ["rev_code", "status_label", "monotonic_nonce"],
      "properties": {
        "rev_code": { "type": "integer", "enum": [0, 1, 2] },
        "status_label": { "type": "string", "enum": ["VALID", "QUARANTINE", "HARD_REVOKED"] },
        "monotonic_nonce": { "type": "integer", "minimum": 0 }
      }
    },
    "provenance_metrics": {
      "type": "object",
      "required": ["t_hash_score", "synthetic_contamination_ratio", "ancestor_depth"],
      "properties": {
        "t_hash_score": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "synthetic_contamination_ratio": { "type": "number", "minimum": 0.0, "maximum": 1.0 },
        "ancestor_depth": { "type": "integer", "minimum": 0 }
      }
    },
    "recursive_zkp_receipt": {
      "type": "object",
      "required": ["folding_scheme", "proof_bytes_b64", "verifier_key_id"],
      "properties": {
        "folding_scheme": { "type": "string", "enum": ["NOVA_IVC_V1", "HALO2_RECURSIVE_V1"] },
        "proof_bytes_b64": { "type": "string", "pattern": "^[A-Za-z0-9+/=]+$" },
        "verifier_key_id": { "type": "string" }
      }
    },
    "calibration_binding": {
      "type": "object",
      "description": "Calibration binding envelope (batch 4 (A)). Binds this receipt to the exact non-public parameter set (revocation thresholds, TTL policy, sampling frame, watermark parameters), circuit, and verification key behind the validity judgment, without disclosing their values. parameter_commitment MUST be salted or a Merkle root over individually salted leaves. parameter_commitment, circuit_hash, and verification_key_hash MUST be public inputs of recursive_zkp_receipt. Identity/consistency/validity/attribution: [Bound but non-public]. Threshold adequacy and watermark resistance: [Unverified].",
      "required": ["parameter_set_id", "parameter_commitment", "circuit_id", "circuit_hash", "verification_key_hash", "proof_system", "schema_version", "issuer_key_id", "valid_from", "valid_until", "revocation_ref"],
      "additionalProperties": false,
      "properties": {
        "parameter_set_id": { "type": "string", "minLength": 1 },
        "parameter_commitment": { "type": "string", "minLength": 1 },
        "circuit_id": { "type": "string", "minLength": 1 },
        "circuit_hash": { "type": "string", "minLength": 1 },
        "verification_key_hash": { "type": "string", "minLength": 1 },
        "proof_system": { "type": "string", "minLength": 1 },
        "schema_version": { "type": "string", "minLength": 1 },
        "issuer_key_id": { "type": "string", "minLength": 1 },
        "valid_from": { "type": "string", "format": "date-time" },
        "valid_until": { "type": "string", "format": "date-time" },
        "supersedes": { "type": "string" },
        "revocation_ref": { "type": "string", "minLength": 1 }
      }
    },
    "revocation_registry_version": {
      "type": "string",
      "minLength": 1,
      "description": "Version of the revocation registry state against which revocation_state was evaluated. Freshness judgments are state queries, not proof verifications: a receipt proves validity as of as_of under this registry version, and says nothing about later revocations."
    },
    "as_of": {
      "type": "string",
      "format": "date-time",
      "description": "Evaluation timestamp for the state-dependent parts of this receipt (revocation_state, TTL freshness)."
    },
    "payload_pointer": {
      "type": "object",
      "required": ["uri", "encryption_mode", "rights_clearance"],
      "properties": {
        "uri": { "type": "string", "format": "uri" },
        "encryption_mode": { "type": "string", "enum": ["PLAINTEXT_PUBLIC", "RECORD_KEY_SHREDDABLE_AES256"] },
        "rights_clearance": { "type": "string", "enum": ["CC_BY_4_0", "COMMERCIAL_LLM_OK", "ZKP_BLIND_ONLY"] }
      }
    }
  }
}
```

##### 2.2 Reference Response Payload Example

```json
{
  "schema_version": "1.1.0",
  "record_hash": "sha256:8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4",
  "issued_at": "2026-11-27T12:00:00Z",
  "expires_at": "2027-11-27T12:00:00Z",
  "validity_gate": {
    "is_valid": true,
    "v_fuel_score": 0.964
  },
  "effective_tier": 1,
  "revocation_state": {
    "rev_code": 0,
    "status_label": "VALID",
    "monotonic_nonce": 412
  },
  "provenance_metrics": {
    "t_hash_score": 0.964,
    "synthetic_contamination_ratio": 0.0,
    "ancestor_depth": 4
  },
  "recursive_zkp_receipt": {
    "folding_scheme": "NOVA_IVC_V1",
    "proof_bytes_b64": "AAAAAQIDBAUGBwgJCgsMDQ4PEBESExQVFhcYGRobHB0eHyA=",
    "verifier_key_id": "vk_tier1_root_2026_q4"
  },
  "calibration_binding": {
    "parameter_set_id": "ps-example-0001",
    "parameter_commitment": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
    "circuit_id": "vfuel-recursive-v1",
    "circuit_hash": "sha256:2222222222222222222222222222222222222222222222222222222222222222",
    "verification_key_hash": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
    "proof_system": "NOVA_IVC_V1",
    "schema_version": "1.1",
    "issuer_key_id": "example-issuer-key-1",
    "valid_from": "2026-11-01T00:00:00Z",
    "valid_until": "2027-02-01T00:00:00Z",
    "revocation_ref": "registry-example:v1:position-0001"
  },
  "revocation_registry_version": "revreg-example-v1",
  "as_of": "2026-11-27T12:00:00Z",
  "payload_pointer": {
    "uri": "s3://vfuel-peering-ap-northeast-1/tier1/2026/11/8f434346.parquet",
    "encryption_mode": "RECORD_KEY_SHREDDABLE_AES256",
    "rights_clearance": "COMMERCIAL_LLM_OK"
  }
}
```


##### 2.3 Calibration Binding & Freshness Semantics (schema v1.1) [Defined format] [Not implemented registry]

Revocation thresholds, TTL policy, sampling frame, and watermark parameters remain non-public by design. Schema v1.1 therefore requires every receipt to carry a `calibration_binding` envelope (canonical policy in the profile repository), plus `revocation_registry_version` and `as_of`.

- **Proof verification vs. state query.** Two different claims ride on one receipt and MUST be presented separately. (1) *Proof verification*: the recursive ZKP and the envelope establish that the validity judgment was produced under the bound parameter set — [Bound but non-public]. (2) *State query*: `revocation_state` and TTL freshness are assertions about registry state **as of `as_of` under `revocation_registry_version`**; they expire with the state, not with the proof. A consumer MUST NOT present an old receipt's `VALID` label as current validity without re-querying state, and MUST NOT present proof verification as evidence of non-revocation.
- **Grading.** Binding identity/consistency/validity/attribution: [Bound but non-public]. Threshold adequacy and watermark resistance: [Unverified]. Legacy v1.0 receipts carry no envelope and no registry version; their calibration identity and freshness basis are [Unverified].
- **Normative values.** Challenge periods and threshold-signature quorums determine counterparty rights and are normative values under the canonical policy: the default is publication with versioning. Where this specification keeps such a value non-public or undefined, the affected counterparty cannot verify the corresponding right, and the text MUST say so at that point rather than implying a verifiable guarantee. (This section classifies; it does not set or publish any such value.)


#### 3. Consumer Weighting Profile (`weight_profile.json`)

To operationalize the consumer loss weighting equation $\mathcal{L}_{\text{weight}}(r, t)$, the API distributes a machine-readable calibration manifest (`GET /v1/profiles/weight-profile`) consumed directly by PyTorch / JAX data loaders.

$$
\mathcal{L}_{\text{weight}}(r, t) = \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right) \cdot \exp\left( -\lambda_{\text{decay}} \cdot \frac{t - t_{\text{issue}}(r)}{\text{TTL}(\text{Assurance}_{\text{eff}})} \right) \cdot \left( 1 - \rho_{\text{syn}}(r) \right)^{\beta}
$$

##### 3.1 Profile Manifest Structure (Public Reference Template)

```json
{
  "profile_version": "1.0.0",
  "domain_target": "FOUNDATION_GENERAL_V1",
  "calibration_source": "FOUNDRY_CORE_DYNAMIC",
  "tier_parameters": {
    "tier_1": {
      "label": "Primary Physical & Institutional Anchor",
      "eta_tier": 1.0,
      "ttl_seconds": "[PROPRIETARY_CALIBRATION]",
      "min_sampling_quota": 0.60
    },
    "tier_2": {
      "label": "Verified R&D & Enclave-Bound Telemetry",
      "eta_tier": "[PROPRIETARY_CALIBRATION]",
      "ttl_seconds": "[PROPRIETARY_CALIBRATION]",
      "max_sampling_quota": 0.35
    },
    "tier_3": {
      "label": "Edge-Lite & External Credential Bridge",
      "eta_tier": "[PROPRIETARY_CALIBRATION]",
      "ttl_seconds": "[PROPRIETARY_CALIBRATION]",
      "max_sampling_quota": 0.05
    }
  },
  "decay_and_contamination": {
    "lambda_decay": "[PROPRIETARY_CALIBRATION]",
    "synthetic_penalty_beta": "[PROPRIETARY_CALIBRATION]",
    "hard_cutoff_rho_syn": 0.15
  },
  "safety_invariants": {
    "reject_if_rev_code_nonzero": true,
    "enforce_weakest_link_tier": true
  }
}
```

##### 3.2 Consumer DataLoader Integration Rules

1. **Zero-Weight Hard Gate:** Any record where `validity_gate.is_valid == false` or `revocation_state.rev_code != 0` **MUST** be assigned $\mathcal{L}_{\text{weight}} = 0.0$ and dropped prior to forward-pass batching.
2. **Contamination Circuit Breaker:** If `provenance_metrics.synthetic_contamination_ratio` ($\rho_{\text{syn}}$) exceeds `hard_cutoff_rho_syn`, the record must be excluded from pre-training epochs, with the intent of mitigating recursive model collapse [Needs empirical validation]. The cutoff value itself is unchanged here; its calibration is unresolved (`ISSUES.en.md` Issue #06) and is 要判断 (to be decided) before being treated as a normative threshold.
3. **Dynamic Profile Refresh:** Training clusters should poll `/v1/profiles/weight-profile` at epoch boundaries to receive updated decay constants calibrated by [Foundry Core / Proprietary Calibration].