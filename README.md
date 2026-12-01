# 奥多摩・大月 旅行行程ページ

## 内容
- `index.html`：スマートフォン向けの行程ページ
- Excelファイルの「一日目」の入力内容をもとに表示します。
- このページ自体は外部サーバーや画像アップロードを使わず、HTML内にデータを含めています。

## 公開してQRコードを作る手順（GitHub Pages）
1. GitHubにログインし、新しいPublicリポジトリを作成します（例：`okutama-route`）。
2. このZIPを解凍し、中の `index.html` をリポジトリの最上位にアップロードします。
3. GitHubのリポジトリで Settings → Pages を開きます。
4. Build and deployment の Source を「Deploy from a branch」にし、Branchを `main`、Folderを `/(root)` にして Save。
5. 公開された `https://ユーザー名.github.io/okutama-route/` のURLを確認します。
6. そのURLを使ってQRコードを作成します。QRコードを読み取るとGoogle検索ではなく、この専用ページが開きます。

## 公開範囲について
Publicリポジトリのページは、URLを知っている人だけでなく、誰でも閲覧できる状態です。個人情報や公開したくない情報が含まれていないか確認してから公開してください。
