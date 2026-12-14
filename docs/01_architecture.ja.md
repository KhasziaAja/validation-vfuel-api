### 01. 給水アーキテクチャ、システム境界、および防衛パッチ仕様

*[English Version (01_architecture.en.md)](./01_architecture.en.md)*

**ドキュメントID** : VFUEL-API-01  
**適用範囲** : Public 仕様（MIT License）  
**設計補助** : AI-Assisted Structural Engineering

本書は、**Validation & V-Fuel API（蒸留済み高純度データ給水・検証インターフェース仕様）** のアーキテクチャ上の守備範囲、意図的スコープ外、4つの責任分界点（境界面）、5つの敵対的防衛パッチ（Patch-VF-01 〜 Patch-VF-05）、およびコア数理モデルの形式構造を定義する。

--------------------------------------------------------------------------------

#### 1. できること・できないこと・システム境界面

##### 1.1 できること（コア機能 / In-Scope）

* **ミリ秒単位のリアルタイム来歴照会（Fast-Path Validation）[仮説][要実証]：** 照会されたレコードハッシュを上流の暗号学的レシートと照合し、$O(1)$ 検証者の証明確認によって目標10ミリ秒未満のレイテンシで複合有効性（$V_{\text{fuel}}$）および実効保証ランク（$\text{Assurance}_{\text{eff}}$）を返却するよう設計される。これは実測された保証ではなく目標である。Prover スループットは未解決であり（`ISSUES.ja.md` Issue #01）、現在の失効状態・TTL鮮度の確認には静的な折り畳み証明を超えた状態照会が必要である。
* **大規模バルク・ストリーミング給水（High-Throughput V-Fuel Ingestion）：** ステートレスな変更データキャプチャ（CDC）カーソル[仮説]——分岐・分断下での exactly-once 配送は未解決である（`ISSUES.ja.md` Issue #05「Exactly-Once Consistency in Stateless CDC Cursors」）——およびバッチ圧縮された Merkle 包含証明を用い、Apache Arrow、Parquet、および gRPC ストリーム経由で数百万〜数億レコード規模のデータセットを高速配信する。
* **2段階連鎖リコール通知（Cascading Revocation Webhook）[プロトコルとしては定義済み；防護としては仮説]：** 閾値マルチシグによる汚染警告および Merkle-DAG 系譜の失効イベントを下流の学習パイプラインへ伝播し、即時の取り込み停止（Quarantine）と確定した忘却指令（HardRevoked）を分離する。エスクロー窓の寸法（`ISSUES.ja.md` Issue #03）、検証可能な下流アンラーニング（Issue #07）、1秒未満の外部失効ブリッジ（Issue #08）は未解決である。
* **受け手側・学習重み付け校正（Assurance-Level-to-Weight Mapping）[形式としては定義済み；要実証]：** 実効保証ランク、時間的鮮度、および合成データ混入率でパラメータ化された標準サンプリング比率および損失関数重みプロファイル（`weight_profile.json`）を提供する。比率と定数がいずれのドメインで適切に較正されているかは未解決である（`ISSUES.ja.md` Issue #06）。
* **ロックフリー・ステートレスメータリング（Stateless Metering & Quota）[仮説][未実装]：** 中央データベースのロック競合を発生させることなく、暗号学的 API ヘッダおよびゼロ知識バウチャーを介して検証クォータと課金クレジットを検証することを意図する。ロックフリーな署名確認だけでは、エッジゲートウェイ間でのバウチャーの並行リプレイ（二重使用）を防げない。その耐性は未解決であり（`ISSUES.ja.md` Issue #10「Offline Double-Spend Resistance in Lock-Free Stateless Metering」）、クォータ執行は未規定のリプレイ検出・スラッシングまたは状態機構を条件とする。

##### 1.2 できないこと（意図的スコープ外 / Out-of-Scope）

* **外部モデルの内部学習プロセスの強制・監査：** 本 API は校正済みの損失重みプロファイルを提供するが、外部の基盤モデルエンジンがプロプライエタリな GPU クラスター内で実際にその重みを適用したか否かまでは強制・監査しない。
* **未検証生データ（AI汚泥）のリアルタイム浄化：** 本 API は事前に蒸留済みの V-Fuel レコードを供給する出口専用パイプラインであり、未検証のWebスクレイピングデータをリアルタイムで受け入れて監査・浄化する機能は持たない。
* **意味論的・政治的・道徳的な検閲：** 検証は物理的・因果的来歴と血統の整合性のみを保証し、思想的・社会規範的な適合性の判定は一切行わない。
* **大容量バイナリペイロードの無制限な中央ホスティング：** 検証証明の配信帯域をストレージ容量から分離するため、本 API は暗号学的レシートとコンテンツ指向ポインタ（URI）のみを配信し、巨大な生ファイル本体の無制限な保管は行わない。
* **ZKP秘匿ペイロードの復号・開示：** ゼロ知識証明によって秘匿された機密R&D生データや生テキストを、API 経由で復号・抽出することは原理的に不可能である。

