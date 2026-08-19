# 技術スタック・開発方針

## フロントエンド

- Next.js (App Router) + TypeScript
- スタイリング: Tailwind CSS のみ。shadcn/ui 等の外部UIコンポーネントライブラリは導入せず、必要なコンポーネント(ボタン・フォーム・テーブル・モーダル等)は自作する
- フォームバリデーション: [zod](https://zod.dev/) でスキーマを定義し、Server Action の入力チェックに使う
  - 例: `phone` は数字・ハイフンのみ許容する正規表現、`email` は `z.string().email()` で形式チェック

## バックエンド / データアクセス

- Supabase (PostgreSQL, Auth) を利用
- Server Components / Server Actions から `@supabase/ssr` 経由で直接データ取得・更新する
- Prisma などのORM/ラッパーは導入しない
- 個別のREST APIエンドポイント(`app/api/**`)は基本的に作らない

## DBスキーマ管理

- テーブル定義・トリガー等は Supabase CLI の migration ファイルで管理する
- 配置場所: `supabase/migrations/*.sql`
- ローカル開発は `supabase start` によるローカルSupabase環境を使い、`supabase db push` 等で本番に反映する

## ホスティング / デプロイ

- Vercel にデプロイ
- Supabaseプロジェクトの接続情報(URL・anon key)は環境変数(`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`)で管理し、Vercelの環境変数設定に登録する

## テスト方針

- TDDで開発する。[テストケース.md](./テストケース.md) に定義した全項目のPASSをもって製造完了とする
- **単体・結合テスト**: [Vitest](https://vitest.dev/)
  - zodバリデーションスキーマ、Server Actionのロジック(DBはテスト用Supabaseプロジェクト or モックに対して実行)などを対象とする
- **E2Eテスト**: [Playwright](https://playwright.dev/)
  - ログイン〜顧客CRUD〜セッション記録CRUDまでの一連の画面操作を対象とする
  - RLS(未認証アクセス拒否)の検証もE2Eもしくは結合テストでカバーする
- 型チェック(`tsc`)と ESLint による静的チェックも合わせてセーフティネットとする
