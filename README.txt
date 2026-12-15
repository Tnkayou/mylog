my log 1.1.0 - GitHub Pages用ファイル

【アップロード】
このフォルダ内の index.html / service-worker.js / manifest.json / icon.svg を、GitHubリポジトリの同じ階層（通常はリポジトリ直下）にすべてアップロードしてください。

【更新方法】
1. 以後、アプリを変更したら index.html など変更したファイルをGitHubへアップロードします。
2. service-worker.js の CACHE_NAME を my-log-v1.1.1 のように必ず変更します。
3. iPhoneのホーム画面アプリを開き、設定 → アップデートを確認 → 最新版に更新 を押します。

【投稿データ】
投稿は localStorage に保存され、Service Workerのキャッシュ削除対象ではありません。通常のアプリ更新で投稿は消えません。ただしSafariのサイトデータ消去・端末変更などに備え、設定からJSONバックアップを定期的に保存してください。

【注意】
Service WorkerはHTTPSのGitHub Pagesで動作します。初回公開後、Safariで一度サイトを開いてからホーム画面に追加してください。すでにホーム画面に追加済みの場合も、同じGitHub Pages URLを使い続けてください。
