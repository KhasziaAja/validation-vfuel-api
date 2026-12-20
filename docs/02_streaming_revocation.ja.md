### 02. 大規模バルク給水、差分同期カーソル、および連鎖リコール仕様

[*English Version (02_streaming_revocation.en.md)*](./02_streaming_revocation.en.md)

**ドキュメントID** : VFUEL-API-02

**適用範囲** : Public 仕様（MIT License）

**設計補助** : AI-Assisted Structural Engineering

本書は、ペタバイト規模の大規模データ給水（High-Throughput V-Fuel Ingestion）のための転送プロトコル、ステートレスな変更データキャプチャ（CDC）同期カーソル[仮説]（exactly-once 配送は未解決：`ISSUES.ja.md` Issue #05）、順列ベースの契約者トレーシング（Patch-VF-01）[仮説]（シャッフル／サブサンプリング下の帰属は未解決：Issue #02）、および2段階閾値リコール Webhook プロトコル（Patch-VF-02）[プロトコルとしては定義済み]を定義する。

#### 1. 大規模バルク給水アーキテクチャ（High-Throughput V-Fuel Ingestion）

数百万〜数億レコード規模のデータセットを基盤モデル学習クラスターへストリーミング配信する際のエグレス（外部転送）帯域ボトルネックを回避するため、本プロトコルは **暗号学的マニフェストのストリーミング配信** と **コンテンツ指向バイナリペイロードの転送** を完全に分離する。

```text
[Validation & V-Fuel API Gateway]
  ├─ 制御・証明プレーン (gRPC / HTTP2 Stream)
  │   ├─ Apache Arrow IPC RecordBatches (レシート, Assurance_eff, 再帰的SNARK証明)
  │   └─ 無歪み順列トレーシング配列 (Patch-VF-01)
  │
  └─ データ実体プレーン (分離されたゼロエグレス転送)
      ├─ クラウド間直接ピアリング (S3 / GCS / R2 コンテンツ指向 URI)
      └─ 分散 P2P / IPFS コンテンツ指向ストレージメッシュ
```

##### 1.1 サポートされるワイヤフォーマット

* **ストリーミングモード（`gRPC` + `Apache Arrow IPC`）：** 連続学習（Continual Learning）パイプラインおよびリアルタイム ETL ワーカー向け。暗号学的メタデータ、再帰的圧縮証明レシート、およびコンテンツ指向ペイロードポインタ（URI）を格納したカラムナ形式の RecordBatch フレームをストリーミング配信する。
* **スナップショット・バッチモード（`Apache Parquet` + `Merkle-ZKP Manifest`）：** オフラインの事前学習エポック向け。発行元の来歴オラクルによって署名されたルートマニフェストを伴うパーティション分割済み Parquet ファイルを配信する。

##### 1.2 無歪み順列トレーシング＆カナリアシード（Patch-VF-01）

ペイロードレコード自体を改変することなく、V-Fuel コーパスの無断スクレイピングや商業的再パッケージ転売を抑止し、条件付きで帰属特定するため[仮説]（`ISSUES.ja.md` Issue #02 参照）、以下の機構を適用する。

1. **ビット完全性（Bit-Exact）の保持[定義済み]：** サイズ $N$ のバッチ $B$ 内に含まれる基礎データレコード $r \in B$ の数値や文字列は、改変・丸め処理・合成ノイズ注入を受けないよう規定される。（項目3のカナリアレコードは追加レコードであり、元の各レコードがビット完全でも、配信ストリームは挿入と順序の点で元コーパスと異なる。）
2. **暗号学的順列順序付け：** 契約者識別子 $u$ およびバッチセッションノンス $\nu$ に対し、ゲートウェイは鍵付き擬似ランダム置換 $\pi_{u, \nu}$ を適用し、Arrow RecordBatch または Parquet 行グループ内の配信レコード順序のみを固有化する。
3. **カナリアシードの割り当て：** 各契約者のストリームには、契約者 $u$ 固有の割り当てスケジュールに基づく低頻度の正当な一次レコード群（Canary Seeds）が含まれており、漏洩したコーパスが未認可の第三者データセットに出現した際、順序／カナリア情報が漏洩後も保持されていれば帰属特定を可能にする[仮説]。敵対的シャッフルやサブサンプリング後の帰属は未解決である（`ISSUES.ja.md` Issue #02「Formalizing Bit-Exact Lossless Subscriber Tracing」参照）。 *(注：置換鍵の導出およびカナリアシード割り当てスケジュールは [Foundry Core / Proprietary Calibration] にて管理される。)*

