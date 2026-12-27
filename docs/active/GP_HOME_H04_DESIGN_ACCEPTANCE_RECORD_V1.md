# GP HOME H04 正式設計受入記録 V1

Date: 2026-12-27 JST / Origin: STANDBY 研究復帰判定（研究統括）
状態：DP04 保存候補。DP05のHuman保存・遠隔検証およびDP06の明示受入・必要ACKまで正式適用未成立。
承認：SET-GP-HOME-H04-DESIGN-REVIEW-01（HD01〜06）、SET-GP-HOME-H04-DESIGN-PUBLICATION-01（DP01〜06）。Preflight実行承認を含まない。

## 1. 固定原本と保存証拠
基準HEAD：26badb6072992c9c90ac8b675dd494fc5cb226ad
固定ZIP保存commit：2f60f747c97014c64b794e83066ca4f61c9b1fdb
保存先：docs/active/GP_HOME_H04_DESIGN_REVIEW_DRAFT_V1.zip
Bytes：25731 / Files：7
SHA-256：fcd306d49c3491a62d12212a8311f071e78a1857f8cddc898f38572e932ca554
Git Blob：d895bf4ed6e0035f68328cc2b21e93f1dffc14c2
DP01遠隔確認：2026-12-27 21:10:09.473 JST、基準HEAD一致、予定2パス衝突なし。
DP02/03：Human保存報告後、研究統括がGitHub直接取得。比較はahead 1 / behind 0、上記ZIPのみadded、既存変更・削除なし。保存成立観測21:14:30.918 JST、遠隔読戻し観測21:14:32.217 JST（同日）。遠隔base64の長さ換算BytesおよびGit Blobメタデータ一致。遠隔SHA-256独立再計算は未実施。時計はAI実行環境時計、表示精度ms、正確性未認証。実commit時刻とは区別する。
DP04でローカル両ZIPを直接再読取り、Bytes・SHA-256・Git Blob、CRC、内包入力ZIPとの完全バイト一致、固定ZIP Manifest 18/18を確認。DP03の遠隔検証とは区別する。
入力ZIP：GP_HOME_H04_HD02_SOURCE_TRANSFER_V1.zip / 10848 Bytes / 3 files / SHA-256：12354c8112273cc4e4f6e0e0595e56ff026632fdffd1f58a45e82c9987e4998f / Git Blob：8b9e01ad62d8128fb6c82df4a7e200f660ceff24。固定ZIPのsource/に完全バイト同一で収録されるため別個のGitHub保存は不要とする（研究統括判断）。

## 2. 設計審査と適用関係
HD01〜06：6/6準備・審査完了。HD02 CONDITIONAL PASS。HD03監査Work報告：IR01/02 PASS、IR03/04 PASS DESIGN LEVEL、IR05 PASS LIMITATIONS RETAINED、IR06 ELIGIBLE WITH CONDITIONS。外側4/4、Manifest24/24、CRC両ZIP PASS、入力ZIP完全一致、A/B 2/2、C/D 2/2、MI/SC/AB 15/15、PF 12/12、必須本文補正0件。これらは独立監査報告値であり研究統括の全項目再審査ではない。
A（HP06）を基礎、B（HD01）を限定補完、C/Dを抜粋、Eを統合候補、Fを証拠Manifestとする。EはA/Bを置換せず一体適用する。DRAFTの歴史的記載は変更しない。native原本とのバイト同一性・独立転記照合はNOT ESTABLISHED。保存完全性は転記元の真正性や実環境の事実を証明しない。監査Work/workのGitHub直接照合未成立、遠隔確認は研究統括単独経路。
HD04判定：DR-F01〜03 DESIGN CLOSED（設計限定、正式適用はDP06条件成立後）。DR-F04固定原本化要件充足、正式永続化・遠隔検証・後継記録受入・必要ACKを条件に全体Close判定。実環境適格性はNOT ESTABLISHED。
方式A＋C（原本保持＋物理独立媒体複製）、S1＋S3（静穏状態＋前後識別値照合）を基本候補。S2 Snapshotは別途適格性審査・承認。MI01〜04、SC01〜05、AB01〜06、PF01〜12を固定原本どおり適用。技術的権限分離、排他的生成、上書き拒否、リンク追跡禁止、異常時停止・部分成果保持、安全性低下fallback禁止。EG-F01を理由に技術的開始条件を省略しない。

## 3. 残存留保
P1〜P4暫定分類全保持、N01〜06の工程区分維持。6経路直下1305ファイル、272ディレクトリ、106245982 BytesはH03報告値であり総容量ではない。下位未集計、総容量・必要保存容量未確定。
PD-F01 総数容量未確定、02 独立媒体未確認、03 実環境変動対策未確認、04 実効権限分離未成立、05 主体・ツール未確定、06 特殊ファイル未確認、07 隔離復元領域未確定、08 PARTIAL、09 6経路外OPEN、10 科学的接続OPEN。全10件維持。
PD-F08はACL・属性・更新時刻・代替データストリーム等の存在、必要性、保存先対応、複製・復元照合、非対応項目と受入影響をPreflightで確定。必要要件未確定なら候補B開始不可。
EG-F01 UNVERIFIED — RETAINED。HR01〜10、R-F01〜06、F08〜16、IR-F04、H03-06-F01〜10、U01〜12、M01〜08関連および全既存留保維持。正式定義全件再取得・再審査なし。復元可能性・科学的妥当性未検証。

## 4. 後続工程と権限
候補A SET-GP-HOME-H04-PREFLIGHT-01：H04-01〜03（環境・権限・変動要因・ツール、6経路内対象境界・下位資産・容量・特殊ファイル・メタデータ、媒体・保存先・復元領域）。初回候補は読取り・列挙・必要属性確認のみ。経路外自動拡張、隔離試験、保存領域生成、Snapshot生成、サービス停止は含めない。必要なら具体化し別途承認。PF01〜12を横断適用し未成立条件を明示する。技術的権限分離未確認なら保全開始拒否。
候補B SET-GP-HOME-H04-PRESERVATION-01：H04-04〜07（原本Manifest・複製・完全性検証・隔離復元）、A受入後の確定範囲のみ。候補C SET-GP-HOME-H04-ACCEPTANCE-01：H04-08（独立審査・永続化・統合受入）。いずれも未承認。H05はH04正式受入・復元検証・残存リスク・環境条件確定・研究統括判定・Human承認を要求。自動移行禁止。
H04/H05 HOLD、AC10後続実行権限なし。PC/Codex/研究実行・研究資産変更削除・AI GitHub書込み禁止。Human Authority Boundaryおよび既存STOP/HOLD維持。

## 5. 正式適用・TWL
本記録の保存・遠隔検証・研究統括明示受入・必要担当ACKは後続DP05/06で証拠化する。本記録自身の識別値は外部報告とし自己参照しない。正式適用時刻は未成立。両共有ZIPは有効READYまで保持。入力ZIPは固定ZIP内に完全保全済みだが、登録解除後の再取得実証は未成立。既存H03成果は再利用、旧24文書再調査なし。TWL整理は正式受入・必要ACK後に研究統括が判定する。
