# Rails API テンプレート

Rails API + Next.jsのプロジェクトで使い回せる**最小限の環境構築テンプレート**です。

## 概要

このテンプレートは、新しいプロジェクトを始める際にコピー&ペーストですぐに開発を始められるように設計されています。

### 技術スタック

- **Ruby**: 3.3.6
- **Rails**: 7.2系
- **DB**: PostgreSQL 16
- **Docker**: Compose v2形式（compose.yml）
- **ポート**: 3001

### 含まれているgem

**必須gem:**
- `rails` - Railsフレームワーク
- `pg` - PostgreSQLアダプター
- `puma` - Webサーバー
- `rack-cors` - CORS対応（フロントエンド連携用）
- `bootsnap` - 起動高速化

**開発・テスト用gem（rails new で自動追加、不要なら削除可能）:**
- `tzinfo-data` - タイムゾーン情報（Windows用、Docker環境では不要）
- `debug` - デバッグツール
- `brakeman` - セキュリティ脆弱性チェック
- `rubocop-rails-omakase` - コードスタイルチェック

## 使い方

### 1. このリポジトリをクローン

```bash
git clone <このリポジトリのURL>
cd <リポジトリ名>
```

### 2. Docker環境で起動

```bash
docker compose up
```

初回起動時に自動的に以下が実行されます：
- Dockerイメージのビルド
- gem のインストール
- PostgreSQLコンテナ起動
- データベース作成
- Railsサーバー起動

### 3. 動作確認

ブラウザで http://localhost:3001 にアクセス

**疎通確認エンドポイント:**
- `GET /api/v1/health` - API疎通確認用（サンプル実装）
- フロントエンドテンプレートから自動的に呼び出されます
- レスポンス: `{"status":"ok","message":"APIが正常に動作しています"}`

### 4. 新しいプロジェクト用にカスタマイズ

**疎通確認エンドポイントの置き換え:**
- `/api/v1/health` はサンプル実装です
- プロジェクトに合わせて作り直すか、削除してください
- フロントエンドと連携している場合は、フロントエンド側も合わせて修正が必要です

**その他のカスタマイズ:**
- APIエンドポイントを追加
- 必要なgemを追加
- データベーススキーマを設計
- etc...

## 環境変数

開発環境の環境変数は `compose.yml` に記載済みです。
環境変数ファイルのコピーは不要です。

**本番環境では `.env` ファイルで管理してください。**

### 環境変数一覧（compose.yml参照）

- `DATABASE_HOST`: データベースホスト（デフォルト: db）
- `DATABASE_USER`: データベースユーザー（デフォルト: postgres）
- `DATABASE_PASSWORD`: データベースパスワード（デフォルト: password）
- `DATABASE_NAME`: データベース名（デフォルト: app_development）
- `CORS_ORIGINS`: CORS許可オリジン（デフォルト: http://localhost:3000）

## コンテナの停止

```bash
docker compose down
```

ボリュームも削除する場合：
```bash
docker compose down -v
```

## プロジェクトへの組み込み手順

1. このリポジトリの内容を新しいプロジェクトリポジトリにコピー
2. `docker compose up` で起動確認
3. プロジェクト固有の実装を開始

## フロントエンドとの連携

このテンプレートは Next.js フロントエンドとの連携を前提としています。

- CORS設定済み（`rack-cors` gem）
- `config/initializers/cors.rb` で許可オリジンを設定可能
- デフォルトでは http://localhost:3000 を許可

## 注意事項

- Mac/Windows両対応（Docker Desktop必須）
- 開発環境専用の設定です
- 本番環境では適切なセキュリティ設定を行ってください
