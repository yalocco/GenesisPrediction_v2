GP-HOME-H04-OI-R01-SM06-RESULT

Date：2026-12-30 JST
Origin：監査Work 独立審査 01
Recipient：STANDBY 研究復帰判定02

Human Approval：RECEIVED
SET-GP-HOME-H04-OI-R01-SAFE-METHOD-DESIGN-01

Mode：READ ONLY / LIMITED REVIEW

【SM06-01：固定原本・識別値検証】

判定：PASS — LOCAL PACKAGE IDENTITY

対象：
GP_HOME_H04_OI_R01_SAFE_METHOD_DESIGN_REVIEW_DRAFT_V1.zip

今回、実際にPythonを使用して
添付ZIPの直接バイト読取り、
識別値計算、CRC検査を実施した。

実測Bytes：159505
実測Files：7

実測SHA-256：
a547fab928bb2fd9ef70fa81e60fd8a74c38cc681416b71eeefe6eac2961acd6

実測Git Blob：
4dadac0ae4890c1b5d845ad3baec3f7513736c5c

指定値：4/4 MATCH
CRC：PASS

収録7件のバイト取得成立。
新規設計文書5件および
Manifest全文取得成立。

Manifest記載値と独立計算値：

Bytes：6/6 MATCH
SHA-256：6/6 MATCH
Git Blob：6/6 MATCH

合計：18/18 MATCH

Manifest自身を除く
全収録原本が照合対象。

GP基準HEAD記載：
376bf3a9e30bbc117dfb7b152dd132d0b65e9f42

PI基準HEAD記載：
9c32686bd7e21d8daa6faef78d98198d4b41bf1d

上記HEADは収録文書の記載値。
現行GitHub独立取得値ではない。

■ 内包NC原本の独立確認

NC永続化準備ZIP：
154565 Bytes

SHA-256：
bff3394e832a35d807195df413bd6043d03d19c36587e5bfd89c8f4442f55365

Git Blob：
893a7c045c1d227fc50e5a0f8bf110b0680431e0

CRC：PASS

収録4件を取得。
永続化Manifest記載の3原本について
独立識別値照合：9/9 MATCH

さらに内包NC設計ZIPと、
前回NC05で添付されたNC設計ZIPを
直接完全バイト比較した。

結果：BYTE-IDENTICAL

Bytes：146103

SHA-256：
a3a261a97f47cb620144c121c9ce4439495c62037acd3f3468ee51cbeca29452

CRC：PASS

今回のManifest照合：27/27 MATCH
今回のCRC検査：3/3 PASS

NC設計原本の同一性確認成立。
既存NC成果の全面再審査なし。

NC06受入記録も全文取得。

NR-F01〜04 DESIGN CLOSEDは
研究統括による設計限定受入として
記録されていることを確認した。

【SM06-02：技術評価・公式仕様整合】

判定：CONDITIONAL PASS

対象：
02_TECHNICAL_EVALUATION.md

■ 公式資料の独立取得

収録されたMicrosoft Learnの
参照先6件に直接アクセスした。

本文取得成功：5/6
取得不能：1/6

取得できた5件について、
関連する技術仕様を限定照合した。

01：GetDiskFreeSpaceExW

MATCH

呼出主体の利用可能容量と
媒体全体の空き容量は区別される。
クォータによる差異があり得る。

シンボリックリンクの参照先が
照会対象となることも確認。

対象パス指定のみでは
非到達性を保証できない。

02：GetDiskFreeSpaceW

MATCH

クラスタ当たりセクタ数、
セクタ当たりバイト数を取得可能。

クォータの影響および
リンク参照先への到達も確認。

割当単位取得機能と
観測方式全体の安全性は別。

03：GetVolumeInformationW

MATCH

OSが割り当てるボリューム識別値と
製造元の物理媒体識別値は異なる。

ボリューム情報のみでは
物理媒体同一性は成立しない。

04：Symbolic Link Effects

MATCH

リンクの取扱いは
APIおよび指定条件によって異なる。

リンク・再解析点を含む
対象到達範囲の確認要求は妥当。

05：CreateFileW

MATCH

アクセス権要求、共有条件、
ハンドル取得条件を確認。

書込みアクセス要求がないことは、
共有状態への影響やその他の
副作用不存在を保証しない。

06：ZwQueryVolumeInformationFile

UNVERIFIED

公式参照先への直接アクセス失敗。
該当本文の独立照合未成立。

ハンドル取得過程を含む安全性は
未確認として維持する。

