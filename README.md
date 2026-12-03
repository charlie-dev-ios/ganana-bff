# ganana-bff

> [!IMPORTANT]
> **このリポジトリはアーカイブ済みです。**
> Go の BFF は保留とし、認証・セッション管理は [ganana-web](https://github.com/charlie-dev-ios/ganana-web)（Next.js）のサーバー側が担います。
> Supabase の設定・migration（`supabase/`）と ADR も ganana-web に移しました。経緯は ganana-web の `docs/adr/0003-bff-in-nextjs.md` を参照してください。
> 以下はアーカイブ時点の記述です。

Ganana の BFF（Backend For Frontend）。web フロントエンド（ganana-web）と iOS アプリの双方を担う。

コア（勘定系など重いドメイン）は持たず、エッジレイヤーとして薄く保つ。詳細は [docs/architecture.md](./docs/architecture.md) を参照。

> **現在、Go の BFF は保留中です（デプロイしていません）。** 認証・セッション管理は ganana-web（Next.js）のサーバー側が担っています。経緯は [ADR 0003](./docs/adr/0003-bff-in-nextjs.md) を参照。
> このリポジトリでは引き続き Supabase の設定と migration（`supabase/`）を管理し、GitHub Actions で本番へ反映します。

## 必要なもの

- [mise](https://mise.jdx.dev/) — Go 本体のバージョン管理に使用

Go 本体のバージョンは [`mise.toml`](./mise.toml) で固定している。
ライブラリ（Gin / Viper / testify 等）のバージョンは [`go.mod`](./go.mod) で固定管理する。

## セットアップ

```sh
mise install      # mise.toml に固定された Go をインストール
mise run setup    # 依存ライブラリをダウンロード
```

## 設定

環境変数（`GANANA_` プレフィックス）で設定する。必須項目が欠けている場合は起動時にエラーとなる。

| 環境変数 | 必須 | 既定値 | 説明 |
| --- | :---: | --- | --- |
| `GANANA_SUPABASE_URL` | ✓ | — | Supabase プロジェクトの URL（例: `https://xxxx.supabase.co`） |
| `GANANA_SUPABASE_ANON_KEY` | ✓ | — | Supabase の publishable（anon）キー |
| `GANANA_SESSION_KEY` | ✓ | — | セッション封緘用の 32 バイト鍵（base64）。`openssl rand -base64 32` で生成する |
| `GANANA_AUTH_CALLBACK_URL` | ✓ | — | この BFF の `/auth/callback` の公開 URL。Supabase の Redirect URL 許可リストに登録する |
| `GANANA_POST_LOGIN_REDIRECT` | ✓ | — | ログイン完了後にブラウザを送る先 |
| `GANANA_PORT` | | `8080` | HTTP サーバの待ち受けポート |
| `GANANA_COOKIE_DOMAIN` | | （空） | セッションクッキーの `Domain` 属性。空ならホスト限定クッキー |
| `GANANA_COOKIE_SECURE` | | `true` | セッションクッキーに `Secure` 属性を付けるか。ローカル HTTP 開発時のみ `false` |
| `GANANA_ALLOWED_ORIGINS` | | （空） | CORS で許可するオリジン（カンマ区切り）。空なら CORS を無効化 |

`GANANA_SESSION_KEY` は秘匿情報である。漏洩した場合、任意のセッションを偽造できる。

## 開発

```sh
mise run dev      # 開発サーバを起動（デフォルト :8080）
mise run test     # テストを実行
mise run check    # gofmt / go vet によるチェック
```

ローカルで起動する例。

```sh
export GANANA_SUPABASE_URL=https://xxxx.supabase.co
export GANANA_SUPABASE_ANON_KEY=...
export GANANA_SESSION_KEY=$(openssl rand -base64 32)
export GANANA_AUTH_CALLBACK_URL=http://localhost:8080/auth/callback
export GANANA_POST_LOGIN_REDIRECT=http://localhost:3000/
export GANANA_COOKIE_SECURE=false
export GANANA_ALLOWED_ORIGINS=http://localhost:3000

mise run dev
```

## エンドポイント

| メソッド | パス | 認証 | 説明 |
| --- | --- | :---: | --- |
| `GET` | `/health` | | ヘルスチェック |
| `GET` | `/auth/login` | | Google ログインを開始し、Supabase の認可エンドポイントへリダイレクトする |
| `GET` | `/auth/callback` | | 認可コードをトークンと交換し、セッションクッキーを発行する |
| `POST` | `/auth/logout` | | Supabase 側のセッションを失効させ、クッキーを削除する |
| `GET` | `/auth/me` | ✓ | 現在ログイン中のユーザーを返す |

## 動作確認

```sh
curl localhost:8080/health
# => {"status":"ok"}
```

ログインはブラウザで `http://localhost:8080/auth/login` を開いて確認する。
事前に Supabase プロジェクト側で Google プロバイダを有効化し、`GANANA_AUTH_CALLBACK_URL`
を Redirect URL 許可リストへ登録しておく必要がある。

## Supabase のデプロイ

`supabase/` 配下の migration と設定（`config.toml`）は GitHub Actions（[`.github/workflows/supabase.yml`](./.github/workflows/supabase.yml)）で本番プロジェクトへ自動反映する。

| タイミング | 動作 |
| --- | --- |
| `main` 向け PR | `supabase db push --dry-run` で適用予定の migration を、`supabase config diff` で設定の差分を表示する（本番は変更しない） |
| `main` へのマージ | `supabase db push` で migration を適用し、`supabase config push` で設定を反映する |

いずれも `supabase/` 配下またはワークフロー自体に変更がある場合のみ実行される。

Auth の Redirect URL などの設定は、ダッシュボードではなく `config.toml` を編集して PR で変更する。
`config.toml` に書いていない項目（Google のクライアントシークレットなど）は反映時も本番の値が保たれる。
ダッシュボードで直接変更した場合は `supabase config pull` で `config.toml` に取り込むこと（取り込まないと次回の反映で上書きされる）。

リポジトリの Settings > Secrets and variables > Actions に以下を登録する。

| 種別 | 名前 | 内容 |
| --- | --- | --- |
| Secret | `SUPABASE_ACCESS_TOKEN` | Supabase の Personal Access Token（[作成ページ](https://supabase.com/dashboard/account/tokens)。対象プロジェクトに Read-write 権限） |
| Secret | `SUPABASE_DB_PASSWORD` | 本番プロジェクトの DB パスワード |
| Variable | `SUPABASE_PROJECT_ID` | 本番プロジェクトの Project ref（`uhitgoiltoqygdwdskll`） |

migration の追加は `supabase migration new <名前>` で行う。

## ディレクトリ構成

```
cmd/server/          エントリポイント
internal/auth/       認証エンドポイントと認証ミドルウェア
internal/config/     設定読み込み（Viper）
internal/handler/    HTTP ハンドラ
internal/middleware/ 共通ミドルウェア（CORS）
internal/session/    セッションの封緘・開封（AES-256-GCM）
internal/supabase/   Supabase Auth クライアント
supabase/            Supabase CLI の設定（config.toml）と migration
docs/                設計・開発ドキュメント
```

## ドキュメント

- [docs/architecture.md](./docs/architecture.md) — アーキテクチャと技術選定
- [docs/development.md](./docs/development.md) — 開発原則・規約
- [docs/adr/](./docs/adr/) — アーキテクチャ決定記録（ADR）
