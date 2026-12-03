# レスポンシブ

参考：[CSS Responsive Rules（tak-dcxi）](https://gist.github.com/tak-dcxi/acd985cd8b7486a807f1c240731cc7e0)

## 手段の順番

まず、その要素をレスポンシブにする必要があるかを考える。必要なら次の順に試し、上で済むなら下は使わない。

1. **固定**：タグ、バッジ、アイコン、罫線など。アイコンは `1em` で文字に合わせれば足りる
2. **クエリなし**：`fit-content`、`flex-wrap: wrap`、`repeat(auto-fit, minmax(min(320px, 100%), 1fr))`、`min()` / `max()` / `clamp()`
3. **コンテナクエリ**：カードなど、いろいろな場所に置かれる部品（`c-`）の中の切り替え
4. **メディアクエリ**：ページ全体の段組み、画面に固定されるもの（モーダルなど）、必ず全幅で置かれるもの（ヒーローなど）

## メディアクエリ

デザインは PC と SP の 2 つで来るので、ページ全体の切り替えとトークンの値は PC / SP で分ける。

- ブレイクポイントは `media-breakpoint-up` / `media-breakpoint-down` で書き、`@media (width < …)` を直接書かない
- メディアクエリはファイルの最後にまとめず、ルールの中にネストする
- mixin が無い案件では、範囲の構文（`width >= …`）で書き、`min-width` / `max-width` は使わない

```scss
.p-hero {
  &__inner {
    display: block grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));

    @include media-breakpoint-down(md) {
      grid-template-columns: minmax(0, 1fr);
    }
  }
}
```

## コンテナクエリ

部品の中の切り替えは、PC / SP ではなく、中身が崩れる幅で決める。

- `container` には `--` で始まる名前を必ず付ける。名前のない `container-type` だけの指定はしない
- `container` を付けるのは部品のルートか、本当に必要な要素だけ。`html` / `body` やページ全体の枠には付けない（ページの切り替えはメディアクエリで）
- `:scope` 以外で `container` を付ける要素には、`.***-container` の class 名を付ける。`container` を持たない入れ物に `-container` の名前を使わない
- 閾値は「列の最小幅 × 列数 + gap × 隙間の数」のように、根拠がわかる式を `rem` で書く。条件の中に `var()` は書けない（値はそのまま書く）

```scss
.c-card-list {
  container: --card-list / inline-size;

  &__items {
    display: block grid;

    /* 160px の列 3 つと 24px の gap 2 つ */
    @container --card-list (inline-size >= calc(160 / 16 * 1rem * 3 + 24 / 16 * 1rem * 2)) {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
  }
}
```

コンテナにする要素の注意：

- コンテナ自身に `padding` / `border` を付けない。閾値と `cqi` がずれる。コンテナはサイズを測るだけにして、見た目は子で付ける
- 中身で幅が決まる要素（`fit-content`、inline、`flex-grow` のない flex の子など）と、`subgrid` を使う要素には付けない
- 中に `position: fixed` の要素を入れない

## 単位

- ビューポート単位は論理の `svi` / `svb` を基本にする。`vw` / `vh` は使わない。`dvb` はスクロールでレイアウトがずれるので避け、常に画面の高さいっぱいにしたい背景などは `lvb`
- ビューポート単位はページの余白やヒーローなど、メディアクエリで切り替える側で使う。部品の幅や文字サイズを画面幅だけで決めない
- `cqi` は、名前付きのコンテナが必ずある子孫でだけ使う。`cqb` / `cqw` / `cqmin` / `cqmax` は使わない
- 画面の高さいっぱいの要素は `block-size` ではなく `min-block-size` にする
- `inline-size: 100vw` は使わない

## 伸び縮みするサイズ

- デザインの px は `px()` か `rem()` で包む（`rem(32)`）。画面幅と文字サイズの拡大に合わせて伸び縮みさせるため、px を直接書かない
- 関数が無い案件で画面幅に合わせて伸び縮みさせるときは、`clamp(最小, rem + 相対単位, 最大)` にする。最小と最大は `rem`、中の値は必ず `rem` と `svi`（部品なら `cqi`）の足し算にする。`svi` だけにすると、文字サイズの設定が効かなくなる

```css
/* 360px で 14px、1280px で 18px */
font-size: clamp(14 / 16 * 1rem, 0.00435 * 100svi + 12.43 / 16 * 1rem, 18 / 16 * 1rem);
```
