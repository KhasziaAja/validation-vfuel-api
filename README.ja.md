### Validation & V-Fuel API
**基盤モデル（LLM）学習パイプライン向けの高スループット・データ給水、リアルタイム来歴検証、および連鎖リコール（失効）インターフェース仕様**

*[English Version (README.md)](./README.md)*

> **成熟度タグ：** [定義済み]＝本仕様で定義されたもの（定義であり、実証的・法的な保証ではない）；[仮説]＝機構や安全性が未確立の設計仮説；[未実装]＝実装または完全なプロトコルが未規定；[要実証]＝測定・較正、または法務・運用上の検証が必要。タグは主張の意味を変えず、確信度のみを限定する。`ISSUES.ja.md` を引用する箇所は、その項目が解決するまで条件付き主張として読むこと。

> **核の仮説 [仮説]：** 系譜の格付けは最弱の祖先で上限が決まり、取消は下流へ伝播する。この二つを出口（API）で強制できれば、汚染の拡散と系譜ロンダリングを止められる。反証条件は第4節に示す。

*「一次データの精製はアーキテクチャの半分に過ぎない。血統の不変条件を強制し、データ汚染（Poisoning）の連鎖を封じ込め、下流の学習重み付けを校正するよう設計された決定論的な出口インターフェース[仮説]がなければ、純化されたデータであっても大規模基盤モデルの燃料として安全に供給することはできない。」*

#### 1. 概要と解決すべき課題
基盤モデル（Foundation Models）、自律型AIエージェント、および検索拡張生成（RAG）システムがペタバイト級の速度でWeb規模のコーパスを学習する現代において、未検証の合成データ（AI汚泥）や汚染データの混入による**モデル崩壊（Model Collapse / Autotoxicity）**が深刻な構造問題となっている。

上流の暗号学的来歴オラクルがデータ発生時点での物理実存や因果的労働を証明している一方で、**消費境界（Consumption Boundary）**には依然として以下の3つの構造的ギャップが存在する。

1. **レイテンシとスループットの不一致：** 基盤モデルパイプラインは、検証ボトルネックを起こさずに、ミリ秒単位の単一レコードリアルタイム照会（Fast-Path Validation）と、ペタバイト規模の大規模バルク給水（High-Throughput V-Fuel Ingestion）の双方を同時に要求する。
2. **血統ロンダリング（Lineage Laundering）：** 未検証または合成混じりのデータ（Assurance Level C）を、高信頼環境（エンクレーブ）内で単なる再ハッシュ化や軽微な形式変換に通すだけで、一次物理データ（Assurance Level A）のラベルを不正獲得する偽装が可能になってしまう。
3. **汚染混入および忘却（アンラーニング）連鎖の欠如：** データ供給後に遅延型のデータ汚染（Poisoning）、著作権侵害、または法的削除要請が発覚した際、下流のAIモデル群へ改ざん耐性と下流での執行が確立した失効および学習除外（アンラーニング）シグナルを伝播する標準規格が存在しない[仮説]（`ISSUES.ja.md` Issue #07「Verifiable Unlearning Compliance」参照）。

**Validation & V-Fuel API** は、上流の暗号学的来歴台帳と下流のAI学習・推論エンジンを接続するオープンな出口インターフェース規格を定義する。

#### 2. コア機能とアーキテクチャの守備範囲
本プロトコルは厳密に **出口側の検証および給水配信レイヤー** として機能する。生データ（大容量バイナリ）の中央集権的な保管やモデル内部の学習アルゴリズム強制は行わず、暗号学的検証レシート、ストリーミング・マニフェスト、および受け手側（Consumer）の学習重み付けプロファイルを提供する。

```text
[上流・暗号学的来歴オラクル (Upstream Cryptographic Provenance Oracles)]
    │  (署名済み V-Fuel マニフェスト & 再帰的 ZKP レシート)
    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    VALIDATION & V-FUEL API GATEWAY                      │
│                                                                         │
│  1. Fast-Path Validation (目標: O(1) 証明検証) [仮説]                 │
│     └─ 目標10ミリ秒未満 (ISSUES #01 参照)      │
│                                                                         │
│  2. High-Throughput V-Fuel Ingestion (Arrow / Parquet / gRPC バルク給水) │
│     └─ 順列トレーシング[仮説] & 差分同期 CDCカーソル[仮説]     │
│                                                                         │
│  3. Cascading Revocation Webhook (隔離警告 -> 確定失効の2段階リコール)   │
│     └─ 閾値マルチシグによる汚染隔離と Merkle-DAG 下流への系譜遮断伝播   │
│                                                                         │
│  4. Stateless Metering & Quota Control [仮説]                          │
│     └─ ロックフリーなヘッダ検証；二重使用は未解決 (ISSUES #10)       │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
[基盤モデル学習パイプライン]                   [RAG & 自律型AIエージェント]
 (保証等級別・標準学習重み付け校正)                  (リアルタイム来歴・純度検証)
```

