# GenesisPrediction UI Work Rules

この文書は GenesisPrediction UI 作業の運用ルールを定義する。

目的

- UI破壊事故の防止
- レイアウト崩れの防止
- AIと人間の役割分離
- UIテーマ方式の維持



Activation gate: this complete-file candidate grants no authority. It becomes effective only after separate Human approval of the exact package, authorized persistence, remote readback, and explicit adoption record. Until then the previous binding rules and all STOP/HOLD remain in force. Affected roles must verify the adopted version and acknowledge before new affected work.

---

# 基本原則

GenesisPrediction UI は

Theme System

で構築されている。

UIは以下の3層構造で管理する。

Theme Layer  
Layout Layer  
Page Layer


```

app/static/app.css
app/static/common/layout.js
app/static/*.html

```

役割

Theme  
UIデザイン全体

Layout  
header / nav / footer

Page  
各ページの内容のみ


---

# UI編集ルール

## 1  
人間によるHTML直接編集は禁止

理由

- コピー事故
- CSS崩壊
- navズレ
- UI統一破壊

UI変更は **AIが完全ファイル生成**する。


---

## 2  
差分編集は禁止

必ず

完全ファイル

で更新する。

理由

- HTMLは差分ミスが発生しやすい
- indentation崩れ
- style破壊
- script破壊


---

## 3  
CSSはテーマのみ変更可能

変更可能ファイル

```

app/static/app.css

```

禁止

```

styleタグでのCSS追加
HTML個別CSS
ページ単位CSS

```

理由

UIはテーマ方式で統一する。


---

## 4  
Header / Nav / Footer は layout.js が生成する

```

app/static/common/layout.js

```

HTML側で

header
nav
footer

を個別に書いてはいけない。


---

## 5  
UIはテーマ方式で管理する

UI変更は必ず

```

app.css

```

から行う。


---

# レイアウト統一原則

全ページ共通

```

Home
Overlay
Sentiment
Digest
Prediction
Prediction History

```

レイアウト構造

```

Header
Hero
Panel
Grid
Footer

```

すべてのページで同一構造を維持する。


---

# ページHTMLの責務

HTMLは

**contentのみを書く**

例

```

hero
content
panel
list
timeline

```

レイアウトは

theme / layout

が管理する。


---

# UIトラブル時

優先確認

1  
app.css

2  
layout.js

3  
ページHTML


ページHTMLから疑うのは最後。


---

# AI作業ルール

## 完全ファイル保証ルール（UI特化）

UI生成時は以下を必ず守る

- 既存HTMLの行数より減少する生成は禁止
- HTMLの一部省略は禁止
- セクション欠落は禁止（header / hero / panel / script 等）
- placeholder化・簡略化は禁止

生成前ルール

- 対象原本を取得する。正式採用後は正式原本と実変更対象の同一性をAIが検証できる場合に限りHuman提供を省略できる。未確認なら停止する。
- 内容確認後に生成する

出力ルール

- 長文HTMLはダウンロード形式で提供する
- インライン出力での途中欠落を防ぐ

違反判定

以下はすべて生成失敗とみなす

- 行数が大幅に減少している
- セクションが消えている
- script / style が欠落している


UI修正時は必ず

```

完全ファイル

```

で出力する。


---

# このルールの目的

GenesisPrediction UI を

長期運用可能な構造

に保つため。


---

# 関連ドキュメント

```

docs/core/ui/ui_layout_standard.md
docs/core/ui/ui_design_system.md

```

## CSS分離ルール（HTML + CSS責務分離）

目的
UIの保守性・再利用性・可読性を向上させるため、
スタイル定義をHTMLから分離し、責務を明確にする。

原則

- 共通テーマは `app/static/app.css` に集約する
- ページ固有レイアウトは `app/static/<page>.css` に分離する
- HTMLは構造・DOM・JS読み込みのみを持つ
- HTML内 `<style>` の使用は禁止（例外なし）

新規実装ルール

- 新規ページは必ず `.html + .css` のペアで作成する
- ページ固有スタイルは必ず `<page>.css` に記述する

既存ページの扱い

- 既存ページは無理に一斉移行しない
- 大きく改修するタイミングで `.css` 分離を行う

禁止事項

- HTML内にスタイルを直書きすること
- UI側でレイアウト調整のための計算ロジックを書くこと

補足

UIは表示専用とする。
計算・判定・日付決定はすべて scripts / analysis 側で行う。

```


---

## i18n Cross-Page Enforcement

Prediction を基準実装とし、他ページへ以下ルールを適用する。

```text
UI は pickI18n / pickI18nList 経由のみ
*_i18n 優先
英語直読み禁止
ページ別翻訳ロジック禁止
```

---

## Digest Special Handling Rule

Digest Summary は自由文であるため、
UI 側で自然文翻訳を試みてはならない。

許可されるのは analysis 側で生成された以下のみ。

```text
summary_i18n
highlights_i18n
cards[].title_i18n
cards[].summary_i18n
cards[].source_i18n
cards[].label_i18n
cards[].category_i18n
```

必要に応じて Summary は analysis 側で圧縮構造化してよい。

---

## Rollout Order Rule

横展開順は以下とする。

```text
1. index.html
2. sentiment.html
3. overlay.html
4. digest.html（完了）
5. prediction_history.html
```

Prediction は基準実装のため原則触らない。

---

## Delivery Rule for Long Files

長文ファイルは必ずダウンロード形式で渡す。

```text
インライン完全ファイル禁止
途中欠落禁止
元ファイル未確認生成禁止
```

本ルールは md ファイル更新時にも適用する。

## Governance transition — conditional effective text

GOV-005採用後の原本取得方法案：AIが正式原本を直接取得し、実際の変更対象との同一性を検証できる場合、Humanによるファイル提供を必須としない。取得不能・同一性未確認の場合は停止し、必要な原本をHumanへ依頼する。完全ファイル納品と行数・欠落検証を維持し、検証用差分は部分パッチ納品ではない。採用前は既存規則を維持する。CSS等の技術規則は変更しない。


## Governance conflict resolution — conditional effective text

1. GOV-004: retain one turn/one task as default; only after formal adoption may explicit bounded set approval cover listed units, with stop on anomaly or scope change.
2. GOV-005: complete-file delivery remains mandatory; AI comparison diffs are audit evidence only, never replacement patches.
3. GOV-005: direct retrieval may replace Human file supply only after adoption and verified repository, commit, path, blob and actual target identity; otherwise stop affected work.
4. GOV-001/003/008: recovery is read-only diagnosis and preparation; OPS-010, OPS-014 and OPS-016 remain unchanged. OPS-014 vector self-healing is technically valid but does not itself authorize rebuild, deletion or mutation; stop the affected operation if applicable authority is absent. Pre-run commit requirement grants no commit or execution authority. No automatic restoration or restart.
5. GOV-002/003: common rules require explicit adoption of identified version and scope in Decision Log; amendments require separate approval, persistence verification and adoption. Existing restrictions prevail.
6. GOV-007/008: each role records actual receipt, role, approval ID, source version and residual restrictions. Preparation is not dispatch, receipt, independent review or acceptance.

Activation gate: this complete-file candidate grants no authority. It becomes effective only after separate Human approval of the exact package, authorized persistence, remote readback, and explicit adoption record. Until then the previous binding rules and all STOP/HOLD remain in force. Affected roles must verify the adopted version and acknowledge before new affected work.