■ 技術評価結果

公式仕様限定照合：
5/5 MATCH

未照合：1件

取得済み仕様はAPIの機能・条件を
確認する証拠として利用可能。

ただしOS内部照会、
プロセス起動・終了、
ドライバ等を含む全経路の
非到達性保証にはならない。

公式原文の固定保存：
未実施。

公式仕様留保は部分的に縮小可能。
完全解消は不可。

具体的安全観測方式：
NOT ESTABLISHED


【SM06-03：SM-A＋SM-B優先候補】

判定：PASS — INVESTIGATION CANDIDATE ONLY

SM-A：
FX正式所管による証拠提供経路。

権限・所管の分離方式であり、
観測技術そのものではない。

SM-B：
対象限定OS照会の機能候補。

具体的な安全実装は未確立。
対象指定のみで安全成立としない。

SM-A＋SM-Bの組合せは、
所管分離と技術的安全性を
独立に要求する構造となっている。

条件付き第一調査候補として妥当。

ただしSM-Cとの技術的優越性や
実機実現可能性を確定した
ものではない。

SM-C：
物理隔離の予備調査候補。

媒体切断・移動・接続等による
状態変化と復旧条件への影響あり。
実施適格性未成立。

SM-D：
歴史的証拠の再利用限定。
現在容量資格への転用不可。

SM-A＋SM-B：
CONDITIONAL FIRST INVESTIGATION CANDIDATE

実行方式選定：
NOT ESTABLISHED


【SM06-04：N1〜5・既存条件整合】

判定：CONDITIONAL PASS

今回の03_CANDIDATE_AND_GATES.mdと
内包NCの04_GATE_MAPPING.md、
03_NRF_COMPLEMENT.mdを限定比較。

N1：NOT ESTABLISHED
正式所管・権限・承認範囲。

N2：NOT ESTABLISHED
起動前の全経路安全性。

N3：NOT AUTHORIZED
N1／2成立後の別個観測承認。

N4：NOT ESTABLISHED
固定証拠受入・現在有効性。

N5：NOT ESTABLISHED
適用性・両統括評価・独立審査。

既存NC設計との重大な矛盾なし。

N4／5による事後的安全認定禁止。
O1〜10、ST01〜12、OE01〜10、
G2-P01〜05の代替禁止を確認。

NC原本の再評価・失効条件、
異常時修復・緩和・代替・
再試行禁止も継続適用する。

ただしOP個別条文の
完全な対応照合は未成立。

既存条件を参照により維持する
設計として条件付き適格。

【SM06-05：全留保・保護状態維持】

判定：PASS — RECORDED CONDITIONS

04_RESIDUALS.mdおよび
内包NC留保台帳を確認。

NR-F01〜04：
DESIGN CLOSED

OI-R01：OPEN
O5：NOT ESTABLISHED
N1〜5：未成立
G2-P01〜05：NOT ESTABLISHED

GO01〜03：PARTIAL
GO04/05：DESIGN REUSE ONLY

既存A〜E：START DENIED
既存F：DESIGN EVIDENCE ONLY

■ 容量条件

91.48 GiB：歴史値。
4 KiB：仮定値。

F-V：第一設計候補。
8 GiB：暫定。
L_GP：10,000,000,000 Bytes。

ホスト通常枠：8.9e9 Bytes
ホスト余裕枠：1.1e9 Bytes
内部通常枠：7.5e9 Bytes
内部余裕枠：0.5e9 Bytes

既存3容量制約維持。
未知値ゼロ扱い禁止。
隔離／本番同時存在禁止。

FX必要予約容量：未検証。

■ 所管・復旧条件

D：承認済み限定経路のみ。
I：GP直接アクセス禁止。
その他媒体：アクセス禁止。

FX側正式所管・別承認維持。
HPF05/06成立要求維持。
GP代理・迂回禁止。

RV-A必須。
RV-B/C別承認。
既存NC復旧条件維持。

■ 証拠留保

EE06/07全文未取得。
NR逐語原本未取得。
FX側関連原本未取得。
OP個別条文完全照合未成立。
RD01維持。
歴史的時刻不足維持。

公式仕様についてのみ、
今回5件の限定照合が成立。

現行GitHub正式文書・Git履歴の
独立確認は未実施。

NC05返却記録はHuman転送原本。
送信元raw完全認証ではない。

過去の未裏付け実測主張を
今回の確認で遡及認証しない。

既存留保の無条件解除なし。
既存技術的指摘の追加Closeなし。


【SM06-06：設計受入適格性】