#### 3. コア数理モデル（Public 公開参照骨格）[定義済み]
本節の式は定義である[定義済み]。パラメータ、較正、およびそれらを実装する機構の性能・安全性は以下に記す別個のタグに従う。式が定義されていること自体は、それらの性質を確立しない。
##### 3.1 給水有効性ゲート（V-Fuel Validity Gate: $V_{\text{fuel}}$）
評価時刻 $t$ において照会された任意のレコード $r$ に対し、APIは複合的な有効性および純度ゲート $V_{\text{fuel}}(r, t)$ を算出する。

$$V_{\text{fuel}}(r, t) = \mathbb{I}\left( \text{Rev}(r, t) = 0 \right) \cdot \mathbb{I}\left( t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}}) \right) \cdot T_{\text{hash}}(r) \cdot \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right)$$

* $\mathbb{I}(\text{Rev}(r, t) = 0) \in \{0, 1\}$ ：バイナリ・リコール遮断ゲート。レコード $r$ またはその任意の祖先ノードが Quarantine（隔離： $\text{Rev}=1$ ）または HardRevoked（確定失効： $\text{Rev}=2$ ）へ遷移した瞬間、即座に $0$ へ落ちて供給を停止する。
* $\mathbb{I}(t - t_{\text{issue}}(r) \le \text{TTL}(\text{Assurance}_{\text{eff}})) \in \{0, 1\}$ ：保証ランク別の有効期限（TTL）を強制する鮮度ゲート。
* $T_{\text{hash}}(r) \in [0, 1]$ ： $O(1)$ 検証者の再帰的SNARK圧縮証明（Patch-VF-03）によって検証されることを想定した上流の暗号学的来歴純度スコア[仮説][要実証]。Prover スループットが取り込みに追随できるかは未解決であり（`ISSUES.ja.md` Issue #01「Resolving Prover Bottlenecks in Recursive SNARK Folding」参照）、現在の失効状態・TTL鮮度の確認は静的な折り畳み証明だけでは完結しない別途の状態照会である。
* $\eta_{\text{assurance}}(\text{Assurance}_{\text{eff}}) \in (0, 1]$ ：実効保証ランクに基づく上限係数（Assurance Level A： $1.0$ 、Assurance Level B および Assurance Level C は [Foundry Core / Proprietary Calibration] にて動的校正）。

##### 3.2 最小信頼継承則（Weakest-Link Provenance Invariant: Patch-VF-04）
軽微な後処理によって Assurance Level C 入力を Assurance Level A 出力へ不正昇格させる血統ロンダリングを防ぐため——祖先集合が完全かつ正しくアンカーされていることを条件とする[規則としては定義済み；システム性質としては仮説]——実効保証等級 $\text{Assurance}_{\text{eff}}(r)$（Assurance Level A が最強、B、C が最弱。下式では数値 $\{1, 2, 3\}$ で符号化し、$1$ = A、$2$ = B、$3$ = C とする）は、全体の有効等級が最も弱いリンクに引き下げられる形で、自身の処理等級 $\text{Assurance}_{\text{proc}}(r)$ および Merkle-DAG 上の全親ノード集合 $\mathcal{P}(r)$ の最低保証等級（数値の最大値）によって厳格に拘束される。

$$\text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right)$$

##### 3.3 2段階連鎖リコール状態遷移（Cascading Revocation: Patch-VF-02）
偽造されたリコール通知による競合AIモデルの「強制記憶消去（Lobotomy攻撃）」を緩和するため[仮説][要実証]——エスクロー窓の寸法決定は未解決であり（`ISSUES.ja.md` Issue #03「Optimal Sizing of the Quarantine Escrow Window」参照）、下流のアンラーニング遵守も現時点では検証できない（Issue #07）——リコール状態 $\text{Rev}(r, t) \in \{0: \text{Valid},\; 1: \text{Quarantine},\; 2: \text{HardRevoked}\}$ の遷移には、独立ノード群による閾値マルチシグ署名ウェイト $W_{\text{sig}}(r, t)$ と異議申し立てエスクロー窓 $\Delta T_{\text{escrow}}$ を必須とする。