##### 1.3 4つのシステム境界面（I/O & 責任分界点）

| 境界面 | 境界のこちら側（本APIの責任領域） | 境界の向こう側（外部・責任外） | 接続インターフェース（規格） |
| ------ | ------ | ------ | ------ |
| **① 上流蒸留と下流給水の境界**<br>（Audit vs. Distribution） | 検証済み証明書の高速インデックス化、バルク配信、差分カーソル管理、リコール通知の発火 | 生データの収集、物理アリバイ監査、三重浄化スコアの算出ロジックそのもの | **V-Fuel Manifest & Schema v1.0**<br>（上流証明台帳から署名済みメタデータのみを受領） |
| **② API提供とAI学習の境界**<br>（Provider vs. Consumer） | 保証ランクの提示、標準サンプリング重み付けプロファイルの提供、Merkle検証ライブラリの供給 | LLM側の実際の学習パイプライン実装、モデル崩壊の最終責任、推論結果の品質保証 | **Validation REST/gRPC API & Arrow Stream**<br>（受け手側が自己責任で重み付けを適用する契約境界） |
| **③ 公開規格と秘匿課金・制御の境界**<br>（Public Open vs. Foundry Core Closed） | **Public層（公開）**：照会エンドポイント定義、JSON/Protobufスキーマ、SDK検証器、Webhookリコール仕様 | **Foundry Core層（秘匿）**：照会手数料の動的プライシング、大口クローラー向けレート制限閾値、不正スクレイピング検知エンジン | **Metering & Auth Header Protocol**<br>（Foundry Core層は認証トークン検証と課金カウントのみをブラックボックス実行） |
| **④ 検証証明とデータ実体の境界**<br>（Metadata vs. Payload） | ハッシュ整合性、ZKP有効性、親ノード系譜（Lineage）、有効期限・リコール状態の保証 | 外部S3/IPFS/P2Pストレージ上のファイル可用性、機密データの暗号鍵管理 | **Content-Addressable URI & ZKP Receipt**<br>（データ本体と証明書を分離し、ハッシュで結合） |

--------------------------------------------------------------------------------

#### 2. レッドチーミング防衛パッチ（Patch-VF-01 〜 05）

外部クローラー、競合モデル運営者、および悪意あるデータブローカーからの敵対的攻撃ベクトルを無力化するため、本プロトコルは以下の5つの構造パッチを実装する。

##### 2.1 Patch-VF-01: 無歪み順列トレーシング＆カナリアシード（Lossless Permutation Watermarking）

* **対象となる攻撃：** シビル・クローラー（ハイドラ・クラスター）による無賃・低単価スクレイピング吸い上げと、「独自クレンジング済みコーパス」としての無断再パッケージ転売。
* **防衛メカニズム[一部定義済み；一部仮説]：** バルク配信（Apache Arrow / Parquet ストリーム）において、配信される各ペイロードレコード自体のビット列を改変しない（Bit-exact）よう規定し[定義済み]、契約者ID $u$ とバッチノンス $\nu$ に基づく擬似ランダム置換 $\pi_{u, \nu}$ によって **配信レコードの配列順序およびリーフ順序を顧客固有化** する。さらに、契約組織ごとに一意な希少追跡レコード（カナリアシード）を極低確率で混入する（注：カナリア混入はレコードを追加するため、配信ストリームは元コーパスと同一ではない）。
* **帰結[仮説]：** 流出または無断転売されたデータセットが検出された場合、置換順序および／またはカナリア部分集合が漏洩後も保持されていれば、漏洩元アカウントの帰属特定に使える可能性がある。敵対者によるシャッフルやサブサンプリングへの耐性は未解決であり（`ISSUES.ja.md` Issue #02「Formalizing Bit-Exact Lossless Subscriber Tracing」参照）、「数理的に特定」は順序・カナリア保持型の漏洩に限る条件付き主張として読むこと。認証剥奪・違約金執行への接続も別途の執行機構を要する。

