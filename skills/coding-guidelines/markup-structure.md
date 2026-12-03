# 文書の組み方

## 見出し

- 英語の飾り文字が付いた見出しは `hgroup` でまとめ、`h` を先に書く。見た目の順番は CSS の `order` で入れ替える

```html
<hgroup class="c-heading-section">
  <h2 class="c-heading-section__title">私たちについて</h2>
  <p class="c-heading-section__en">ABOUT</p>
</hgroup>
```

## リンク

- カードは全体を `a` で囲む。カードの中に別のリンク（タグ、カテゴリなど）があるときだけ、見出しの `a` の `::after` をカード全体に広げ、中のリンクをその上に重ねる
- 外部リンクとファイルへのリンクは、`target` / `rel` / `title` を手で書かず、ヘルパー（`blank()` / `fileLink()`）を `&attributes` で渡す。ファイルの種類のアイコンは CSS で出す
- ページ内リンクの飛び先の id は `anchor-` で始める（`id="anchor-access"`）。固定ヘッダーの分の `scroll-margin-block-start` は、base で `[id^="anchor-"]` にまとめて当てる

## フォーム

- ひとまとまりの選択肢は、`div` に `role="radiogroup"`（チェックボックスは `role="group"`）を付け、見出しの要素を `aria-labelledby` でつなぐ。`fieldset` / `legend` は CSS が効きにくいので使わない
- `maxlength` を入力チェックの代わりにしない。何も言わずに入力を止めてしまう

## 表

- 幅が収まらない `table` は横スクロールの枠で囲む。枠には `tabindex="0"` と、`aria-label` などで名前を付ける
