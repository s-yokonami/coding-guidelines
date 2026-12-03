# 画像とアイコンの出し方

## 画像

- 画像は飾りでも `img` で置く（飾りは `alt=""`）。CSS の `background-image` を使うのは、柄をリピートしたいときだけ
- 比率と切り抜き（`aspect-ratio`・`object-fit`）、画像ごとのトリミング位置の渡し方は [defensive-css.md](defensive-css.md)に従う
- `img` には `width`・`height` を必ず書く。ファーストビューより下の画像は `loading="lazy"`
- 案件に画像の mixin（`+Image`）があれば、`img` を直接書かずにそれを使う

## アイコン

- HTML に置くアイコンは、1 枚ずつの SVG をビルドでスプライトにまとめ、`<use>` で呼ぶ
- CSS の疑似要素で出すアイコン（PDF・外部リンクなど）は、SVG を `mask-image` にし、色は `background-color` で付ける
- 大きさは `1em` で文字に合わせる