##### 2.2 Patch-VF-02: 閾値マルチシグ失効証明＆隔離窓（Cascading Revocation Webhook）

* **対象となる攻撃：** 偽造されたリコール通知やリプレイ攻撃を悪用し、競合他社の基盤モデルがすでに学習済みの正当な基礎データ（Assurance Level A）に対して不正なアンラーニング（強制記憶消去 / Lobotomy攻撃）を発火させる妨害工作。
* **防衛メカニズム：** リコール処理を、即時の新規取り込み停止を行う **隔離警告（Quarantine / Soft-Freeze）** と、下流へ忘却指令を確定させる **確定失効（HardRevoked）** の2段階に分離する。確定失効の発火には、互いに独立した検証ノード群による閾値マルチシグ署名（$W_{\text{sig}} \ge \theta_{\text{hard}}$）、リプレイ防止ノンス、および反証用の異議申し立てエスクロー窓（$\Delta T_{\text{escrow}}$）の通過を必須とする。

##### 2.3 Patch-VF-03: 再帰的SNARK圧縮証明による $O(1)$ 検証（Recursive Proof Folding）

* **対象となる攻撃：** 数百万世代の親ノードが複雑に分岐・循環する超深層 Merkle-DAG 証明リクエストを大量送信し、検証サーバーやクライアント SDK の再帰展開計算をパンクさせる「Zip-Bomb型検証DoS攻撃」。
* **防衛メカニズム[仮説][要実証]：** API ゲートウェイおよび検証 SDK において、親ハッシュを遡る再帰的なグラフ展開を設計上禁止する。上流の来歴台帳の更新が単一の固定サイズ暗号証明へ折り畳まれる **再帰的ゼロ知識証明（Recursive Proof Folding: Nova / Halo2 等）** が実現すれば、検証者作業量は祖先深さに対して $O(1)$ になることが意図される。ただしこれはエンドツーエンドのレイテンシ（目標10ミリ秒未満）を保証しない。Prover スループット（`ISSUES.ja.md` Issue #01）と現在の失効状態・TTL鮮度照会は静的な証明確認の外にある。

##### 2.4 Patch-VF-04: 最小信頼継承則（Weakest-Link Provenance Invariant）

* **対象となる攻撃：** 未検証または合成データ混じりの Assurance Level C データを、Assurance Level A 認定エンクレーブ内の軽微な形式変換や再ハッシュ化に通すだけで Assurance Level A ラベルへ不正昇格させる「血統ロンダリング攻撃」。
* **防衛メカニズム[規則としては定義済み；システム性質としては仮説]：** データの保証ランクは最後の処理者ではなく、その生成に関与した全祖先ノード（Merkle-DAG上流）の **最も低い保証ランク（最弱の環）によって上限が拘束される** と定義する。ただしこれは申告された親・祖先集合が完全であることを条件とする。下位ランクのデータを上位へ引き上げるには、上流の三重監査パイプラインを最初から全工程フルパスした新規独立アンカー証明の発行を必須とする[要件としては定義済み；監査が主張される保証を実際に再確立するかは仮説／要実証]。

##### 2.5 Patch-VF-05: 暗号化シュレッディング＆ポインタ分離（Cryptographic Shredding）

* **対象となる攻撃：** バルク供給データ内に著作権侵害物や個人情報保護法（GDPR等）の削除権対象が含まれていた場合における、不変台帳の消去不能性と法的コンプライアンスの衝突。
* **防衛メカニズム：** API はデータ実体を保持せず、コンテンツ指向ストレージポインタ（URI）と証明メタデータのみを配信する（ポインタ分離）。さらに、台帳上のメタデータやキャッシュ実体はレコード単位の個別対称鍵で暗号化されており、法的削除要請が確定した際は **該当レコードの復号鍵を物理破棄（Cryptographic Shredding）** することで、Merkle-DAG 全体のハッシュ整合性を破壊することなく対象データを計算量的に復元不能化するよう設計される[仮説]。ただし全ての鍵・暗号文コピーが実際に破棄されることを条件とする。残存するハッシュ／コミットメントが法定消去（GDPR等）を満たすかは未検証の法務問題であり（`ISSUES.ja.md` Issue #09「Statutory Erasure Compliance (GDPR) Under Immutable Hash Ledgers」参照）、本機構は構造上シュレッディング互換であるに留まり、法的適合が確立したものではない。なお法定消去を閾値署名＋エスクローの失効経路に通すと遅延しうるため、即時消去の別経路は要判断である。

