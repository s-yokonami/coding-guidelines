# 部品の作り方

## class名

FLOCSS + BEM。`l-`（レイアウト）/ `c-`（コンポーネント）/ `p-`（プロジェクト）/ `u-`（ユーティリティ）、Element は `__`。

- `l-` はサイト共通の枠（header / footer / main / container など）だけ。セクション内の並べ方には使わない
- `u-` は最小限。SP だけの表示や視覚的に隠す（`u-visually-hidden`）など、決まったものだけ作る。余白用の `u-` は作らない
- Element は孫要素でも `Block__要素`（`p-news__item` の中の日付は `p-news__date`）。入れ子が深くなって意味のまとまりがあれば、`親-子` の名前で別の Block にする（`l-header` の中の `l-header-nav`）
- `is-` `js-` などの class を CSS のセレクタに使わない

## 種類違い

- 色や大きさなど、構造が同じで見た目だけ違うものは data 属性で表す（`data-color="secondary"`）。Modifier の class（`--secondary`）は使わない。書き方は [state-interaction.md](state-interaction.md)に従う
- HTML の構造が違うものは別の Block にし、役割で名前を付ける（`c-heading-section` / `c-heading-page`）。`c-heading-a` / `-b` のような記号にしない

## セレクタとネスト

- 詳細度を上げない。class 1 つで指定し、id・`!important`・class の子孫セレクタで強めない
- 要素には基本的に class を付ける。タグセレクタは Block 内の末端の要素にだけ使ってよい（`.p-hero img`、`.c-text span`）
- Element は `&__` でつないでよい。ネストは 3 階層まで
- 状態などで Block 自身から Element を指すときは、`$this: &;` と `#{$this}__icon` を使う
- Sass のネストの中で `:where()` を使うときは `where` mixin を使う（`&` が展開されないため）

## @layer

新しく作る案件では `@layer` を使い、FLOCSS の層をそのまま層にする。リセットは `base` に含める。外部ライブラリの CSS も層に入れ、詳細度ではなく層の順で勝ち負けを決める。

```css
@layer base, layouts, components, projects, utilities;
```

## Blockの変数と上書き

Block の中身を外から上書きしない。変えたいところは、Block が変数で受け取れるようにし、置く側から値を渡す。

- Block に属する変数は、すべて `--_` で始める
- 外から渡せるものには Block 名を入れ（`--_button-bg`）、中だけで使うものは入れない（`--_padding`）

```scss
/* c-button 側：受け取れるようにする */
.c-button {
  --_padding: rem(16);
  padding-inline: var(--_padding);
  background-color: var(--_button-bg, var(--color-primary));
}

/* 置く側：値だけ渡す */
.p-hero__button {
  --_button-bg: var(--color-white);
}
```

`.p-hero .c-button { background-color: ... }` のように、置く側から直接書き換えない。

画像のトリミング位置など、ページやコンテンツごとに違う値は、CSS ではなく HTML の `style` 属性から渡す（[defensive-css.md](defensive-css.md)に従う）。

## Pug

- `c-` の Pug の mixin 1 つに、SCSS のファイル 1 つを対応させる
- 部品の mixin は `mixin Name(主な引数, props = {})` の形にし、先頭で `props` を分割代入する。一覧を受け取るものは `items = []`
- Modifier は props をそのまま data 属性に渡す（`data-color=color`）。値が `undefined` なら Pug は属性を出さないので、既定の見た目では属性が付かない
- mixin の使い方の説明はコメントで書かない（code-comment-rules スキルに従う）。引数の名前と分割代入で、渡せるものがわかるようにする

```pug
mixin Button(text, props = {})
  -
    const {href, color, size} = props
  a.c-button(href=href data-color=color data-size=size)= text
```
