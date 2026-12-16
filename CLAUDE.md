# 株式会社VERTIQ コーポレートサイト

公開先は https://vertiq.jp 。GitHub Pages（main ブランチの直下）で配信している。静的な HTML だけで、ビルドは要らない。

## 直し方
1. このリポジトリを clone する（https://github.com/shindory2000/vertiq-site）
2. HTML、`assets/style.css`、`images/` を直す。ページは 16 枚（トップ、会社情報、事業内容 4、パートナー 4、お知らせ、お問い合わせ、プライバシー、取引 2、開発）
3. main に push する。1〜2 分で vertiq.jp に反映される。別のサービスへの登録や操作は要らない
4. CSS や画像を直したら、読み込みの `?v=` の数字を上げる（古い表示が残らないように）

## 決まり
- サイト内のトップへのリンクは `./` にする（`index.html` にしない）。トップの題名は「トップ｜株式会社VERTIQ」
- `CNAME`（vertiq.jp）、`.nojekyll`、`robots.txt`、`sitemap.xml`、`googled399ed801bd6eabf.html`（Google Search Console の所有確認）は消さない。ページを足したら sitemap.xml に1行足す
- 各ページの `<title>`、description、canonical、og は、そのページの内容に合わせる。canonical は `https://vertiq.jp/ページ名.html`
- 代表者、所在地、資本金など会社の事実は、依頼された値だけを使う。作らない

## 問い合わせフォーム（contact.html）
mailto 方式。ボタンを押すと、入力内容を本文に入れたメールが、送る人のメールアプリで開く。送る人がメールの送信ボタンを押して完了する。外部サービスやアカウントは使っていない。受け取り先は contact.html の `action` と `CONTACT_TO` の2か所。

## ドメインと DNS
ドメインはお名前.com（vertiq.jp）。ネームサーバーは 01〜04.dnsv.jp。A レコード 4 つ（185.199.108〜111.153）と、www の CNAME（shindory2000.github.io）が GitHub Pages 向け。変えない。メールを使う時は MX レコードを足す必要がある（今は未設定）。
