# AI × Short Video Portfolio

案件応募・転職活動で提出するための、3作品を掲載したローカルWebポートフォリオです。掲載作品はすべて架空案件を想定した自主制作です。

## ローカルで見る

`portfolio-site` フォルダでローカルHTTPサーバーを起動し、ブラウザで `http://127.0.0.1:4173/` を開きます。Pythonが使える場合は次の方法で確認できます。

```powershell
python -m http.server 4173
```

## 構成

- `index.html`：ページ本文
- `css/style.css`：レスポンシブデザイン
- `js/main.js`：ページ内スクロール、動画の同時再生防止
- `videos/`：掲載用にコピーした完成MP4
- `assets/`：動画ポスター画像

## 掲載作品

1. NEST CAFE — 店舗PR / Instagram Reels
2. LUMIA SKIN — 商品広告 / SNS Video Ad
3. Morning Habits — 情報・解説ショート動画

## 公開する場合

静的サイトとして、GitHub Pages、Cloudflare Pages、Netlifyなどへフォルダ一式を配置できます。動画ファイルを含むため、各サービスの容量・転送量上限を確認してください。
