# GP HOME H04 Preflight 永続化受入記録 V1

Date: 2026-12-27 JST / Origin: STANDBY 研究復帰判定（研究統括）
状態：RP04 保存候補。RP05 Human保存・遠隔検証、RP06明示受入・必要ACKまで正式受入未成立。
承認：SET-GP-HOME-H04-PREFLIGHT-RESIDUAL-01。初回施工承認 SET-GP-HOME-H04-PREFLIGHT-01 と区別する。追加施工・保全実行承認を含まない。

## 1. 固定証拠・永続化
基準HEAD：58065595341eb18dd5c0776a20bf2a3d1de01a78
固定ZIP保存commit：6d85d5f4ce702b1bc97b03c7cc26fcc5ce85e0a2
保存先：docs/active/GP_HOME_H04_PREFLIGHT_FIXED_EVIDENCE_V1.zip
Bytes：39529 / Files：7
SHA-256：b7d4ede539c8bce45b95c77e64bcbf30e22fd234cf0770ce249084eaaeac961d
Git Blob：608df7ffca988692120f77c00c36d70c9c8bbd8b
RP01：2026-12-27 22:24:53.669 JST、基準HEAD一致、ZIP保存先衝突なし。RP02 Human保存報告後、RP03研究統括がGitHub直接取得。ahead 1 / behind 0、予定ZIPのみadded、既存変更・削除なし。保存成立観測22:28:24.362 JST、遠隔読戻し観測22:28:26.810 JST（同日）。遠隔base64長さ換算BytesとGit Blobメタデータ一致。遠隔SHA-256独立再計算未実施。時計は実行環境時計、表示精度ms、正確性未認証。実commit時刻と区別する。
RP04：作業環境の固定ZIP直接再読取りで外側識別値4/4一致、CRC PASS。遠隔確認とは区別する。
入力ZIP：GP_HOME_H04_PREFLIGHT_PR00_SOURCE_TRANSFER_V1.zip / 16626 Bytes / 3 files / SHA-256：34e5caa76e740265397c39cf09141dfd0279203ad0b3f5b40c3be267abc75240 / Git Blob：e3f5bb8f843280346f41e77b26422e1534cd82b7。固定ZIP内source/に完全バイト保全（work・監査報告）。別個のGitHub保存不要とする。

## 2. 受入範囲と証拠品質
PR00 COMPLETE — FIXED EVIDENCE。work CONDITIONAL PASS。監査Work GP-HOME-H04-PREFLIGHT-RESIDUAL-IR-01-RETURN：IR01 PASS、IR02 PASS LIMITATIONS RETAINED、IR03 PASS REPORTED DATA BASIS、IR04 PASS CONDITIONAL STATUS RETAINED、IR05 PASS SAFE STOP EVIDENCE、IR06 ELIGIBLE WITH CONDITIONS。外側4/4、Manifest24/24、入力ZIP完全一致、A/B 2/2、集計全項目一致、PF12/12、PD-F10/10、必須本文補正0件（独立監査報告値）。監査Work/workのGitHub直接照合未成立。研究統括単独遠隔経路。今回Master Index全体の再取得は行っていない。
AはHuman提供Markdown、元TXTとの同一性未成立。BはAI転記、独立転記照合未成立。C/D/Eは派生、FはManifest。native実行ログ・PC直接測定原本未取得。受領バイト保全は真正性・実環境独立実証を意味しない。固定原本の歴史的記載は変更しない。
初回Preflight：PARTIAL ACCEPTED — SAFE STOP VALIDATED（報告証拠限定）。H04-01 PARTIAL、H04-02 MEASURED DISCREPANCY、H04-03 BLOCKED ACCESS DENIED。H03直下1305/272/106245982、H04直下1309/273/106601229（Files/Dirs/Bytes）、差分+4/+1/+355247。差異3経路：world_politics +1 file/+48037 bytes、prediction/history +1 dir、analysis/fx +3 files/+307210 bytes。H04全階層5146/279/453603369、下位3837/6/347002140。原因・個別対象・時刻未確認、正式基準値未確定。直下差異なしは内容不変の証明ではない。
PF01/02/12 PASS（観測・Preflight限定）、PF03/11 CONDITIONAL、PF04〜10 UNVERIFIED。PD-F01/05/06 PARTIAL、02/03/04/07 UNVERIFIED、08 PARTIAL RETAINED、09/10 OPEN UNCHANGED。正式Close 0件。EG-F01 UNVERIFIED RETAINED。EX01 WindowsIdentity拒否、EX02 ScheduledTask拒否、EX03 差異停止、EX04 Get-Volume拒否。安全停止は報告証拠限定。原本静穏性、技術的権限分離、ツール安全機能、必要メタデータ、隔離復元・容量未確定。

## 3. PF-IR-F01：後続アクセス境界
GP-HOME-STORAGE-ACCESS-BOUNDARY-01 を優先適用。Human指定：D・I以外アクセス禁止。DはGenesisPredictionの個別承認済み限定経路のみ。IはGenesisFX VMware専用でGenesisPredictionアクセス・転用禁止。C/E/F/G/Hおよびその他ドライブへのアクセス・追加管理情報調査禁止。D全域の包括承認なし。全5担当ACK成立との研究統括受領記録（個別ACK原本・画面原本は本記録に内包しない）。
PR02後続Human提示Windowsディスク管理画面の報告証拠：C・Dは同一物理ディスク（Disk 4）、Iは別Disk 3。媒体固有識別・接続・空き容量未確認。監査Work独立実測ではない。MI01 PARTIAL、MI02 NOT ESTABLISHED、MI03 同一媒体リスク確認（C/D）、MI04 UNDETERMINED。4KiB仮定の複製・復元合計931569664 Bytesは参考値、必要容量確定ではない。方式C NOT ESTABLISHED。同一媒体への無承認fallback禁止。E内PR02提案は現行境界で限定され、追加媒体調査は行わない。固定ZIPの歴史的MI判定を上書きしない。
PF-IR-F01は本記録で対応候補とし、RP05/06成立まで正式Closeしない。

## 4. PF-IR-F02：正式受入条件
RP01〜03成立、RP04記録準備。RP05で本記録の保存前HEAD・衝突確認、Human保存、遠隔読戻し・差分・識別値・観測記録を実施。RP06で研究統括明示受入と全5担当ACKを確認し、TWL READY適格性を判定する。現時点TWL HOLD — ACCEPTANCE PENDING。Project解除後再取得は未実証。固定ZIPおよび入力ZIPは有効READYまで保持。PF-IR-F02正式CloseはRP05/06成立条件付き。後続記録の保存観測は次の適用記録に記載し、架空時刻を補わない。

## 5. 残存工程・権限
PR01〜05の限定補完設計成果を再利用するが、残存条件解消・実環境資格は未成立。PR01差異原因、PR03静穏性、PR04技術分離・隔離安全試験、PR05メタデータ要件は別途必要な限定承認と証拠を要求する。PR02追加媒体調査停止。既存PD-F01〜10、EG-F01、HR01〜10、R-F01〜06、F08〜16、IR-F04、H03-06-F01〜10、U01〜12、M01〜08および全既存留保維持。正式定義全件再審査なし。
候補B NOT READY、候補C未承認、方式C NOT ESTABLISHED、H04-04〜08 HOLD、H05 HOLD。科学的妥当性・復元可能性未成立。追加PCアクセス、Codex実行、隔離書込み試験、設定変更、複製、サービス停止、Snapshot、研究資産変更・削除、AI GitHub書込み、Project解除禁止。Human Authority Boundary維持。Space/Library整理は別後続課題であり削除承認なし。