判定：CONDITIONAL PASS

SM-A＋SM-Bの条件付き優先は
調査方針として受入可能。

具体的安全観測方式としての
受入は不可。

■ 新規必須設計補正

0件。

今回確認した設計記述に、
調査候補としての受入を阻害する
重大不整合は認めない。

■ 後続必須成立条件

SM-R01：
FX側正式所管・HPF05/06・
別個Human承認の成立証拠。

SM-R02：
具体的観測方式の全経路に対する
起動前非到達性・副作用・
実効権限の技術証拠。

SM-R03：
公式仕様未照合部分の補完、
具体的方式に必要な仕様の固定、
実環境への適用可能性確認。

SM-R04：
既存O/ST/OE条件との
必要な個別条文対応確認。

SM-R05：
現在証拠の取得・受入・失効管理、
両統括による適用性・容量評価。

上記5件は今回の監査による
残存条件の整理番号である。

既存NC指摘の再OPENや
新規設計欠陥の認定ではない。

未成立条件を維持したままの
限定設計受入は可能。


━━━━━━━━━━━━━━━━━━━━
総合独立審査判定
━━━━━━━━━━━━━━━━━━━━

SM06-01：PASS
SM06-02：CONDITIONAL PASS
SM06-03：PASS
SM06-04：CONDITIONAL PASS
SM06-05：PASS
SM06-06：CONDITIONAL PASS

PASS：3件
CONDITIONAL PASS：3件
FAIL：0件

総合判定：

CONDITIONAL PASS
— SAFE METHOD INVESTIGATION DESIGN ONLY

新規必須設計補正：0件。
後続残存条件整理：5件。

SM-A＋SM-B：

CONDITIONAL FIRST INVESTIGATION CANDIDATE

具体的安全観測方式：

NOT ESTABLISHED

OI-R01 Close適格性：

NOT ESTABLISHED

OBSERVATION START DENIED


【SM07研究統括受入推奨】

ACCEPTED — CONDITIONAL
INVESTIGATION DESIGN ONLY

受入対象：

・SM-A＋SM-B条件付き優先方針。
・技術評価および仕様上の留保。
・N1〜5の既存条件維持。
・後続残存条件の整理。

受入対象外：

・具体的観測方式の確定。
・OI-R01 Close。
・実機非到達性認定。
・観測開始資格。
・G2開始資格。
・研究実行資格。

固定原本は変更せず、
今回の公式仕様限定照合結果を
SM06追加証拠として管理する。

正式永続化は別承認。
後続調査・観測の自動開始なし。


【今回の実処理・審査限界】

実際に実施：

・添付ZIP直接バイト読取り。
・外側識別値4/4照合。
・新規Manifest18/18照合。
・内包NC永続化Manifest9/9照合。
・CRC検査3/3 PASS。
・前回NC添付原本との
  完全バイト比較。
・新規設計文書5件全文確認。
・NC06受入記録確認。
・NC設計条件との限定比較。
・Microsoft公式参照先6件取得試行。
・取得成功5件の仕様限定照合。

未実施・未成立：

・GitHub直接取得・履歴照合。
・既存NC/EE/OR全面再審査。
・公式仕様1件の本文取得。
・公式仕様原文固定保存。
・OP個別条文完全照合。
・実機安全性実証。
・具体的実行方式の選定。

独立実測と既存報告値を区別する。


【保護状態】

NR-F01〜04：DESIGN CLOSED
OI-R01：OPEN
O5：NOT ESTABLISHED
N1〜5：未成立
G2-P01〜05：NOT ESTABLISHED

OBSERVATION START DENIED

H04-04〜08：HOLD
H05：HOLD
TWL：HOLD

方式C：NOT ESTABLISHED
Candidate B：NOT READY
候補C／AC-B〜E：未承認

実機操作：なし。
PC操作・Codex：なし。
研究実行：なし。
VHDX生成・接続：なし。
境界改訂：なし。
GitHub書込み：なし。
資産変更・削除：なし。
Project登録解除：なし。
保護解除：なし。

全STOP/HOLD/FROZEN維持。
Human Authority Boundary維持。


監査Work 独立審査 01：

SM06 LIMITED REVIEW COMPLETE

CONDITIONAL PASS
— INVESTIGATION DESIGN ONLY

OI-R01 OPEN — RETAINED

OBSERVATION START DENIED

SM07：COORDINATOR ACCEPTANCE PENDING

RETURN READY

返却先：
STANDBY 研究復帰判定02

END OF RESULT