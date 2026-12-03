# 状態と動き

## 状態と種類違いの表し方

状態は aria 属性で表し、CSS もそれを見る。aria で表せないときだけ data 属性を使う。種類の違い（Modifier）は data 属性で表す。

```html
<button class="c-accordion__button" aria-expanded="false">
<a class="c-button" data-color="secondary" data-size="small">
<p class="c-text" data-underline>
```

```css
.c-accordion__button[aria-expanded="true"] { ... }
.c-button[data-color="secondary"] { ... }
.c-text[data-underline] { ... }
```

- 属性名は「何が変わるか」、値は「どの種類か」
- 観点ごとに属性を分ける。`data-variant="secondary-small"` のようにまとめない
- 既定の見た目には属性を付けない（`data-color="primary"` は書かない）
- 付けるか付けないかの 2 つしかないものは、値のない属性にしてよい（`data-underline`）
- フォームのエラーの見た目も、class ではなく `[aria-invalid="true"]` で当てる
- 親の状態で子を変えるときは、子のセレクタを書かずに `:has()` で変数を切り替える

```scss
.c-choice {
  &:has(:checked) {
    --_mark-opacity: 1;
  }

  &__mark {
    opacity: var(--_mark-opacity, 0);
  }
}
```

## ホバーと動き

- ホバーは `@include hover` で書き、`:hover` を直接書かない（ポインターがある端末だけに当て、`:focus-visible` にも同じ見た目を当てる）
- 動きは CSS の `transition` / `animation` で付ける。JS は状態（aria / data 属性）を切り替えるだけにする
- `height: auto` への開閉は、grid の `grid-template-rows: 0fr` → `1fr` で作る。`max-height` に大きな値を入れてごまかさない

## 開閉する部品

- ハンバーガーメニューは `dialog` にせず、`button` の `aria-expanded` と `aria-controls` で開閉する

## JSとの分担

- JS が要素を拾う目印は `data-js` 属性（`data-js="accordion"`）。CSS では `data-js` を使わない
- JS は 1 つの機能を 1 つのクラス・1 つのファイル（`modules/_PascalCase.ts`）にし、`init()` を持たせる。`main.ts` で `new X().init()` し、対象の要素が無ければすぐ `return` する
