### 03. Validation API エンドポイント、スキーマ、および受け手側・学習重み付けプロファイル仕様

*[English Version (03_schema_consumer.en.md)](./03_schema_consumer.en.md)*

**ドキュメントID** : VFUEL-API-03
**適用範囲** : Public 仕様（MIT License）
**設計補助** : AI-Assisted Structural Engineering

本書は、Fast-Path Validation（ミリ秒リアルタイム来歴照会）の REST/gRPC API エンドポイント、標準化された V-Fuel 暗号学的レシート JSON スキーマ、ロックフリーなステートレス検証メータリングヘッダ規約（Stateless Metering & Quota）[仮説]（二重使用耐性は未解決：`ISSUES.ja.md` Issue #10）、および Assurance-Level-to-Weight Mapping を実装する下流受け手側（Consumer）学習プロファイル（`weight_profile.json`）[形式としては定義済み；要実証]（Issue #06）を定義する。

#### 1. Fast-Path Validation API 仕様

外部クローラー、RAG パイプライン、および事前学習用データローダーは、Fast-Path Validation エンドポイントへ照会を行い、候補レコード $r$ が $O(1)$ 検証者の再帰的 SNARK 確認（Patch-VF-03）を通じて、目標10ミリ秒未満のレイテンシで $V_{\text{fuel}}(r, t) > 0$ を満たすか否かを検証する[仮説][要実証]（Prover スループットは未解決：`ISSUES.ja.md` Issue #01。現在の失効状態・TTL鮮度は別途の状態照会である）。

##### 1.1 エンドポイント定義
* **REST エンドポイント** : `POST /v1/validate/fast-path`
* **gRPC サービス** : `vfuel.api.v1.ValidationService/VerifyBatch`
* **目標レイテンシ** : 単一またはマイクロバッチ（$N \le 64$）ハッシュ照会において $< 10\text{ ms}$ (p99)[要実証]。これは測定条件未規定の設計目標であり、実測値でも保証された上限でもない（`ISSUES.ja.md` Issue #01 参照）。

##### 1.2 ステートレス検証メータリング＆クォータヘッダ（Stateless Metering & Quota）
高同時接続時の検証において中央データベースのロック競合ボトルネックを回避するため[仮説]、呼び出し元はブラインド署名された暗号学的クォータバウチャー（`X-VFuel-Quota-Voucher`）を各リクエストに付与する。ヘッダ／署名確認はロックフリーにできるが、同一バウチャーのゲートウェイ間並行リプレイ（二重使用）防止は未解決である（`ISSUES.ja.md` Issue #10「Offline Double-Spend Resistance in Lock-Free Stateless Metering」）。リプレイ検出・スラッシングまたは状態機構が規定されるまで、署名確認とは区別して、クォータ執行は条件付きとして読むこと。なお契約者IDヘッダの併送は unlinkability 主張も限定する。クレジット消費量は以下の線形メータリング方程式に従う。

$$C_{\text{req}} = c_{\text{base}} + c_{\text{bulk}} \cdot N \cdot \mathbb{I}(\text{Mode} = \text{Stream})$$

###### リクエストヘッダ例
```http
POST /v1/validate/fast-path HTTP/1.1
Host: api.vfuel-spec.org
Content-Type: application/json
X-VFuel-Subscriber-ID: sub_8f9e2a1b4c7d6e5f
X-VFuel-Quota-Voucher: vch_v1.eyJub25jZSI6Ijk4NzY1NDMyMTAiLCJjcmVkaXRzIjo1MDAwfQ.sig_base64...
```

###### レスポンスヘッダ例
```http
HTTP/1.1 200 OK
Content-Type: application/json
X-VFuel-Credits-Consumed: 1
X-VFuel-Voucher-Change: vch_v1.eyJub25jZSI6Ijk4NzY1NDMyMTEiLCJjcmVkaXRzIjo0OTk5fQ.sig_base64...
X-VFuel-Proof-Latency-Ms: 3.4
```

*(注：単位クレジットレート $c_{\text{base}}$、$c_{\text{bulk}}$、および二重使用（Double-Spend）検知時のスラッシング閾値は [Foundry Core / Proprietary Calibration] 内で動的に制御される。)*

#### 2. 標準 V-Fuel レシート JSON スキーマ (v1.1)

API によって返却される、または Apache Arrow / Parquet マニフェスト内に同梱されるすべての検証済みレコードは、以下の JSON スキーマ[定義済み]に準拠する（バイナリ等価定義は `vfuel_receipt.proto` に規定）。

##### 2.1 JSON スキーマ定義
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
      "description": "ビット完全な基礎ペイロードのコンテンツ指向 SHA-256 ダイジェスト"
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
      "description": "数値符号化された実効保証等級（1 = A、最強；2 = B；3 = C、最弱）。全体の有効等級は最小信頼継承則（Patch-VF-04）により最も弱いリンクに引き下げられる。フィールド名はスキーマ互換性のため維持する"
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