--------------------------------------------------------------------------------

#### 3. コア数理モデル（Public 公開参照構造式）

##### 3.1 給水有効性ゲート（$V_{\text{fuel}}$）

評価時刻 $t$ において照会されたレコード $r$ に対する複合有効性スコア $V_{\text{fuel}}(r, t) \in [0, 1]$ は以下で定義される。

$$V_{\text{fuel}}(r, t) = \mathbb{I}\left( \text{Rev}(r, t) = 0 \right) \cdot \mathbb{I}\left( t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}}) \right) \cdot T_{\text{hash}}(r) \cdot \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right)$$

* $\mathbb{I}(\text{Rev}(r, t) = 0) \in \{0, 1\}$ ：リコール遮断ゲート。$\text{Rev}(r, t) \ge 1$ となった瞬間に $0$ へ落ちる。
* $\mathbb{I}(t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}})) \in \{0, 1\}$ ：保証ランク別の有効期限（TTL）を判定する鮮度ゲート。
* $T_{\text{hash}}(r) \in [0, 1]$ ：$O(1)$ の再帰的SNARK圧縮証明によって検証される上流の来歴純度スコア。
* $\eta_{\text{assurance}}(\text{Assurance}_{\text{eff}}) \in (0, 1]$ ：実効保証ランク上限係数（Assurance Level A $= 1.0$、Assurance Level B および Assurance Level C は [Foundry Core / Proprietary Calibration] にて動的校正）。

##### 3.2 最小信頼継承則（Patch-VF-04）

処理等級 $\text{Assurance}_{\text{proc}}(r)$ および親ノード集合 $\mathcal{P}(r)$ を持つレコード $r$ の実効保証等級 $\text{Assurance}_{\text{eff}}(r)$ は以下の通り決定される。保証等級は Assurance Level A（最強）／B／C（最弱）であり、下式では数値 $\{1, 2, 3\}$（$1$ = A、$2$ = B、$3$ = C）で符号化するため、$\max$ は最も弱い（最低の）等級を選択する。すなわち全体の有効等級は最も弱いリンクに引き下げられる。

$$\text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right)$$

新規の独立物理アンカー証明が発行された場合（$\mathcal{P}(r) = \emptyset$）にのみ、$\text{Assurance}_{\text{eff}}(r) = 1$（Assurance Level A）へのリセットが許可される。

##### 3.3 2段階リコール状態遷移（Patch-VF-02）

独立検証ノード群の署名ウェイト総和 $W_{\text{sig}}(r, t)$、最初の閾値超過トリガー時刻 $t_{\text{trig}}$、および異議申し立てフラグ $\text{Dispute}(r) \in \{0, 1\}$ により、リコール状態 $\text{Rev}(r, t) \in \{0, 1, 2\}$ は以下の状態遷移に従う。

$$\text{Rev}_{\text{local}}(r, t) = \begin{cases} 0 \text{ (Valid)} & \text{if } W_{\text{sig}}(r, t) < \theta_{\text{soft}} \\[8pt] 1 \text{ (Quarantine)} & \text{if } \theta_{\text{soft}} \le W_{\text{sig}}(r, t) < \theta_{\text{hard}} \;\lor\; \left( W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} < \Delta T_{\text{escrow}} \right) \\[8pt] 2 \text{ (HardRevoked)} & \text{if } W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} \ge \Delta T_{\text{escrow}} \;\land\; \text{Dispute}(r) = 0 \end{cases}$$

上記のケース分けは、$r$ 自身に対する署名のみで決まる**局所状態**の定義である。$V_{\text{fuel}}$ ゲートが用いるリコール状態 $\text{Rev}(r, t)$ は、Merkle-DAG 上の全祖先集合 $\text{Anc}(r)$（$\mathcal{P}(r)$ は直接の親集合）への推移的閉包として定義する：

$$\text{Rev}(r, t) = \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}_{\text{local}}(u, t) = \max\left( \text{Rev}_{\text{local}}(r, t),\; \max_{p \in \mathcal{P}(r)} \text{Rev}(p, t) \right)$$

