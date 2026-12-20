# ichi-home

壱ホーム(自分専用のトップページ)の画面です。

## どこで作っているか

- 作成・改修は **Claude Duet** で行っています(2026年12月作成)。改修を頼むときは Claude Duet を開いてください。
- 公開先: GitHub Pages(このリポジトリ)
- データ: Google Apps Script「壱ホームAPI」(リンクはNotionのリンク表から取得)

## しくみ

- `index.html` … 画面のすべて(天気・マーケット・予定・TODO・リンク・編集モード)
- `sortable.min.js` … 編集モードの並び替え用(SortableJS, MIT)
- データ係のアドレスと合言葉は各端末のブラウザにだけ保存します。このリポジトリには書きません。
