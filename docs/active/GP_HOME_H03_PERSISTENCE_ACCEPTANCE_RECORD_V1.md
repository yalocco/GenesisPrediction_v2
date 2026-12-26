# GP HOME H03 永続化受入記録 V1

状態：後継受入候補 — 本記録の保存・遠隔検証・研究統括明示判定待ち。
Human承認：SET-GP-HOME-H03-PERSISTENCE-01、SET-GP-HOME-H03-PERSISTENCE-PUBLICATION-01（PP01〜PP06）。

## 保存証拠
Repository: yalocco/GenesisPrediction_v2, main.
基準HEAD：b380554b9e48378a96e403f78417ecb669c3f392
保存commit：2a28ff198758262523a3b45bdb4ea11ad2289d31
比較：ahead 1 / behind 0、指定3原本の追加のみ、対象外変更なし。

| ID | 正式Path | Bytes | SHA-256 | Git Blob |
|---|---|---:|---|---|
| A | docs/active/GP_HOME_H03_ACCEPTANCE_RECORD_V1.md | 4659 | 30fe430218da67c543d50d19ac8b9efd1752c01e5899dc6d1b52d2f1a863500a | 9a348c76346a22c8aecd642b7ac31ef4dd57d87c |
| B | docs/active/GP_HOME_H03_COLLECTED_EVIDENCE_V1.zip | 11293 | ca31a8301b7990d7bd8d95556da6d5aa6f1aa7af3b592696ac4ee0c87725754e | 73d466a64ab2193c1f76bfb1cfad175525754a26 |
| C | docs/active/GP_HOME_H03_EVIDENCE_MANIFEST_V1.json | 2431 | e57786d82646ebcc75f1299fb340ccc60fd333d6ba545eed7a293df708975cde | 0a1bc8e22ea2a19278fdf413ffa1979c190ac606 |

遠隔Base64取得から容量3/3、Git Blobメタデータ3/3一致。SHA-256は手元3原本の独立再計算値であり、遠隔SHA-256独立再計算は未実施。PP03の保存・差分確認は成立。GOV-010観測：2026-12-27 JST、保存報告後HEAD観測03:41:33.213、3原本取得完了観測03:41:35.817。主体：研究統括、AI実行環境時計、ミリ秒表示、精度独立保証なし。Human操作時刻ではない。本記録自身の保存・検証・発効観測は後続証拠に記録する。

## HP04審査受入・HP04-F01/F02対応
監査Work返却 GP-HOME-H03-PERSISTENCE-HP04-RETURN：IR01 PASS、IR02 CONDITIONAL PASS、IR03 PASS、IR04 PASS（暫定分類）、IR05 PASS、IR06 ELIGIBLE WITH CONDITIONS。31/31識別値一致、候補補正要求0。研究統括は条件付き受入。入力ZIPの別個の添付原本 GP_HOME_H03_HP01_EVIDENCE_CANDIDATE_V1(1).zip と手元Bの直接バイト比較は一致。(2)そのものとの直接比較は未成立。転送報告・再構成資料をnative証拠へ格上げしない。
HP04-F01：A・B・CのDRAFTおよびPS01〜06は歴史的状態として維持。TWL V1正式発効観測2026-12-27 03:17:27.342 JST、採用commit 0a4cfbba075262d39e871e40b779e1d217cd0536、全5担当ACK成立。旧24原本保全ZIP docs/active/GP_LEGACY24_RAW_CUSTODY_V1.zip はcommit b380554b9e48378a96e403f78417ecb669c3f392、91030 Bytes、SHA-256 6584f222c4d91ab45af08de49ec76ec0894d7f129e3ce00182252c7649bb2142、Blob 057f504711a53c9cc2ec769de27f1c9617db575f。遠隔検証観測03:32:01.365 JST。MC06ではHuman解除報告後、全ページのProject一覧にH03固定ZIPのみ残存、HEAD不変を確認（03:34:54.804 JSTのHEAD観測）。登録解除後の各担当復元実証・負担削減実測は未成立。旧24の定例依存再調査不要。TWL通常整理は必要ACKと有効なREADYを条件とする。
HP04-F02：本記録に保存識別値・承認・観測・留保・後継境界を記載。本記録の保存と遠隔確認、明示受入および必要ACKまで対応完了とはしない。

## 受入範囲と残存条件
H03 8/8限定完了、ACCEPTED — CONDITIONALを維持。6経路直下1305ファイル、272ディレクトリ、106245982 Bytesは転送報告の再集計。下位内部、個別資産ハッシュ・内容・品質・科学的価値・予測精度・復元可能性は未確認。P1〜P4は暫定優先順位、全資産保持、廃棄根拠ではない。A記載の証拠不足6項目、HR01〜10、R-F01〜06、F08〜16、IR-F04、EG-F01、H03-06-F01〜10、U01〜12、M01〜08の留保を維持。M定義原本等未取得、EG-F01未解消。単一遠隔取得主体リスク維持。H02・H03-02成果非置換。AC10はH03限定終了、後続権限なし。

## 発効・後続工程
本記録はPP05のHuman保存、遠隔検証、研究統括明示判定後にH03永続化の条件付き受入を確定する。必要担当ACK後にPP06完了。H03固定ZIPはそれまでHOLD、整理は別途有効なREADYによる。HP06はN01〜06に基づくH04保全設計準備のみ。H04・H05 HOLD、追加PCアクセス、Codex再実行、研究実行、研究資産変更・削除、AI GitHub書込み、権限拡張なし。Human Authority Boundary維持。
