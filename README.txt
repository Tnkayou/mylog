my log 1.1.1 - GitHub Pages用ファイル

【アップロード】
このフォルダ内の index.html / service-worker.js / manifest.json / icon.svg / apple-touch-icon.png / icon-192.png / icon-512.png を、GitHub Pagesで公開している同じ階層にすべてアップロードしてください。

【iPhoneでアイコンを反映する手順】
1. GitHubへのアップロード後、SafariでGitHub PagesのURLを開き直します。
2. すでにホーム画面に追加した「my log」は一度削除します（投稿データは通常、Webサイト側のlocalStorageに残りますが、念のため先にJSONバックアップしてください）。
3. Safariの共有ボタン →「ホーム画面に追加」から、もう一度追加します。
4. 新しいアイコンが表示されることを確認します。

【今後の更新】
アプリを変更したら service-worker.js の CACHE_NAME を my-log-v1.1.2 のように更新してください。

【投稿データ】
投稿はlocalStorageに保存されます。通常のコード更新では消えませんが、Safariのサイトデータ消去・URL変更・端末変更などに備えて、設定からJSONバックアップを保存してください。

v1.1.2 検索やホームのアイコンをiPhoneの絵文字に
v1.2.0 削除機能をオフにできる
