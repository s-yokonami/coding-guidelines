# 値と文字

## トークン

- 色・フォント・太さは変数を使い、値を直接書かない
- サイト全体のトークンはサイズの名前で付ける（`--space-lg`、`--font-size-2xl`、`--rounded-md`）。太さも変数にする（`--font-bold`）
- PC と SP で値が違うトークンは、Sass の map に `(pc: 24, sp: 16)` の組で持ち、`@each` でカスタムプロパティにする。SP の値はブレイクポイントで上書きする

```scss
$spaces: (
  'md': (pc: 16, sp: 12),
  'lg': (pc: 24, sp: 16),
);
```

## 単位と値

- デザインの px は `px()` か `rem()` で包む。関数が無い案件では既存のコードに合わせ、決まっていなければ `rem`。`html { font-size: 62.5% }` は使わない
- 透明度は `oklch(from #000 l c h / 0.1)` で付ける。`rgba()` や `#rrggbbaa` は使わない
- z-index に直接書いてよい数字は `1` と `-1` だけ。それ以外は変数（`--z-index-header`）で、ほかの層との前後は `calc(var(--z-index-header) + 1)` のように変数から決める

## 文字組み

- `letter-spacing` は `em` で書く（デザインツールの `50` → `0.05em`）
- `font-feature-settings: "palt"` は、デザインで約物を詰めているところ（見出しなど）だけに当てる。本文や body には当てない
- 改行位置は `<br>` より CSS（`text-wrap: balance` / `pretty`、`word-break: auto-phrase`）で整える。`<br>` はデザイン上どうしても要るときだけ。原稿どおりの改行はこの限りでない
