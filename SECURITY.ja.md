### セキュリティポリシーおよび機関向けアクセス規定 (SECURITY.ja.md)

*[English Version (SECURITY.en.md)](./SECURITY.en.md)*

**ドキュメントID** : VFUEL-API-SEC
**適用範囲** : Public 仕様および Foundry Core 境界ガバナンス
**設計補助** : AI-Assisted Structural Engineering

#### 1. 二層分離構造のセキュリティ境界

オープンなプロトコル相互運用性を損なうことなく、無賃スクレイピング搾取、シビル攻撃による偽リコール、および血統ロンダリングを無力化するため、**Validation & V-Fuel API** は **Public 仕様** と **プロプライエタリな Foundry Core 校正領域（[Foundry Core / Proprietary Calibration]）** の厳格な分離を強制する。

| 層 | 公開区分 | 管理対象コンポーネント |
| ------ | ------ | ------ |
| **Public Spec** | **公開 (MIT License)** | 給水アーキテクチャ、4つのシステム境界面、防衛論理（Patch-VF-01 – 05）、構造方程式（$V_{\text{fuel}}, \text{Assurance}_{\text{eff}}, \text{Rev}, \mathcal{L}_{\text{weight}}$）、REST/gRPC スキーマ、CDC カーソル、および Webhook 検証ルール。 |
| **Foundry Core** | **制限付き / 非公開** | 動的リコール閾値（$\theta_{\text{soft}}, \theta_{\text{hard}}$）、異議申し立てエスクロー窓期間（$\Delta T_{\text{escrow}}$）、保証ランク別有効期限（TTL）、減衰定数（$\lambda_{\text{decay}}, \beta$）、順列透かし導出鍵（$\pi_{u,\nu}$）、および動的課金レート（$c_{\text{base}}, c_{\text{bulk}}$）。 |

#### 2. 脆弱性報告ポリシー（協調的脆弱性開示）

暗号学者、分散システム研究者、および ML 安全エンジニアによる、**Public 仕様** または参照検証回路を対象としたセキュリティ報告を歓迎する。

##### 2.1 対象となる脆弱性クラス（In-Scope）

* **暗号学的健全性の欠陥：** 再帰的 SNARK 圧縮回路（Patch-VF-03）または閾値マルチシグ失効証明（Patch-VF-02）における偽造ベクター。
* **不変条件のバイパス：** 完全な再蒸留アンカーを経由せずに、Assurance Level C 入力が最小信頼継承則（Patch-VF-04）をすり抜ける手法。
* **リプレイおよび状態非同期：** ステートレス CDC カーソル（`sync_cursor`）における単調増加ノンスのロールバックや Exactly-Once 整合性違反を引き起こすエクスプロイト。
* **メータリング二重使用エクスプロイト：** 分散ゲートウェイ間での同時クォータリプレイ（Issue #10）を許容する暗号学的攻撃。

##### 2.2 対象外の報告（Out-of-Scope）

* [Foundry Core / Proprietary Calibration] 内の定数、透かし鍵、または内部の上流オラクルマッピングの開示を求める要求。
* 下流の受け手システムが `weight_profile.json` または `HARD_REVOKED` 指令を無視したことに起因するモデル性能の劣化。

##### 2.3 報告手順

* 悪用可能な暗号学的またはプロトコル上の脆弱性について、公開の GitHub Issue を **絶対に作成しないこと（DO NOT）** 。
* 下記の Security Response PGP 公開鍵を用いて報告内容を暗号化し、機関向けセキュリティチャネル経由で送信すること。
* 受領確認は **48時間以内** に行われ、公開アドバイザリの公表前に構造パッチの調整が実施される。

#### 3. 機関向けアクセスおよびエンタープライズ給水プロビジョニング（Foundry Core）

高スループットのバルク給水（`> 100,000 req/s`）、リージョン内ゼロエグレス・クラウド直接ピアリング（S3 / GCS / R2）、または TEE クリーンルームによるアンラーニング遵守証明（Issue #07）を必要とする基盤モデル研究所、国家研究コンソーシアム、およびエンタープライズ RAG 事業者は、機関向けオンボーディング手続きを経る必要がある。

##### 3.1 オンボーディング要件

1. **暗号学的契約者IDの付与：** `X-VFuel-Subscriber-ID` の紐付けおよび無歪み順列トレーシング帰属（Patch-VF-01）のためのハードウェア保護署名鍵のプロビジョニング。
2. **リコール遵守 SLA：** アクティブな学習クラスター全体において、サブ秒単位の `QUARANTINE` 隔離および `HARD_REVOKED` 系譜パージを強制する契約上のコミットメント。
3. **ステーク担保の預託：** 透かし漏洩または無断コーパス再配布が確認された場合に自動的な暗号学的スラッシング（没収）の対象となる、返還可能な SLA 担保金の預託。

#### 4. 暗号学的連絡窓口および PGP フィンガープリント

機密性の高い脆弱性報告および機関向けプロビジョニングの問い合わせは、すべて以下のプライマリ公開鍵で暗号化して送信すること。

```text
Key ID:      0x8F9E2A1B4C7D6E5F
Fingerprint: 4A91 8C2E 7B04 D3F6 9120  E5B8 8F9E 2A1B 4C7D 6E5F
UID:         V-Fuel Protocol Security & Calibration Governance <security@vfuel-spec.org>
Key Type:    Ed25519 / Curve25519 (Hybrid Post-Quantum Key Exchange Ready)
```