#### 2. ステートレス差分同期カーソルプロトコル（CDC）

連続学習パイプラインでは、新規追加レコード、保証ランクの昇格（完全な再監査を経て Assurance Level C から Assurance Level A へ再蒸留・昇格したレコード）、およびリコール状態の変更を、重複取り込みや欠損なく決定論的に同期する必要がある。この exactly-once 性質は要件であって確立した保証ではない[仮説][未実装]。DAG分岐とネットワーク分断下では未解決である（`ISSUES.ja.md` Issue #05「Exactly-Once Consistency in Stateless CDC Cursors Across DAG Branches」参照）。カーソルの真正性、tombstone の保持・失効、カーソル巻き戻しへの防御も未規定であり、Issue #05 が解決するまで exactly-once セマンティクスに依存すべきではない。

##### 2.1 ハイブリッド論理時計（HLC）＆ DAG トポロジカルカーソル

API は同期状態を、受け手側（Consumer）が保持する不透明かつステートレスな base64url 形式のカーソルトークン（`sync_cursor`）へとエンコードする。

```json
{
  "cursor_version": "1.0",
  "hlc_timestamp": "2026-11-27T14:30:00.128Z#0042",
  "dag_epoch": 849201,
  "tier_filter": [1, 2],
  "state_digest": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
}
```

##### 2.2 差分イベント種別（`op_type`）

有効な `sync_cursor` を指定してポーリングまたはストリーミングを行うと、ゲートウェイは以下の順序付き差分イベントを発行する。

| `op_type` | イベントの意味論 | 受け手側（Consumer）パイプラインのアクション |
| ------ | ------ | ------ |
| `INSERT` | $V_{\text{fuel}}(r, t) > 0$ を満たす新規アンカー済み V-Fuel レコード。 | アクティブな学習／RAG 取り込みキューへレコードを追加する。 |
| `UPGRADE` | 既存レコードが完全な再監査を通過し、$\text{Assurance}_{\text{eff}}$ が昇格。 | 再サンプリングするか、損失重み $\mathcal{L}_{\text{weight}}(r, t)$ を上方修正する。 |
| `QUARANTINE` | レコードまたは祖先が $\text{Rev}(r, t) = 1$（隔離警告）に到達。 | 新規バッチサンプリングを即時停止し、ステージングバッファへ隔離保留する。 |
| `REVOKE` | レコードまたは祖先が $\text{Rev}(r, t) = 2$（HardRevoked）に到達。 | ストレージからパージし、機械学習の忘却処理（アンラーニング）または学習除外を実行する。 |
| `RESTORE` | 異議審査により申し立てが認容され（$\text{Dispute}(r) = 1$ かつ異議認容確定）、$\text{Rev} = 0$ へ復帰。 | ステージング隔離を解除し、通常の取り込み処理を再開する。 |

#### 3. 2段階連鎖リコール Webhook 仕様（Patch-VF-02）

偽造されたリコール通知による「下流LLMの強制記憶消去（Lobotomy攻撃）」を無力化しつつ、真のデータ汚染（Poisoning）や法的削除命令を迅速に封じ込めるため、リコールイベントは厳格に分離された2つのフェーズで実行される。

```text
[異常検知 / データ汚染 / 法的削除シグナル]
                    │
                    ▼  (署名ウェイト W_sig >= θ_soft)
┌───────────────────────────────────────────────────────────────────┐
│ STAGE 1: 隔離警告 (QUARANTINE / Rev = 1 / Soft-Freeze)            │
│ - レイテンシ: サブ秒単位の Webhook プッシュ通知                   │
│ - 効果: 新規給水および RAG 検索参照を即時停止 (V_fuel -> 0)       │
│ - 制約: 破壊的なモデルアンラーニング（重み消去）は絶対に行わない  │
└───────────────────┬───────────────────────────────────────────────┘
                    │
                    ├─── [異議申し立て認容確定 (Dispute = 1 / 棄却)] ──► RESTORE (Rev = 0)
                    │
                    ▼  (W_sig >= θ_hard かつ ΔT_escrow 経過 かつ Dispute = 0)
┌───────────────────────────────────────────────────────────────────┐
│ STAGE 2: 確定失効 (HARD REVOCATION / Rev = 2 / 連鎖系譜パージ)    │
│ - 証明: 閾値マルチシグ署名 + 単調増加ノンス (Monotonic Nonce)     │
│ - 効果: Merkle-DAG 下流の全子孫ノードを走査・失効させ、           │
│         アンラーニングおよび暗号化シュレッディングを義務付ける    │
└───────────────────────────────────────────────────────────────────┘
```