##### 2.2 参照レスポンスペイロード例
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


##### 2.3 束縛エンベロープと鮮度の意味論（スキーマ v1.1）[定義済み（形式）] [未実装（レジストリ）]

取消閾値、TTL方針、サンプリング枠、ウォーターマークのパラメータは設計として非公開で置かれる。そのためスキーマ v1.1 では、すべてのレシートに `calibration_binding` エンベロープ（正準ポリシーはプロフィールリポジトリ）に加え、`revocation_registry_version` と `as_of` を必須とする。

- **証明検証と状態照会の分離。** 1枚のレシートには異なる2つの主張が載っており、分けて提示しなければならない。(1) *証明検証*: 再帰ZKPとエンベロープは、妥当性判定が束縛されたパラメータ集合の下で出されたことを確立する — [Bound but non-public]。(2) *状態照会*: `revocation_state` とTTL鮮度は、**`as_of` 時点・`revocation_registry_version` の下での**レジストリ状態についての主張であり、証明ではなく状態とともに失効する。受け手は、古いレシートの `VALID` ラベルを状態の再照会なしに現在の妥当性として提示してはならず、証明検証を非取消の証拠として提示してもならない。
- **格付け。** 束縛の同一性・一貫性・有効期間・帰属: [Bound but non-public]。閾値の妥当性とウォーターマーク耐性: [Unverified]。旧 v1.0 レシートはエンベロープもレジストリ版も持たず、その校正の同一性と鮮度の根拠は [Unverified] である。
- **規範値。** 異議期間と閾値署名クォーラムは相手方の権利を決める規範値であり、正準ポリシーの下では版管理付き公開が原則である。本仕様がそのような値を非公開または未定義に置く箇所では、相手方は対応する権利を検証できないのであり、検証可能な保証があるかのように書かず、その箇所で明記しなければならない。（本節は分類を行うもので、そのような値を設定・公開するものではない。）


#### 3. 受け手側・学習重み付けプロファイル（`weight_profile.json`）

受け手側（Consumer）の損失重み付け方程式 $\mathcal{L}_{\text{weight}}(r, t)$ を実装するため、API は PyTorch / JAX 等のデータローダーが直接読み込む機械可読な校正マニフェスト（`GET /v1/profiles/weight-profile`）を配信する。

$$\mathcal{L}_{\text{weight}}(r, t) = \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right) \cdot \exp\left( -\lambda_{\text{decay}} \cdot \frac{t - t_{\text{issue}}(r)}{\text{TTL}(\text{Assurance}_{\text{eff}})} \right) \cdot \left( 1 - \rho_{\text{syn}}(r) \right)^{\beta}$$

##### 3.1 プロファイル・マニフェスト構造（Public 公開参照テンプレート）
```json
{
  "profile_version": "1.0.0",
  "domain_target": "FOUNDATION_GENERAL_V1",
  "calibration_source": "FOUNDRY_CORE_DYNAMIC",
  "tier_parameters": {
    "tier_1": {
      "label": "一次物理・公的アンカー保証データ",
      "eta_tier": 1.0,
      "ttl_seconds": "[PROPRIETARY_CALIBRATION]",
      "min_sampling_quota": 0.60
    },
    "tier_2": {
      "label": "検証済みR&D・エンクレーブ隔離テレメトリ",
      "eta_tier": "[PROPRIETARY_CALIBRATION]",
      "ttl_seconds": "[PROPRIETARY_CALIBRATION]",
      "max_sampling_quota": 0.35
    },
    "tier_3": {
      "label": "エッジ軽量・外部クレデンシャルブリッジ",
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

##### 3.2 受け手側（Consumer）DataLoader 統合ルール
1. **ゼロ重み強制ゲート：** `validity_gate.is_valid == false` または `revocation_state.rev_code != 0` を示すレコードには、必ず $\mathcal{L}_{\text{weight}} = 0.0$ を割り当て、フォワードパス（順伝播）のバッチ構築前に破棄しなければならない（MUST）。
2. **汚染サーキットブレーカー：** `provenance_metrics.synthetic_contamination_ratio`（$\rho_{\text{syn}}$）が `hard_cutoff_rho_syn` を超過した場合、再帰的なモデル崩壊の緩和を意図して[要実証]事前学習エポックから該当レコードを除外しなければならない。カットオフ値自体はここでは変更しない。その較正は未解決であり（`ISSUES.ja.md` Issue #06）、規範的閾値として扱う前に要判断である。
3. **動的プロファイル更新：** 学習クラスターはエポックの境界ごとに `/v1/profiles/weight-profile` をポーリングし、[Foundry Core / Proprietary Calibration] によって校正された最新の減衰定数を取得することが推奨される。