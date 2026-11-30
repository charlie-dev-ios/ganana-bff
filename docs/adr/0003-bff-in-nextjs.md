# ADR 0003: BFF の役割を ganana-web（Next.js）に移し、Go の BFF を保留する

- ステータス: Accepted
- 日付: 2026-11-30
- 関連: [ADR 0001](./0001-authentication-provider.md)（「iOS は BFF 経由でログインする」前提を見直す）、[ADR 0002](./0002-session-strategy.md)（本 ADR で置き換える）

## コンテキスト

Go の BFF（ヘルスチェック・Google ログイン・封緘クッキーによるセッション管理）を実装し、本番へデプロイして疎通確認しようとした。デプロイ先としては Cloud Run を検討し、Dockerfile と GitHub Actions のワークフローまで用意した。

しかし次の問題が明らかになった。

- **デプロイ基盤の初期構築が重い**: API の有効化、Artifact Registry、Secret Manager、サービスアカウント 2 つ、Workload Identity 連携が必要になる。手元の環境によっては（スマートフォンのみ等）この構築自体が完了できなかった
- **独自ドメインが別途必要**: [ADR 0002](./0002-session-strategy.md) はセッションクッキーのために「BFF と web を同一のレジストラブルドメインに置く」ことを前提としている。Cloud Run（`*.run.app`）と Vercel（`*.vercel.app`）は別サイトのため、web と結合するには独自ドメインの取得と割り当てが避けられない
- **運用対象が 2 つになる**: web（Vercel）と BFF（Cloud Run）でデプロイ・設定・監視が二重になる

一方で、現時点の BFF の機能は**認証とセッション管理のみ**であり、集約 API や重いドメインロジックはまだ存在しない。web は既に Vercel（`hnd1`）にデプロイされており、Next.js はサーバー側の処理（Route Handler / Server Component / Proxy）を持てる。

## 決定要因

- デプロイ・運用の対象を最小にすること（MVP）
- セッションクッキーを安全に扱えること（HttpOnly、トークンをブラウザの JavaScript に渡さない）
- 独自ドメインなしで成立すること
- 開発原則の YAGNI / Simplicity に沿うこと

## 検討した選択肢

| 選択肢 | 評価 |
| --- | --- |
| Go BFF を Cloud Run に置く | 上記のとおり初期構築が重く、web との結合に独自ドメインが必要。却下 |
| Go BFF を PaaS（Render 等）に置く | 構築はブラウザで完結するが、東京リージョンがなく無料枠はスリープする。独自ドメイン（または web からのプロキシ設定）が必要な点は変わらない。却下 |
| Go BFF を Vercel Functions（Go ランタイム）に置く | web と同じ基盤に載るが、別プロジェクトになるためドメインは分かれる。Gin をラップする構成も必要。却下 |
| **Next.js が BFF を兼ねる（採用）** | デプロイは既存の Vercel のみ。画面と認証が同一オリジンになり、クッキーの問題が生じない。Supabase 公式の `@supabase/ssr` で認証が完結する |

## 決定

**ganana-web の Next.js が BFF の役割（認証・セッション管理）を担う。** Go の BFF（本リポジトリ）は保留とし、デプロイしない。

| 項目 | 方針 |
| --- | --- |
| 認証基盤 | Supabase Auth（Google ログイン）。[ADR 0001](./0001-authentication-provider.md) の採用判断は変更しない |
| 実装 | `@supabase/ssr` をサーバー側でのみ使う（Route Handler: `/auth/login`・`/auth/callback`・`/auth/logout`、Proxy: セッションの検証・更新） |
| セッション | Supabase のアクセストークン / リフレッシュトークンを `HttpOnly` / `Secure` / `SameSite=Lax` のクッキーに保存する |
| デプロイ | Vercel（web と同一）。環境変数 `SUPABASE_URL` / `SUPABASE_ANON_KEY` を Vercel に設定する |
| Supabase の設定 | 引き続き本リポジトリの `supabase/` で管理し、GitHub Actions で反映する |

### ADR 0002 からの変更点

| | ADR 0002（Go BFF） | 本 ADR（Next.js） |
| --- | --- | --- |
| セッションの形式 | トークンを AES-256-GCM で暗号化した BFF 独自のクッキー | Supabase のトークンをそのまま `HttpOnly` クッキーに保存 |
| ブラウザからの読み取り | 不可（暗号化 + HttpOnly） | 不可（HttpOnly） |
| 独自の暗号鍵 | 必要（`GANANA_SESSION_KEY` の配布・ローテーション） | 不要 |
| 同一ドメインの前提 | 必要（BFF と web が別ホスト） | 不要（同一オリジン） |
| 即時失効 | 不可（封緘クッキーの期限まで有効） | アクセストークンの寿命（既定 1 時間）までは有効。リフレッシュはログアウトで断てる |

### iOS について

[ADR 0001](./0001-authentication-provider.md) の「iOS アプリは BFF を経由してログインする」という前提は見直す。iOS は Supabase の公式 Swift SDK で直接ログインする形を第一候補とし、iOS 向けの集約 API が必要になった時点で改めて設計する。

## 影響

### 利点

- デプロイ・運用の対象が Vercel のみになる。GCP の構築や独自ドメインが不要
- 独自の暗号鍵を管理しなくてよい
- 認証の実装が Supabase 公式のライブラリに沿い、自前の暗号・PKCE 実装を持たない

### 欠点・留意点

- 本リポジトリの Go の認証実装は使われなくなる（コードは残し、再開時の参考にする）
- クッキーには暗号化されていない Supabase のトークンが入る。HttpOnly のためブラウザの JavaScript からは読めないが、端末上のクッキーストアを直接読まれた場合は露出する（ADR 0002 の封緘方式より一段弱い）
- Next.js（Vercel）に認証が結合する。web 以外のクライアントが同じ API を使う場合は別途検討が必要

## 未決事項 / フォローアップ

- iOS の認証方式（Supabase Swift SDK による直接ログインを第一候補）
- 集約 API・重いドメインロジックが必要になった場合の API サーバーの配置（その時点で Go BFF の再開を含めて検討する）
- Supabase プロジェクトの環境分離（開発 / 本番）— ADR 0001 / 0002 から継続