##### 3.1 Webhook HTTP ペイロード仕様

ゲートウェイは、`X-VFuel-Signature` ヘッダに Ed25519 / Dilithium ハイブリッド署名を付与した署名済み JSON イベントを HTTP POST で配信する。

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

##### 3.2 標準理由コード（`reason_code`）

* `POISONING_CONFIRMED`：上流の系譜において敵対的バックドア、ラベル反転、または合成データによるモデル崩壊汚染が確認された場合。
* `PROVENANCE_FALSIFIED`：事後監査において、上流のハードウェア証明または因果証明の偽装が判明した場合。
* `LEGAL_ERASURE_GDPR`：レコード単位の復号鍵物理破棄（暗号化シュレッディング：Patch-VF-05）を伴う法的削除要請が執行された場合[法的十分性については仮説]。これが法定消去（GDPR等）を満たすかは未検証であり（`ISSUES.ja.md` Issue #09 参照）、本コードはシュレッディング実施を記録するもので、法的適合の達成を意味しない。法定消去を閾値／エスクロー段階に通すと遅延しうるため、即時経路の分離は要判断である。
* `QUARANTINE_PRECAUTION`：マルチパーティ定足数検証の完了を待つ間の暫定的な Stage 1 隔離保留。

##### 3.3 受け手側（Consumer）の検証およびリプレイ防止ルール

下流の受け手システムは、アンラーニング処理を実行する前に以下の検証を**必ず（MUST）**強制しなければならない。

1. **単調増加ノンス検証：** 同一の `root_target_hash` に対して過去に処理済みのノンス以下の `monotonic_nonce` を持つ Webhook ペイロードはすべて拒否すること。
2. **フェーズ分離の強制：** `QUARANTINE`（`rev_code: 1`）を受信した段階で、重み消去や勾配上昇法によるアンラーニングを絶対に実行しないこと。アンラーニングは `HARD_REVOKED`（`rev_code: 2`）の暗号学的検証が完了した場合にのみ許可される。（なお、異議申し立て期間 $\text{Dispute}(r)=1$ 中は Stage 1 隔離に留まり、異議が認容された場合のみ `RESTORE` イベントにより $\text{Rev}=0$ へ復帰する。）
3. **Merkle-DAG 系譜走査：** ローカルで系譜インデックスを保持する受け手システムは、$\text{root\_target\_hash} \in \text{Ancestors}(c)$ を満たす全子孫レコード $c$ を一括で失効させること。

*(注：閾値 $\theta_{\text{soft}}$ 、 $\theta_{\text{hard}}$ 、および異議申し立てエスクロー期間 $\Delta T_{\text{escrow}}$ の具体的な校正値は [Foundry Core / Proprietary Calibration] 内で動的に制御される。)*

## 根拠付け・検証要件（第4弾 B-2）

状態注記（2026-12-20）: 以下の主張は [Hypothesis] / [Unverified] のままである。本節はそれらを根拠付けるものではなく、確立した主張として述べるために必要な証拠を具体化し、2026-12-20に確認した公式ソースのみを引用する。法的結論は断定しない。

### B2-6. 法定削除は閾値／エスクロー段階の後ろで待ってはならない
- 確認した公式条文: GDPR第17条（「不当な遅滞なく」消去される権利）、Regulation (EU) 2016/679、EUR-Lex https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679 （2026-12-20確認）。暗号シュレッディングが個別の実装で消去を満たすかは [Unverified] で法域依存である。
- 設計要件 [Defined as a requirement; Not implemented]: 法定削除は毒性対策の取消とは別経路とする。(1) 権限主体／管理者の署名で認証された削除要求は、theta_soft/theta_hard のクォーラムやエスクロー異議期間を待たず、即時にレコード単位の鍵破壊を実行する。(2) 削除に関する異議は実行後に扱う（監査ログ、レシート、救済）。実行前のゲートには決してしない。(3) 二段階プロトコルの「強制アンラーニング」対策は異常／汚染の取消にのみ適用し、法定義務を遅らせる手段に使えてはならない。(4) 各削除は範囲・方法・時刻を記録するレシートを発行し、法的適合を主張しないことを明記する。
- 依然必要な根拠: 法域ごとの弁護士検討——(a) シュレッディングの十分性、(b) 残存コミットメント／系統メタデータのリンク可能性、(c) モデル重みのアンラーニング義務の有無。