$$\text{Rev}_{\text{local}}(r, t) = \begin{cases} 0 \text{ (Valid)} & \text{if } W_{\text{sig}}(r, t) < \theta_{\text{soft}} \\[8pt] 1 \text{ (Quarantine)} & \text{if } \theta_{\text{soft}} \le W_{\text{sig}}(r, t) < \theta_{\text{hard}} \;\lor\; \left( W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} < \Delta T_{\text{escrow}} \right) \\[8pt] 2 \text{ (HardRevoked)} & \text{if } W_{\text{sig}}(r, t) \ge \theta_{\text{hard}} \;\land\; t - t_{\text{trig}} \ge \Delta T_{\text{escrow}} \;\land\; \text{Dispute}(r) = 0 \end{cases}$$

上記のケース分けは、$r$ 自身に対する署名のみで決まる**局所状態**の定義である。$V_{\text{fuel}}$ ゲートが用いるリコール状態 $\text{Rev}(r, t)$ は、Merkle-DAG 上の全祖先集合 $\text{Anc}(r)$（$\mathcal{P}(r)$ は直接の親集合）への推移的閉包として定義する：

$$\text{Rev}(r, t) = \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}_{\text{local}}(u, t) = \max\left( \text{Rev}_{\text{local}}(r, t),\; \max_{p \in \mathcal{P}(r)} \text{Rev}(p, t) \right)$$

ここで空の親集合に対する最大値は $0$ とする。したがって $\text{Rev}(r, t) = 0$ であるのは $r$ と全祖先が Valid の場合に限られ、祖先のいずれかが Quarantine であれば $\text{Rev}(r, t) \ge 1$、HardRevoked であれば $\text{Rev}(r, t) = 2$ となり、$r$ 自身への署名がなくてもゲート $\mathbb{I}(\text{Rev}(r, t) = 0)$ は $0$ へ落ちる。これは Data Lineage & Provenance Spec（Layer 1.8）の $T_{\text{lineage}}$ ゲート $\mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right)$ と同じ祖先全体への max の形であり、$\text{Rev}$ 自体が祖先閉包済みのためその最大値は $\text{Rev}(r, t)$ に等しく、両ゲートは一致する。

##### 3.4 受け手側・標準損失重み付け関数（Assurance-Level-to-Weight Mapping）
下流の学習エンジンは、参照用の損失重み関数 $\mathcal{L}_{\text{weight}}(r, t)$ を用いて勾配更新の寄与度を校正する。

$$\mathcal{L}_{\text{weight}}(r, t) = \eta_{\text{assurance}}\left(\text{Assurance}_{\text{eff}}(r)\right) \cdot \exp\left( -\lambda_{\text{decay}} \cdot \frac{t - t_{\text{issue}}(r)}{\text{TTL}(\text{Assurance}_{\text{eff}})} \right) \cdot \left( 1 - \rho_{\text{syn}}(r) \right)^{\beta}$$

ここで $\rho_{\text{syn}}(r) \in [0, 1)$ は、該当レコードの系譜上における上流合成データ混入率を表す。本重み付けプロファイルは式としては[定義済み]であるが、サンプリング枠、減衰定数、汚染閾値は[要実証]であり、経験的には未較正である（`ISSUES.ja.md` Issue #06「Empirical Domain Calibration of Assurance-Level-to-Weight Mapping」参照）。

#### 4. 守備範囲・意図的スコープ外・破綻条件
##### 意図的スコープ外（本APIが実行しないこと）
1. **未検証生データ（AI汚泥）の受け入れとリアルタイム浄化：** 本APIは事前に蒸留・署名済みの V-Fuel レコードを供給する出口専用インターフェースであり、未検証のWebスクレイピングデータをリアルタイムで浄化する機能は持たない。
2. **意味論的・道徳的な検閲：** 検証は物理的・因果的来歴と血統の整合性のみを保証し、思想的・社会規範的な正しさの判定は一切行わない。
3. **大容量データ本体の無制限な中央ホスティング：** APIは軽量な暗号学的レシート、Arrow/Parquet ストリーム・マニフェスト、およびコンテンツ指向ポインタ（URI）のみを配信し、検証帯域を大容量バイナリストレージから分離する。
4. **ZKP秘匿ペイロードの復号・開示：** ゼロ知識証明は元の機密R&Dデータや生テキストを露出させることなく構造的適合性のみを検証する。

