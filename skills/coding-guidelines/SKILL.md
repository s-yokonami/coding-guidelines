---
name: coding-guidelines
description: Webサイト制作のコーディング規約。HTML・CSS（Sass）・Pug・JSを書く・直す・見直すときは、言語や大きさを問わず必ず使う。部品の作り方、余白と配置、崩れにくさ、レスポンシブ、状態と動き、色・文字などの値、文書の構造、画像とアイコンの出し方、フォームの決まりを、作業に合うファイルから読む。画像のファイル名と置き場所は image-naming スキル、コメントは code-comment-rules スキルに従う。
---

# コーディング規約

**書き始める前に、下の表で作業に当てはまるファイルをすべて読む。** この目次だけで書き始めない。1 つの作業で複数のファイルに当てはまるのが普通。迷ったら読む。

一般的なベストプラクティスは書いていない。ここにあるのは、既定の書き方と違うものと、外しやすいものだけ。

## どの作業でも守る前提

- 案件の Browserslist・lint（stylelint / prettier / markuplint）の設定と、既存のコードに合わせる
- CSS の機能は、Browserslist の対象すべてで動くときだけ使う。各ファイルに出てくる機能も同じ。動かないなら別の書き方にする
- mixin・関数・ヘルパー・ビルドの仕組み（`hover`、`media-breakpoint-*`、`px()` / `rem()`、`where`、`+Image` など）は、案件にあれば必ず使う。無ければ作らず、同じ考え方で書く
- lint の設定が無い案件では、社内の設定（[テンプレート](https://github.com/wan55-engineers/wan55-coding-guideline/tree/main/templates)）に合わせて書く。プロパティは recess-order の順、名前付きの色（`red`）と `#rrggbbaa` を使わない、`font-weight` は数値、`url()` は引用符を付ける。ベンダープレフィックスは手で書かない
- コメントは code-comment-rules スキルに従う
- 案件ごとに違うもの（Sass か素の CSS か、PC ファーストかモバイルファーストか、ファイルの分け方、リセット CSS、色の変数名、テンプレートエンジン）は決めない。既存のコードに合わせる

## 作業 → 読むファイル

| 作業 | 読むファイル |
|---|---|
| 部品（カード、ボタン、見出しなど）を作る・直す | [component-design.md](component-design.md)、[layout-spacing.md](layout-spacing.md)、[defensive-css.md](defensive-css.md)、[state-interaction.md](state-interaction.md) |
| ページ・セクションを組む | [markup-structure.md](markup-structure.md)、[layout-spacing.md](layout-spacing.md)、[defensive-css.md](defensive-css.md)、[responsive.md](responsive.md) |
| 余白・幅・配置、重ねる位置を決める | [layout-spacing.md](layout-spacing.md)、[defensive-css.md](defensive-css.md) |
| SP 対応・画面幅での切り替え | [responsive.md](responsive.md) |
| 開閉・ホバー・動き・JS を付ける | [state-interaction.md](state-interaction.md) |
| デザインの数値・色・文字を CSS に起こす | [design-tokens.md](design-tokens.md)、[responsive.md](responsive.md) |
| 画像・アイコンを置く・差し替える | [image-display.md](image-display.md)、[defensive-css.md](defensive-css.md)、image-naming スキル |
| フォームを作る | [markup-structure.md](markup-structure.md)、[state-interaction.md](state-interaction.md) |
| CMS で更新される箇所を作る・崩れを直す | [defensive-css.md](defensive-css.md) |
| 既存のコードを規約に合わせて見直す | すべて |

## 各ファイルの中身

| ファイル | 決めていること |
|---|---|
| [component-design.md](component-design.md) | class 名（FLOCSS + BEM）、種類違いの分け方、詳細度とネスト、`@layer`、Block の変数（`--_`）と上書き、Pug の mixin |
| [layout-spacing.md](layout-spacing.md) | 縦の余白（`--_space`）、外側のことは置く側が決める、`display` の 2 値と grid、本文の幅、論理プロパティ、重ねるときの位置（横幅基準の `margin`） |
| [defensive-css.md](defensive-css.md) | 変わるものは HTML（`style` 属性で値を渡す、`img` で差し替え）、固定サイズを避ける、文字と件数、画像の上の文字、ショートハンド、スクロール |
| [responsive.md](responsive.md) | 手段の順番、メディアクエリ（PC / SP）、コンテナクエリ（名前と閾値の式）、ビューポート単位、伸び縮みするサイズ |
| [state-interaction.md](state-interaction.md) | aria / data 属性での状態と Modifier（フォームのエラーも）、`:has()`、ホバー、動き、メニューの開閉、`data-js` と JS の作り方 |
| [design-tokens.md](design-tokens.md) | トークンの名前と持ち方、単位、色と透明度、z-index、文字組み |
| [markup-structure.md](markup-structure.md) | 英語の飾り文字が付いた見出し（`hgroup`）、カードのリンク、外部リンク、ページ内リンクの id、フォームの選択肢のまとめ方、表 |
| [image-display.md](image-display.md) | `img` と背景の使い分け、`img` の属性、スプライトと `mask-image` |