ここで空の親集合に対する最大値は $0$ とする。したがって $\text{Rev}(r, t) = 0$ であるのは $r$ と全祖先が Valid の場合に限られ、祖先のいずれかが Quarantine であれば $\text{Rev}(r, t) \ge 1$、HardRevoked であれば $\text{Rev}(r, t) = 2$ となり、$r$ 自身への署名がなくてもゲート $\mathbb{I}(\text{Rev}(r, t) = 0)$ は $0$ へ落ちる。これは Data Lineage & Provenance Spec（Layer 1.8）の $T_{\text{lineage}}$ ゲート $\mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right)$ と同じ祖先全体への max の形であり、$\text{Rev}$ 自体が祖先閉包済みのためその最大値は $\text{Rev}(r, t)$ に等しく、両ゲートは一致する。

##### 3.4 受け手側・標準損失重み付け関数（Assurance-Level-to-Weight Mapping）

下流の基盤モデル学習エンジンは、モデル崩壊の緩和を意図して[要実証]（`ISSUES.ja.md` Issue #06 参照）、以下の標準重み関数 $\mathcal{L}_{\text{weight}}(r, t)$ を用いて各レコードの勾配更新寄与度を調整する。

$$\mathcal{L}_{\text{weight}}(r, t) = \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right) \cdot \exp\left( -\lambda_{\text{decay}} \cdot \frac{t - t_{\text{issue}}(r)}{\text{TTL}(\text{Assurance}_{\text{eff}})} \right) \cdot \left( 1 - \rho_{\text{syn}}(r) \right)^{\beta}$$

* $\rho_{\text{syn}}(r) \in [0, 1)$ ：該当レコードの Merkle-DAG 祖先系譜における上流合成データ混入率。
* $\lambda_{\text{decay}} > 0$ および $\beta \ge 1$ ：時間減衰定数および合成混入ペナルティ指数（具体的な校正値は [Foundry Core / Proprietary Calibration] にて管理）。

##### 3.5 無歪み順列トレーシング＆ステートレス課金（Patch-VF-01 / Stateless Metering）[式としては定義済み；機構としては仮説]
以下のエントロピー下限と課金式は定義である。置換の帰属性（Issue #02）とステートレス課金の二重使用耐性（Issue #10）は `ISSUES.ja.md` で未解決である。

1. **無歪み順列トレーシング：** バッチサイズ $N$ のレコード集合 $B$ を契約者 $u$（バッチノンス $\nu$）へ配信する際、各レコードのビット列を変更せず、擬似ランダム置換 $\pi_{u, \nu}$ によって配信配列順序のみを固有化する。

$$\text{Stream}_{u}(B) = \pi_{u, \nu}(B), \quad H(\pi_{u, \nu}) \ge \log_2(N!) - \epsilon_{\text{coll}}$$

2. **ステートレス・メータリング：** リクエストあたりの消費クレジット $C_{\text{req}}$ は、基本照会コスト $c_{\text{base}}$ とバルク給水レコード数 $N$ に比例する従量コスト $c_{\text{bulk}}$ の線形結合として API ヘッダ上で計算される。

$$C_{\text{req}} = c_{\text{base}} + c_{\text{bulk}} \cdot N \cdot \mathbb{I}(\text{Mode} = \text{Stream})$$

--------------------------------------------------------------------------------

#### 4. 公開仕様と秘匿コアのパラメータ境界

| 数理・プロトコル要素 | Public Spec（公開） | Foundry Core（秘匿） |
| ------ | ------ | ------ |
| **構造方程式の骨格** | $V_{\text{fuel}}, \text{Assurance}_{\text{eff}}, \text{Rev}(r, t), \mathcal{L}_{\text{weight}}, \text{Stream}_{u}, C_{\text{req}}$ の変数関係式 | 該当なし（すべて Public 層にて公開） |
| **リコール判定閾値・窓** | 2段階状態遷移（Quarantine $\to$ HardRevoked）の論理構造 | $\theta_{\text{soft}}, \theta_{\text{hard}}$ の署名ウェイト閾値および $\Delta T_{\text{escrow}}$ の秒数 |
| **学習重み・減衰定数** | 保証ランク別プロファイル（`weight_profile.json`）のインターフェース構造 | ランク別 $\text{TTL}$、係数 $\eta_{\text{assurance}}$、減衰定数 $\lambda_{\text{decay}}$、指数 $\beta$ |
| **トレーシング＆課金定数** | 順列置換 $\pi_{u, \nu}$ および線形課金式 $C_{\text{req}}$ の形式定義 | 置換シード生成秘密鍵、カナリアシード抽出論理、動的レート $(c_{\text{base}}, c_{\text{bulk}})$ |