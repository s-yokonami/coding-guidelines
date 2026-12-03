# 崩れない・更新に強いCSS

参考：[変わるものはHTML、設計はCSS（WAN55）](https://note.com/wan55_column/n/n80f11865d972)、[Defensive CSS](https://defensivecss.dev/)

公開後も文言・画像・件数は変わる。長い文、差し替えた画像、増えた件数、空の項目でも崩れないように最初から組み、更新が HTML の編集だけで済むようにする。

## 変わるものはHTML、変わらない設計はCSS

- 公開後に変わるもの（画像、文言、ページごとに違う値）は HTML に置き、全ページ共通の見た目は CSS に置く
- ページごとに違う値は、`style` 属性でカスタムプロパティの値だけ渡す。CSS には受け口（`var()` と既定の値）だけ用意する。`p-hero--about` のような個別のセレクタを増やさない
- `style` 属性に書くのは値だけ。`style="color: red"` のように見た目のプロパティを HTML に書かない
- 差し替える画像は `img` の `src` で持つ。CSS の背景画像にしない（差し替えのたびに CSS を直すことになる）
- 全部を HTML に出す必要はない。公開後に変わるもの・ページごとに違うものだけを対象にする

```html
<img class="p-hero__image" src="/img/about/hero_01.jpg" alt="" width="1440" height="600"
  style="--_object-position: 50% 35%;">
```

```css
.p-hero__image {
  inline-size: 100%;
  aspect-ratio: 12 / 5;
  object-fit: cover;
  object-position: var(--_object-position, center);
}
```

## 大きさ

- 固定の `inline-size` / `block-size` を使わない。幅は `max-inline-size`・`fit-content`・`min(320px, 100%)`、高さは `padding` → `min-block-size` → `aspect-ratio` の順に考える。固定はアイコンなど形が決まったものだけ
- `inline-size: 100%` / `block-size: 100%` を足さない。block 要素、`inset: 0`、flex / grid の stretch で足りるなら書かない。`img` など枠いっぱいに広げる置換要素は付けてよい
- grid の列の最小幅は `minmax(min(320px, 100%), 1fr)` のように `min()` で包み、狭い画面ではみ出さないようにする

## 文字と件数

- 長い単語や URL には `overflow-wrap: anywhere`。flex / grid の子には `min-inline-size: 0` を付け、中身で広がらないようにする
- `white-space: nowrap` は理由がなければ付けない
- 件数が増え減りする flex には `flex-wrap: wrap` を付ける。grid は、列を埋めて伸ばしたいなら `auto-fit`、少ないときも列の幅を保ちたいなら `auto-fill`
- 内容が無い・少ないときも考える。画像が無い、文字が 1 行だけ、一覧が 0 件でも崩れないか確かめる。空の要素の余白は `:empty` などで消す

## ショートハンド

- 副作用のあるショートハンドを避ける。`margin: 0 auto` → `margin-inline: auto`、背景色だけなら `background-color`
- `flex: 1` は `flex-basis` も 0 にするので、`flex-grow: 1` と使い分ける

## スクロール

- `scrollbar-gutter: stable` で、スクロールバーの有無でレイアウトがずれないようにする
- モーダルやメニューなど中でスクロールする要素には `overscroll-behavior: contain` を付け、後ろのページがスクロールしないようにする

## 既存のサイトを直すとき

一部からでも直してよい。固定の `height`、`white-space: nowrap`、内容のある背景画像を洗い出し、更新が多い箇所・崩れの報告が多い箇所から直す。置き換えでレイアウトが変わることがあるので、直したら表示を確認する。