##### 反証可能性とシステム破綻条件（Failure Conditions）
以下の事象が恒常的に発生した場合、本仕様のアーキテクチャ的有効性は反証される。
1. **Prover レイテンシの逆転：** 再帰的SNARK圧縮証明の生成コストがリアルタイムのストリーミング給水スループットを恒常的に律速する（ $T_{\text{prove}} \gg T_{\text{ingest}}$ ）。
2. **検知不能な血統ロンダリング：** 攻撃者が物理コストを支払うことなく、合成データや根拠のない入力から有効な Assurance Level A 証明を生成できる。
3. **リコール機能の兵器化：** なりすましやシビル攻撃による偽のリコールWebhookが、正当な基盤コーパスに対する不正なアンラーニングを発火させる。
4. **エグレス帯域の窒息：** 検証証明の配信とペイロードのP2P/ダイレクトストレージ転送の分離に失敗し、中央サーバーのネットワーク転送料（Egress Cost）が照会収益を恒常的に上回る。

#### 5. 公開仕様と秘匿コアの境界（Public vs. Foundry Core）
敵対的なリバースエンジニアリング、無賃スクレイピング転売、およびリコール閾値の突破ハックを緩和するため[仮説]——非公開較正が実際にゲーミングを防ぐか、第三者検証可能性への代償が何かは本書では確立していない——本プロトコルは厳格な二層分離構造を採用する。

| 層 | ライセンス・公開区分 | 含まれる仕様およびコンポーネント |
| ------ | ------ | ------ |
| **Public Spec** | **公開（MIT License）** | ・給水アーキテクチャ、4つの境界面、5つの防衛パッチ（Patch-VF-01〜05）の論理構造<br>・5つのコア数理構造方程式の参照骨格<br>・Validation API、Arrowストリーミング・カーソル、リコールWebhook、標準JSON/Protobufスキーマ |
| **Foundry Core** | **非公開（Proprietary）** | ・リコール閾値 $(\theta_{\text{soft}}, \theta_{\text{hard}})$ とエスクロー窓 $\Delta T_{\text{escrow}}$ （[Foundry Core / Proprietary Calibration]）<br>・ランク別 $\text{TTL}$ 、ランク係数 $\eta_{\text{assurance}}$ 、減衰定数 $\lambda_{\text{decay}}$ 、合成ペナルティ指数 $\beta$ <br>・無歪み順列置換（ $\pi_{u, \nu}$ ）シード鍵、固有カナリアシード生成、動的課金レート $(c_{\text{base}}, c_{\text{bulk}})$ |

#### 6. リポジトリ構成
* [docs/01_architecture.en.md](./docs/01_architecture.en.md) / [docs/01_architecture.ja.md](./docs/01_architecture.ja.md)：システム境界、レッドチーミングで導出した5つの防衛パッチ（Patch-VF-01〜05）、および数理詳細。
* [docs/02_streaming_revocation.en.md](./docs/02_streaming_revocation.en.md) / [docs/02_streaming_revocation.ja.md](./docs/02_streaming_revocation.ja.md)：Arrow/Parquet/gRPC バルク給水、差分同期（CDC）カーソル、および2段階リコールWebhook仕様。
* [docs/03_schema_consumer.en.md](./docs/03_schema_consumer.en.md) / [docs/03_schema_consumer.ja.md](./docs/03_schema_consumer.ja.md)：Validation API エンドポイント、V-Fuel 標準JSON/Protobufスキーマ、Consumer側学習重みプロファイル、ステートレス課金ヘッダ仕様。
* [ISSUES.en.md](./ISSUES.en.md) / [ISSUES.ja.md](./ISSUES.ja.md)：外部貢献者向けの未解決技術・法務課題（Issue #01〜#10）。
* [SECURITY.en.md](./SECURITY.en.md) / [SECURITY.ja.md](./SECURITY.ja.md)：脆弱性報告ポリシーおよびエンタープライズ給水契約（Foundry Core）へのアクセス規定。
* [LICENSE](./LICENSE)：MIT License 標準テキスト。

#### 7. 貢献および機関向けアクセス
ストリーミング型再帰SNARKアグリゲータ（GPU/FPGA並列フォールディング）、無歪み順列透かしSDK、およびドメイン別学習重みベンチマークに関する Pull Request を歓迎する。未解決の研究課題については [ISSUES.ja.md](./ISSUES.ja.md) を参照されたい。

エンタープライズ規模のバルク給水契約、TEEクリーンルーム監査統合、または Foundry Core コアゲートウェイへの接続申請については、[SECURITY.ja.md](./SECURITY.ja.md) に記載された検証済み連絡窓口を参照すること。

--------------------------------------------------------------------------------

*Note on Authorship: 本仕様書の基本公理、システムアーキテクチャ、および境界条件は人間のアーキテクトによって設計され、構造の定式化、数式表記の整形、および日英バイリンガル技術翻訳の補助にAIが活用されている。*