# Running Log 入口ページ

iPhone・Android のホーム画面に、Running Log のアイコンで追加するためのページです。
Google Apps Script のアプリは Google のページの中で表示されるので、ホーム画面のアイコンをアプリ側から指定できません。
そこで、アイコンを持ったこのページを別の場所に置き、ホーム画面のアイコンから開いたらすぐ Running Log に移るようにしています。

開いてから Running Log が出るまでの間は、部訓の習字（報連相／挨拶・返事／三悪回避／遅刻、欠席回避／冷笑厳禁）を出します（絵は `index.html` の中に入っています。もとは部で用意した画像）。

このページに秘密の情報は入っていません（部員それぞれの鍵は、各自のホーム画面のアドレスにだけ入ります）。公開のリポジトリに置いて大丈夫です。

## ファイル

- `index.html`：入口ページ
- `apple-touch-icon.png`：iPhone のホーム画面のアイコン（180×180）
- `icon-192.png`：ブラウザのタブ・Android のアイコン（192×192、角は透明）

## GitHub Pages に置く手順（無料）

1. GitHub にログインします（アカウントがなければ無料で作れます）。
2. 右上の「＋」→「New repository」で、名前を `runninglog`、「Public」にして作ります。
3. 「Add file」→「Upload files」で、このフォルダの3つのファイル（`index.html`・`apple-touch-icon.png`・`icon-192.png`）をアップロードし、「Commit changes」を押します。
4. 「Settings」→ 左の「Pages」→「Source」を「Deploy from a branch」、「Branch」を `main`・`/ (root)` にして「Save」を押します。
5. 数分後に出る `https://（ユーザー名）.github.io/runninglog/` を、Running Log の管理タブ「LINEとアプリのURL」→「入口ページのURL」に貼って保存します。
6. Apps Script で新しいバージョンをデプロイします（ブラウザのタブにもアイコンが出るようになります）。

部員は、設定の「ログインしたままにする」→「ホーム画面に追加する」から、このページを開いて追加します。
