# 余白と配置

## 縦の余白

部品は自分で margin を書かない。上に空けてほしい余白を `--_space` で宣言し、並べる側が `> * + *` でそれを margin にする。

```scss
/* 部品：希望だけ宣言する */
.c-text {
  --_space: var(--space-lg);
}

/* 並べる側：margin を付ける */
.l-contents__inner {
  @include where('> * + *') {
    margin-block-start: var(--_space, var(--space-5xl));
  }
}

/* 見出しの直後だけ詰める */
.c-heading-section {
  + * {
    --_heading-space: var(--space-2xl);
    margin-block-start: var(--_heading-space);
  }
}
```

横に並ぶ要素の間は、margin より flex / grid の `gap` で取る。

## 外側のことは置く側が決める

`c-` はどこに置いても崩れないようにし、自分の外側に関わるプロパティを直接持たない。次のものは置く側（親の Element）で指定するか、変数で受け取る。

- 外側の余白：`margin`（縦の余白は上の `--_space` で）
- 大きさ：`inline-size` / `block-size`（`min-` / `max-` は中身の都合なら持ってよい）
- 配置：`position: absolute` と `inset`、`grid-area`、`align-self` / `justify-self`、`flex`

例外は、`position: fixed` のモーダル、`1em` で作る小さなアイコンなど、置かれる場所に関係なく決まるものだけ。

## 書き方

- `display` は 2 値の構文で書く（`block grid`、`block flex`、`inline flex`、`block flow`）。`grid` / `flex` の 1 値は使わない
- grid の列は `minmax(0, 1fr)` で書き、中身で列が広がらないようにする（`repeat(2, minmax(0, 1fr))`）
- 本文の幅は、コンテンツの枠に名前付きのグリッド線（`full` / `content`）を引いて決める。画面幅いっぱいにしたい子は `grid-column: full` にする
- 物理プロパティを使わない。`max-inline-size`、`margin-block-start`、`inset-inline-end` のように論理プロパティで書く
- border は、リセットで `border-style: solid; border-width: 0` を当てておき、使うところでは幅（`border-block-end-width`）と色（`border-color`）だけ書く

## 重ねるときの位置

- `position: absolute` は重ねるしかないときだけ使う。重ねるときも grid の同じセルに置くなど、流れを崩さない方法を先に考える
- 位置は、すべて親の横幅を基準に決める。`inset` は基準にする辺を `0` にするだけにし、ずらす量は `margin` の `%` で書く。`inset-block-start: 10%` は親の高さが基準になり、中身の量で位置が変わってしまう。`margin` の `%` は縦方向でも親の横幅が基準になる

```scss
.p-hero__deco {
  position: absolute;
  inset-block-start: 0;
  inset-inline-end: 0;
  margin-block-start: 8%;   /* 親の横幅の 8% */
  margin-inline-end: 4%;
}
```
