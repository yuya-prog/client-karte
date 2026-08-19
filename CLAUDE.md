# クライアントカルテ

パーソナルトレーナー向けの顧客管理Webサイト。自分専用ツールとして開発する(他トレーナーへのSaaS提供は想定しない)。

詳細な仕様は [docs/](./docs/README.md) を参照。このファイルには全体像・方針のみを記載する。

## 想定利用シーン

- PC・スマホ両方からアクセス
- 利用者は自分一人(マルチテナント対応は不要)

## 技術スタック

- **フロントエンド**: Next.js (App Router) + TypeScript + Tailwind CSS(UIコンポーネントは外部ライブラリを使わず自作)
- **バリデーション**: zod(Server Actionsの入力スキーマ定義に使用)
- **バックエンド / DB / ストレージ**: Supabase (PostgreSQL, Auth, Storage)
  - Server Components / Server Actions から `@supabase/ssr` 経由で直接データ取得・更新する方針
  - 個別のAPIエンドポイントは基本的に作らない
  - テーブル定義は Supabase CLI の migration ファイル(`supabase/migrations/`)でバージョン管理する
- **認証**: Supabase Auth(メール + パスワード、シングルユーザー)
  - サインアップ画面は作らず、Supabase管理画面で自分のアカウントを1つ手動作成する
  - 未ログイン時は `middleware.ts` で保護対象ページへのアクセスを防ぎログイン画面へリダイレクトする
- **RLS(Row Level Security)**: シングルユーザー運用のため、`auth.role() = 'authenticated'` であれば全レコードにアクセス可というシンプルなポリシーを各テーブルに設定する
- **ホスティング**: Vercel

## MVPスコープ(最初に作る機能)

1. **認証**: 自分専用ログイン(Supabase Auth)
2. **顧客管理**: 顧客一覧・登録・編集・削除
   - 基本項目: 氏名、連絡先、契約開始日
3. **顧客詳細ページ**: 該当顧客のセッション記録一覧を時系列で表示
4. **セッション記録の追加**: 日付・メモを記録

## MVPスコープ外(後回し)

- 姿勢評価写真のアップロード・閲覧(Before/After比較)
- 体組成推移のグラフ化
- レポートのPDF出力
- リマインダー通知

## データモデル

### clients(顧客)

| カラム | 型 | 必須/任意 | 備考 |
|---|---|---|---|
| id | uuid (PK) | 必須 | |
| last_name | text | 必須 | 姓 |
| first_name | text | 必須 | 名 |
| phone | text | 任意 | 電話番号 |
| email | text | 任意 | メールアドレス |
| line_contact | text | 任意 | LINE ID/URL |
| contract_start_date | date | 必須 | 契約開始日 |
| deleted_at | timestamptz | 任意(null許容) | 論理削除フラグ。null=有効 |
| created_at | timestamptz | 必須 | default now() |
| updated_at | timestamptz | 必須 | default now()、更新時に自動更新 |

### sessions(セッション記録)

| カラム | 型 | 必須/任意 | 備考 |
|---|---|---|---|
| id | uuid (PK) | 必須 | |
| client_id | uuid (FK → clients.id) | 必須 | |
| session_date | date | 必須 | セッション実施日 |
| memo | text | 任意 | 自由記述(種目・重量などの構造化はMVPスコープ外) |
| deleted_at | timestamptz | 任意(null許容) | 論理削除フラグ |
| created_at | timestamptz | 必須 | default now() |
| updated_at | timestamptz | 必須 | default now()、更新時に自動更新 |

### 削除方針

- 顧客・セッション記録ともに**論理削除**(`deleted_at` に削除日時をセット)。物理削除は行わない(誤操作からのデータ保護を優先)。
- 一覧・詳細取得のクエリは常に `deleted_at IS NULL` で絞り込む。

## ページ構成(URL設計)

標準的なCRUD構成とする。

| URL | 内容 |
|---|---|
| `/login` | ログイン(Supabase Auth) |
| `/clients` | 顧客一覧 |
| `/clients/new` | 顧客新規登録 |
| `/clients/[id]` | 顧客詳細(セッション記録一覧を時系列表示 + セッション追加フォーム) |
| `/clients/[id]/edit` | 顧客編集 |

セッション記録自体の編集・削除UIは `/clients/[id]` 詳細ページ内で完結させる(別ページは設けない)。

## 詳細仕様

データモデル・画面仕様・認証/RLSの詳細は [docs/](./docs/README.md) を参照。

## 開発フロー

- TDDで開発する。ゴールは [docs/テストケース.md](./docs/テストケース.md) 全項目の自動テストPASS。実装順序・セットアップ手順は [docs/実装プラン.md](./docs/実装プラン.md) を参照。
- 実装作業はファイル変更のたびに溜め込まず、**きりの良い区切りでこまめにコミットする**。区切りの目安:
  - セットアップ完了時(依存パッケージ追加、config類の追加)
  - migrationファイルの追加・適用確認ができた時
  - 1つのテストケースをRED→GREENにできた時
  - 1画面・1コンポーネントの動作確認ができた時
- GitHubリモートリポジトリ(`origin`)にpushする運用とする。
