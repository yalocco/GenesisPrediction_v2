# GP HOME H03 統合受入記録 V1

状態：DRAFT — NOT FORMALLY PERSISTED / NOT ADOPTED
承認：SET-GP-HOME-H03-PERSISTENCE-01（候補作成・検証のみ）
HP01：研究統括通知による ACCEPTED — CONDITIONAL。
H03 8/8限定完了・ACCEPTED — CONDITIONAL は再構成資料に記載された統括通知の要約であり、今回の新規受入判定ではない。

## 証拠と範囲
Bは入力ZIPの完全バイト複製（名称のみ変更）。01は転送報告でありCodex native原本ではない。02は会話再構成であり独立原本ではない。03は入力Manifest。正式GitHub文書・独立実行ログは今回未取得。H02・H03-02の既存成果を置換しない。

## 経路別集計（転送報告から独立加算）
|経路|直下ファイル|直下ディレクトリ|Bytes|
|---|---:|---:|---:|
|data/world_politics/|358|3|19868742|
|analysis/prediction/history/|0|266|0|
|analysis/prediction_backtests/|112|0|2692123|
|analysis/historical/|4|1|44295|
|analysis/fx/|788|0|81081728|
|data/fx/|43|2|2559094|
|合計|1305|272|106245982|

名称系列・日付範囲・更新日時・下位ディレクトリ・個別資産一覧はB内01の04〜05を参照（転送報告の範囲）。Observation JSON329、バックアップ26、Prediction履歴266、Backtests112、Historical4、FX日付付きOverlay776、日付付きDecision3。名称・更新日時は対象期間・内容・品質を証明しない。下位272内部は未調査。

## 暫定優先順位・依存・後続候補・留保
以下はB内02の再構成記述を引用して保持する。正式原本による独立確認ではない。

## P1〜P4（統合返却から再構成）
P1：Observation日付JSON329、Prediction履歴266、為替CSV、送金判断ログ、日付付きDecision。
P2：Backtests112、Historicalパターン4、events、Observation history、Miss Days/Events、クラス別評価。
P3：Overlay776、最新系列、Dashboard/Reports、Noise Forecast。
P4：Observationバックアップ26、.bad、_bad、FX Source .bad4。全資産維持、廃棄根拠ではない。
## 留保
HR01〜10、R-F01〜06、F08〜16、IR-F04、EG-F01、H03-06-F01〜10、U01〜12維持。前四系列の正式原本は未取得。EG-F01：研究フォルダ実効書込み制限独立証明なし。H03-06-F01〜10の詳細は01の05-4参照。
U01 Prediction内部構造、U02 下位272内部件数容量、U03 Observation日付連続性、U04 予測実績対応、U05 Backtests評価期間結果再現性、U06 為替CSV期間粒度欠損、U07 Historical出典年代、U08 FX Decision履歴範囲、U09 バックアップ差異、U10 永続化復元、U11 6経路外ログ資産、U12 個別原本SHA-256完全性。
PC直接実測・生ログ独立取得なし。GitHub直接取得制約、単一遠隔取得主体リスク、追加承認原文独立確認未成立。
## PS01〜06（再構成）
PS01 今回はCodex報告・工程指示使用、旧24文書直接参照なし。PS02 後続の技術文書依存未確定。PS03 共有ZIPのPE09目的達成、参照価値残存。PS04 ZIPのみ次回限定解除適格性審査候補、旧24維持。PS05 解除後代替取得保証未確認。PS06 CPS保全・代替確認と統括判定必要。登録変更なし。
## N01〜06（再構成）
N01 Prediction266内部構造件数容量、N02 Observation日付連続性、N03 データ予測評価対応、N04 重要原本保全状態、N05 Backtests内容再現性、N06 正式技術文書との構造照合。設計候補のみ、H04/05 HOLD。

## 証拠不足・検証境界
- Codex native export and raw execution logs
- initial SAFE STOP independent original file
- initial bounded execution Human approval original
- independent approval export and formal GitHub verification
- H03-07/08 separate Codex originals (not established; assistant integrated review instead)
- individual asset hashes and contents
M01〜M08は維持するが、正式定義原本未取得のため個別充足は未確認。H03-06-F01〜10はB内01の05-4を参照。H03-02安全試験は既存成果として再利用（再試験なし）。EG-F01未解消。PC状態・内容・個別資産ハッシュ・科学的妥当性は未検証。

## 保存・権限
HP04以降の独立審査・正式保存・採用は別工程。H04〜05 HOLD。AC10限定終了は再構成資料上の報告。追加PCアクセス、Codex再実行、研究資産変更、GitHub書込み、Project登録変更なし。Human Authority Boundary維持。保存候補の識別値はCおよび外部パッケージManifestで管理し、自己参照しない。
