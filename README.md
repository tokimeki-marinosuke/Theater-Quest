# Theater-Quest

名城大学イノベーションハブのシアターと連携し、スマートフォンを使って研究室を巡るためのWebアプリです。既存のUnityプロジェクトとは独立して開発します。Phase 1 は開発環境と動作確認画面のみです。クエストやFirebase連携はまだありません。

## Windows 11 で準備するもの

以下をインストールしてください。インストール後は開いているターミナルとVS Codeを再起動します。

- [Node.js](https://nodejs.org/en/download) は **24.x LTS** を推奨します。Windows用インストーラーを使うと npm も入ります。Node.js は開発ツールを実行し、npm は必要なパッケージとコマンドを管理します。
- [Git for Windows](https://git-scm.com/download/win) はファイルの変更履歴を管理します。
- [GitHub Desktop](https://desktop.github.com/) はGitの操作を画面から行うために使います。リポジトリにアクセスできるGitHubアカウントでサインインしてください。
- [Visual Studio Code](https://code.visualstudio.com/)（VS Code）はコードの編集とコマンドの実行に使います。
- ブラウザはWindowsに付属するMicrosoft Edgeで確認できます。

## 初回セットアップ

1. GitHub Desktop の「File」→「Clone repository」→「URL」を開きます。Clone はリポジトリをPCにコピーする操作です。
2. URL に `https://github.com/tokimeki-marinosuke/Theater-Quest` を入力します。「Local path」で保存先を確認し「Clone」を押します。
3. 「Current branch」で開発環境が入っているブランチを選びます。統合前は共有後の `feature/setup-vite-typescript`、統合後は `main` が起点です。変更するときは「Current branch」→「New branch」で自分の作業ブランチを作ります。main に直接コミットしないでください。
4. VS Code の「ファイル」→「フォルダーを開く」で、保存した `Theater-Quest` を選びます。左側に `package.json` があることを確認します。
5. 「ターミナル」→「新しいターミナル」を選びます。以下を1行ずつ入力して Enter キーを押し、それぞれバージョンが表示されることを確認します。

```sh
node -v
npm -v
git --version
```

続いて、必要なパッケージを `package-lock.json` に記録されたバージョンでインストールし、開発サーバーを起動します。

```sh
npm ci
npm run dev
```

ターミナルの `Local` に表示されたURL（例 `http://localhost:5173/`）を Ctrl キーを押しながらクリックします。次の3行が表示されれば成功です。

> Theater Quest<br>
> シアター連携型クエストWebアプリ<br>
> 開発環境の構築が完了しました

起動中はターミナルを開いたままにします。ファイルを保存するとブラウザに変更が反映されます。停止するにはターミナルで **Ctrl + C** を押します。終了の確認が出たら Y を入力して Enter を押します。

## 2回目以降

1. GitHub Desktop で作業ブランチを確認し、「Fetch origin」を押します。「Pull origin」が表示されたら押して更新を取り込みます。
2. VS Code で同じフォルダーを開きます。依存関係が更新された場合や `node_modules` がない場合は `npm ci` を実行します。
3. ターミナルで `npm run dev` を実行し、表示されたURLを開きます。

## スマートフォンでの確認

1. PCとスマートフォンを、端末同士で通信できる信頼済みの同じネットワークに接続します。
2. 開発サーバーを停止し、`npm run dev:host` を実行します。ネットワーク内の他の端末からもアクセスできるため、公共Wi-Fiでは使わないでください。
3. スマートフォンのブラウザに、ターミナルの `Network` に出たURL（例 `http://192.168.1.10:5173/`）をポート番号まで入力します。`localhost` はスマートフォン自身を指します。
4. 確認後は Ctrl + C で停止します。

## 型チェックとビルド

| コマンド | 動作 |
| --- | --- |
| `npm run typecheck` | TypeScriptの型の誤りを確認します。 |
| `npm run build` | 型チェックに成功すると、公開用ファイルを `dist/` に生成します。 |
| `npm run preview` | ビルド後に実行し、表示されたURLで生成結果を確認します。 |

プレビュー中にソースを変更したら、Ctrl + C で停止してビルドからやり直します。

## 使用技術とファイル構成

Vite は開発サーバーの起動とビルドを担当します。フレームワークを使わず、HTMLで構造、CSSで見た目、Vanilla TypeScriptで処理を記述します。

```text
Theater-Quest/
├── public/images/.gitkeep  画像用フォルダーをGitに残す空ファイル
├── src/
│   ├── main.ts             TypeScriptの入口。現在はCSSを読み込む
│   └── style.css           画面の配置と文字のスタイル
├── index.html              ページの構造と表示内容
├── package.json            npmコマンドと依存パッケージの定義
├── package-lock.json       npmが生成する依存関係の記録。Gitで共有する
├── tsconfig.json           TypeScriptの設定。strictを有効化
├── .gitignore              Gitの管理対象から除外するファイルの設定
└── README.md               この手順書
```

`node_modules/` はインストール先、`dist/` はビルド結果です。どちらも自動生成され、Gitの管理対象外です。

## よくあるエラー

| 症状 | 対処方法 |
| --- | --- |
| node や npm が認識されない、EBADENGINE が出る | Node.js 24.x をインストールし、VS Code を再起動して `node -v` を確認します。 |
| PowerShell で npm.ps1 を実行できない | `npm.cmd ci` や `npm.cmd run dev` のように npm を npm.cmd に置き換えます。 |
| package.json が見つからない | VS Code で開いたフォルダーとブランチを確認し、プロジェクト直下で新しいターミナルを開きます。 |
| vite が認識されない | `npm ci` が成功したことを確認してから再度起動します。 |
| npm ci でロックファイルの不一致が出る | package.json と package-lock.json が同じ変更に対応しているかチームで確認します。 |
| PCでページが開かない | サーバーが起動中か確認し、今回表示された Local のURLを使います。ポート番号は変わることがあります。 |
| スマートフォンから開けない | dev:host の起動と Network のURLを確認します。学内Wi-Fiの端末間通信制限やWindowsファイアウォールの設定は管理者に確認してください。 |
