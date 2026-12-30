```text
GP-HOME-H04-OI-R01-SB06-RESULT

Date：2026-12-30 JST
Origin：監査Work 独立審査 01
Recipient：STANDBY 研究復帰判定02

Human Approval：RECEIVED
SET-GP-HOME-H04-OI-R01-PRESTART-SAFETY-DESIGN-01

Mode：READ ONLY / LIMITED REVIEW

【固定原本取得】

GP_HOME_H04_OI_R01_PRESTART_SAFETY_DESIGN_REVIEW_DRAFT_V1.zip

添付原本をPythonで直接読み取った。

実測Bytes：182677
実測Files：9

実測SHA-256：
89970527a8931fc19e27dc517631ec747bff26f5c879a0e3b07625bd53f94cc0

実測Git Blob：
05202264fe29ffea880bbb6b628c5d62c7ee16ff

指定値：4/4 MATCH

外側CRC：PASS
内包SM搬送ZIP CRC：PASS
内包SA搬送ZIP CRC：PASS

CRC：3/3 PASS

新規設計文書6件の全文取得成立。

SB01〜05の整理文書であり、
逐語原本ではない旨を確認。

既存NC・SM・SAの全面再審査は
今回の対象外とする。

【SB06-01：固定原本・Manifest検証】

判定：PASS — LOCAL PACKAGE IDENTITY

外側Manifest：
対象8原本、24/24 MATCH

内包SM永続化Manifest：
対象4原本、12/12 MATCH

内包SA永続化Manifest：
対象3原本、9/9 MATCH

合計：45/45 MATCH

Bytes：15/15 MATCH
SHA-256：15/15 MATCH
Git Blob：15/15 MATCH

研究統括実測値との一致成立。

■ 内包原本

SM永続化準備ZIP：168205 Bytes
SA永続化準備ZIP：9259 Bytes

双方の識別値は外側Manifestと一致。

内包SM設計ZIPについても、
既存指定識別値との一致を確認。

SM07受入記録：
ACCEPTED — CONDITIONAL
INVESTIGATION DESIGN ONLY

SA06受入記録：
ACCEPTED — CONDITIONAL
AUTHORITY COORDINATION ONLY

双方の受入記録および
SA残存条件記録を直接読取り確認。

ただし外部保管原本との
完全バイト比較は今回未実施。

SM/SA遠隔原本との独立比較、
送信元raw真正性の認定は行わない。

■ 基準HEAD

PI：
9c32686bd7e21d8daa6faef78d98198d4b41bf1d

GP：
cd974417e1499974a9c51037f51a9874d31eb98f

FX：
a75ec3c0ed1806be3c443d8393dd9c925386e882

収録SB01取得報告の記載値。
今回の独立遠隔取得値ではない。

【SB06-02：公式仕様・技術的根拠】

判定：CONDITIONAL PASS

収録03_SOURCE_REFERENCES.mdの
Microsoft Learn参照候補9件について、
今回独立した直接取得を試行した。

関連本文取得：7/9
取得不能：2/9

■ MS01：ZwQueryVolumeInformationFile

取得：SUCCESS
関連仕様：MATCH

既存SM06で取得不能とされた
参照先の本文を今回取得できた。

公式仕様上、照会対象は
既に取得されたファイル等の
ハンドルに関連するボリューム。

ハンドル取得元として
ZwCreateFile／ZwOpenFileが示される。

したがって照会API単体の限定性と、
ハンドル取得までの経路の安全性は
別々に評価する必要がある。

直接デバイスを開いたハンドルには
情報クラスの制約も存在する。

ユーザーモードとカーネルモードの
呼出条件も区別する必要がある。

TB02の安全性未成立判定は妥当。


■ MS02：File System Filter Drivers

取得：FAILED

指定参照URLから本文取得不能。

当該資料固有の仕様照合：
UNVERIFIED

URLの不存在・廃止は断定しない。


■ MS03：I/O Requests Generated
by the Minifilter Driver

取得：SUCCESS
関連仕様：MATCH

Microsoft公式本文は、
ミニフィルタードライバーが
現在または別のボリュームに対して
追加I/O要求を生成できることを示す。

SB-F01の技術的根拠：

SUPPORTED BY OFFICIAL DOCUMENTATION

対象ボリュームを限定した
呼出元APIだけでは、
内部処理を含む全経路の
非到達性を保証できない。

ただし実際の対象PCにおいて
別ボリュームへのI/Oが発生する
ことを確認したものではない。

可能性と実際の発生を区別する。


■ MS04：Dynamic-link Library Search Order

取得：SUCCESS
関連仕様：MATCH

最初のDLLを完全パスで指定しても、
依存DLLがモジュール名に基づいて
探索される場合がある。

探索経路はアプリケーション種別、
OS、ロード条件、環境等に依存する。

SB-F02の技術的根拠：

SUPPORTED BY OFFICIAL DOCUMENTATION

固定パス指定のみを根拠とする
起動前安全性認定は不十分。

ただし全DLL探索方式について
隔離不能と証明したものではない。


■ MS05：IRP-based Buffered I/O

取得：FAILED

指定参照URLから本文取得不能。

当該資料固有の仕様照合：
UNVERIFIED

I/Oバッファ処理区分を根拠とする
全経路安全性認定は行わない。


■ MS06：CreateProcessW

取得：SUCCESS
関連仕様：MATCH

プロセス生成時の実行主体、
環境、作業ディレクトリ、
ハンドル継承条件を確認。

プロセス生成成功と
初期化完了も区別される。

呼出元の制限状態のみから
子プロセスの全経路安全性を
推定することはできない。


■ MS07：Restricted Tokens

取得：SUCCESS
関連仕様：MATCH

制限トークンは、
セキュリティ保護対象へのアクセスや
特権操作を制限する機構。

カーネル内部処理、
別主体のサービス処理、
全ドライバーI/Oまでを
物理的に隔離する保証ではない。

TS05のPARTIAL判定は妥当。


■ MS08：CreateRestrictedToken

取得：SUCCESS
関連仕様：MATCH

SID・特権・アクセス制限の
具体的な仕様を確認。

制限内容は設定条件に依存する。

制限トークンを使用したという
事実だけでは十分ではない。

既存ハンドル、継承、
実効権限、他主体への処理移行を
含む具体的評価が必要。


■ MS09：IOCTL_VOLUME_GET_VOLUME_DISK_EXTENTS

取得：SUCCESS
関連仕様：MATCH

指定ボリュームと物理ディスク上の
配置との対応を取得する機能を確認。

ただし当該機能だけでは、
媒体の永続的同一性、
仮想化階層を含む実体識別、
ハンドル取得時の安全性は
確定しない。

TS02の機能存在確認と
実機identity未成立の区別は妥当。


■ 公式仕様限定照合総括

取得成功：7/9
関連仕様整合：7/7
取得不能：2/9

SB-F01：技術的根拠確認成立。
SB-F02：技術的根拠確認成立。

今回の取得URLは収録候補URLと対応。

SB03歴史的取得URLとの
完全同一性は未確認。

公式原文固定保存：未実施。

SM-R03について、
仕様取得留保の部分縮小は可能。

ただし公式仕様の固定、
具体的方式への適用可能性、
実環境の保証は未成立。

SM-R03：OPEN — RETAINED


【SB06-03：TB01〜04・TS01〜10】

判定：PASS — TECHNICAL ASSESSMENT ONLY

■ TB01〜04

TB01：START DENIED

対象ボリュームAPIの機能は存在。
全経路非到達性は未証明。

TB02：START DENIED

ハンドル限定照会機能は存在。
ハンドル取得・内部処理を含む
安全性は未証明。

TB03：START DENIED

管理機構の内部照会範囲、
サービス通信等は未確定。

TB04：NOT AUTHORIZED

物理隔離は予備候補。
媒体構成変更、復旧条件、
FX非干渉性等の成立証拠なし。

SM-Aは正式所管・証拠提供経路。
観測技術そのものではない。

4/4の現行判定を支持する。


■ TS01〜10

TS01：PARTIAL
起動・依存探索の評価不足。

TS02：FUNCTION AVAILABLE
実機媒体同一性は未成立。

TS03：NOT ESTABLISHED
全経路非到達性は未証明。

TS04：PARTIAL
リンク・内部照会の評価不足。

TS05：PARTIAL
実効権限・制限機構の評価不足。

TS06：UNVERIFIED
暗黙書込みの不存在未確認。

TS07：UNVERIFIED
サービス通信・他主体処理未確認。

TS08：NOT ESTABLISHED
FX非干渉性未成立。

TS09：UNVERIFIED
終了時処理・残留状態未確認。

TS10：PARTIAL
公式仕様の保証範囲限定。

10/10の現行分類は妥当。

今回の公式仕様取得による
技術的根拠補完は認めるが、
TS各項目の実機資格への格上げなし。


■ 技術評価上の重要な区別

安全性未証明：

NOT ESTABLISHED

全方式の実現不能：

NOT PROVEN

今回の技術調査は、
既存候補を開始拒否とする
合理的根拠を支持する。

将来的な安全方式の存在可能性を
否定するものではない。

具体的安全観測方式：
NOT ESTABLISHED

SM-R02：OPEN


【SB06-04：既存条件との限定整合】

判定：CONDITIONAL PASS

04_GATE_MAPPING.mdと
内包SM07・SA06受入記録、
SA残存条件記録を比較した。

■ HPF05/06

HPF05：
全経路安全性に関する要求。

HPF06：
操作固有STOP整合に関する要求。

双方：NOT ESTABLISHED

個別正式原文は未取得。

今回の対応は収録記録に基づく
限定的な管理上の対応確認であり、
正式条文の独立解釈ではない。


■ N1〜5

N1：NOT ESTABLISHED
FX所管の調整部分のみ成立。

N2：NOT ESTABLISHED
起動前安全性未成立。

N3：NOT AUTHORIZED
個別観測承認なし。

N4：NOT ESTABLISHED
現在固定証拠未取得。

N5：NOT ESTABLISHED
適用性・両統括評価未成立。

事後証拠による
起動前安全性の代替禁止。


■ FE01〜08

SA06収録の管理対応表を確認。

FE01：物理媒体・ボリューム識別。
FE02：現在容量。
FE03：割当単位・丸め。
FE04：FX予約容量。
FE05：主体・方法・範囲等。
FE06：起動前安全性・STOP整合。
FE07：固定証拠・独立検証。
FE08：再評価・失効・FX優先。

FE05/06とTS01〜10の関連付けは
技術調査上妥当。

FE01〜04/07/08は既存要求維持。

FE条件を新規正式Gateとして
採用する記述なし。


■ O/ST/OE/G2-P

既存全条件の参照継続を確認。

条件省略・代替・権限拡張なし。

ただし個別条文との完全対応は
今回確認していない。

SM-R04：OPEN — RETAINED

既存条件を変更しない
限定技術調査として適格。


【SB06-05：全留保・保護状態】

判定：PASS — RECORDED CONDITIONS

05_RESIDUALS.mdと
内包SM/SA受入・留保記録を確認。

■ 設計・研究状態

NR-F01〜04：DESIGN CLOSED
SM-R01：OPEN — PARTIALLY SATISFIED
SM-R02〜05：OPEN

OI-R01：OPEN
O5：NOT ESTABLISHED
HPF05/06：NOT ESTABLISHED
N1〜5：NOT ESTABLISHED
N3：NOT AUTHORIZED

G2-P01〜05：NOT ESTABLISHED

GO01〜03：PARTIAL
GO04/05：DESIGN REUSE ONLY

既存A〜E：START DENIED
既存F：DESIGN EVIDENCE ONLY

方式C：NOT ESTABLISHED
Candidate B：NOT READY
候補C/AC-B〜E：未承認


■ 容量制約

F-V：第一設計候補。
8 GiB：暫定。
L_GP：10,000,000,000 Bytes。

ホスト通常枠：8.9e9 Bytes
ホスト余裕枠：1.1e9 Bytes
内部通常枠：7.5e9 Bytes
内部余裕枠：0.5e9 Bytes

既存3制約維持。

U_GP+A_GP<=L_GP

F_I>=R_FX_LIMITED+A_GP

F_I>=R_FX_LIMITED+(L_GP-U_GP)

未知値ゼロ扱い禁止。
二重加算禁止。
余裕枠の通常転用禁止。
隔離／本番同時存在禁止。

91.48 GiB：歴史値。
4 KiB：仮定値。

FX予約容量：未検証。

現在容量・割当単位・
予約容量成立の認定なし。


■ 復旧条件

RV-A：必須。
RV-B/C：別承認。
IMG-PRE/POST/CURRENT：区別。

既存NC/SM/SAの復旧条件を
継続適用する記述を確認。

復旧資格の新規成立なし。


■ 権限境界

D：承認済み限定経路のみ。
I：GP直接アクセス禁止。
その他媒体：アクセス禁止。

FX所管・T17技術判断、
別個Human承認を維持。

GP代理実行・迂回禁止。
FX Q01〜15／DP03維持。


■ 証拠留保

EE06/07全文未取得。
NR逐語原本未取得。
HPF05/06個別原文未取得。
FX関連原本不足。
T17移管独立認証未成立。
送信元raw真正性未成立。
OP個別条文完全照合未成立。
RD01維持。
歴史的時刻不足維持。
公式原文固定未成立。

SM15/15・SA12/12について、
既存遠隔対ローカル留保維持。

今回のローカルManifest照合は
過去の遠隔検証を再認証しない。

全既存留保の維持記述を確認。

ただし過去の全個別留保原文を
独立再照合したものではない。


【SB06-06：技術調査設計受入適格性】

判定：CONDITIONAL PASS

今回のSB成果は、
起動前安全性に関する技術調査と
既存拒否判定の根拠補完として
受入可能。

具体的安全観測方式の認定、
SM-R02 Close、OI-R01 Closeには
不十分である。


■ 新規必須設計補正

0件。

調査設計限定の受入を妨げる
重大な技術的不整合は
今回確認範囲では認めない。


■ 残存条件の具体化

以下は既存SM-R02〜05の
後続必要条件を整理したものであり、
新規正式Gateではない。

SB-R01：起動・依存経路

具体的観測方式について、
起動主体、依存DLL、環境、
作業ディレクトリ、継承状態、
終了処理の到達範囲を確定する。

対応：TS01/09/10


SB-R02：ハンドル・内部I/O経路

対象解決、ハンドル取得、
リンク・再解析点、フィルター、
ドライバー、サービスを含む
全経路の非到達性を証明する。

対応：TS02/03/04/07/08


SB-R03：実効権限・副作用

制限トークンの具体的適用範囲、
他主体による処理、
暗黙書込み、残留状態について
安全性成立基準を満たす。

対応：TS05/06/07/09


SB-R04：公式仕様・適用可能性

今回取得不能2資料の扱いを整理。

必要な仕様原文の固定、
OS版・具体的方式への適用条件、
保証範囲を確定する。

対応：SM-R03


SB-R05：既存権限・資格条件

HPF05/06、O/ST/OE個別原文、
FE要求、現在証拠、
失効条件、両統括評価を確認する。

対応：SM-R01/04/05


全5件：OPEN

SB-R01〜05は監査Workによる
残存条件整理番号。

既存指摘の追加Close、
新規正式規則の採用、
実機試験要求の承認ではない。

未承認実機試験を先行させず、
安全性を確立できない場合は
START DENIEDを維持する。


━━━━━━━━━━━━━━━━━━━━
総合独立審査判定
━━━━━━━━━━━━━━━━━━━━

SB06-01：PASS
SB06-02：CONDITIONAL PASS
SB06-03：PASS
SB06-04：CONDITIONAL PASS
SB06-05：PASS
SB06-06：CONDITIONAL PASS

PASS：3件
CONDITIONAL PASS：3件
FAIL：0件

総合判定：

CONDITIONAL PASS
— PRESTART SAFETY INVESTIGATION ONLY

新規必須設計補正：0件。
残存条件整理：5件。

SB-F01/02：
公式仕様による技術的根拠確認成立。

具体的安全観測方式：
NOT ESTABLISHED

SM-R02：OPEN — RETAINED
OI-R01：OPEN — RETAINED

OBSERVATION START DENIED


【SB07研究統括受入推奨】

ACCEPTED — CONDITIONAL
PRESTART SAFETY INVESTIGATION ONLY

受入対象：

・SB-F01/02の技術的根拠。
・TB01〜04の限定技術評価。
・TS01〜10の残存状態。
・既存条件との限定整合。
・今回の公式仕様7件の取得結果。
・残存条件整理。

受入対象外：

・具体的安全観測方式の確定。
・SM-R02 Close。
・OI-R01 Close。
・HPF05/06成立。
・観測開始資格。
・G2開始資格。
・研究実行資格。

固定原本は変更せず、
今回の独立取得結果を
追加審査証拠として管理する。

正式永続化は別承認。
後続工程自動開始なし。


【今回の実処理・審査限界】

実際に実施した処理：

・Pythonによる添付ZIP直接読取り。
・外側識別値4/4照合。
・新規設計文書6件全文確認。
・外側Manifest24/24照合。
・内包SM Manifest12/12照合。
・内包SA Manifest9/9照合。
・CRC検査3/3 PASS。
・SM07/SA06受入記録確認。
・SA残存条件記録確認。
・Microsoft公式候補URL9件取得試行。
・取得成功7件の関連仕様照合。

今回未実施・未成立：

・Personal Index現行README直接取得。
・GP/FX現行GitHub直接取得。
・最新Git履歴独立照合。
・外部保管SM/SA原本とのバイト比較。
・NC/SM/SA全面再審査。
・HPF05/06個別正式原文照合。
・O/ST/OE全個別条文照合。
・公式仕様2件の本文取得。
・公式原文固定保存。
・実機観測・技術的安全性実証。

公式仕様の取得結果は
今回の独立取得証拠。

過去の未裏付け実測主張を
今回の処理によって
遡及的に再認証しない。


【公式仕様参照証拠】

MS01：取得成功
https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-zwqueryvolumeinformationfile

MS02：取得不能
https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/file-system-filter-drivers

MS03：取得成功
https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/i-o-requests-generated-by-the-minifilter-driver

MS04：取得成功
https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order

MS05：取得不能
https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/irp-based-buffered-i-o

MS06：取得成功
https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw

MS07：取得成功
https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens

MS08：取得成功
https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-createrestrictedtoken

MS09：取得成功
https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_volume_get_volume_disk_extents


【保護状態】

NR-F01〜04：DESIGN CLOSED
SM-R01：OPEN — PARTIALLY SATISFIED
SM-R02〜05：OPEN
OI-R01：OPEN

HPF05/06：NOT ESTABLISHED
O5：NOT ESTABLISHED
N1〜5：NOT ESTABLISHED
N3：NOT AUTHORIZED
G2-P01〜05：NOT ESTABLISHED

OBSERVATION START DENIED

H04-04〜08：HOLD
H05：HOLD
TWL：HOLD

実機操作：なし。
PC操作・Codex：なし。
研究実行：なし。
VHDX生成・接続：なし。
GitHub書込み：なし。
境界改訂：なし。
資産変更・削除：なし。
Project登録解除：なし。
保護解除：なし。

全既存証拠留保維持。
全STOP/HOLD/FROZEN維持。
Human Authority Boundary維持。


監査Work 独立審査 01：

SB06 LIMITED REVIEW COMPLETE

CONDITIONAL PASS
— PRESTART SAFETY INVESTIGATION ONLY

SM-R02 OPEN — RETAINED

OI-R01 OPEN — RETAINED

OBSERVATION START DENIED

SB07：COORDINATOR ACCEPTANCE PENDING

RETURN READY

返却先：
STANDBY 研究復帰判定02

END OF RESULT
```