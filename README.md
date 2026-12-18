# aerlume-update

Aerlume（RAU Works）の最新版情報です。プラグインは 1 日 1 回 `latest.json` を読み、新しい版があれば画面でお知らせします。

Latest version info for Aerlume (RAU Works). The plugin reads `latest.json` once a day to show an update notice.

## 版を出すときに書き換えるところ
- `version`：新しい版の番号（例 0.4.8）。プラグインの版より大きいとお知らせが出ます
- `notes_ja` / `notes_en`：変更点（短く。600 文字まで表示）
- `url_ja`：BOOTH の商品ページ、`url_en`：Payhip の商品ページ（https:// で始まるもの。空ならボタンなし）
