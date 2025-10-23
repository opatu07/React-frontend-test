## 概要

Docker 上で動作する React（Vite）開発環境です。ソースはホスト側で編集し、コンテナ内で依存解決・実行します。ホットリロード（HMR）対応、既定のアクセス先は http://localhost:5173 です。

## 主な構成

- `docker-compose.yml`: 開発用コンテナの定義（ポート/ボリューム/環境変数）
- `Dockerfile`: Node 20（Debian slim）ベースの実行環境
- `docker/entrypoint.sh`: 初回起動時に依存関係を自動インストール
- `app/`: React + Vite のアプリケーション本体（このディレクトリに作成）

## セットアップ手順

前提: macOS + Docker Desktop がインストール済み。

1) リポジトリを取得

```zsh
git clone https://github.com/opatu07/python-backend-test.git
cd react-frontend-test
```

2) `app` ディレクトリに React（Vite）を作成

最も簡単なのは Vite のテンプレートを使う方法です（TypeScript 推奨）。

```zsh
# プロジェクト直下で実行（react-frontend-test/）
npm create vite@latest app -- --template 
```

すでに別の React アプリがある場合は、その中身を `./app` に配置してください。

3) イメージ作成、コンテナを起動（初回は依存が自動インストールされます）

```zsh
docker compose build
docker compose up -d
```

4) ブラウザでアクセス

```text
http://localhost:5173
```

画面が表示され、ソース編集が即時反映されればセットアップ完了です。

## 注意事項

- 依存関係（node_modules）はコンテナ側の named volume に保持します。ホストには展開されません。
- 依存追加やスクリプト実行（npm i / npm run build など）は、OS差異を避けるためコンテナ内での実行を推奨します。

  例:
  ```zsh
  docker compose exec web npm i <package>
  docker compose exec web npm run build
  ```

- HMR が反映されない場合は、`CHOKIDAR_USEPOLLING=true`（既定で有効）を確認してください。負荷が高い場合はポーリング間隔の調整や設定の無効化を検討してください。
- ポート `5173` が使用中だと起動に失敗します。必要に応じて `docker-compose.yml` のポート設定を変更してください。
- Apple Silicon/macOS と Linux の依存差異（ネイティブバイナリ）を避けるため、`npm install` は基本的にコンテナ内で行ってください。

## ライセンス

本プロジェクトのライセンスは MIT を想定しています。
