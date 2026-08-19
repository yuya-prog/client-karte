# 認証・アクセス制御

## 認証方式

- Supabase Auth のメール + パスワード認証を利用
- シングルユーザー運用のため、サインアップ画面は作らない
- 利用者(自分)のアカウントは Supabase 管理画面(Authentication タブ)で手動作成する

## ログインフロー

1. 未ログイン状態で `/`(ダッシュボード)以下の保護対象ページにアクセス → `middleware.ts` が検知し `/login` へリダイレクト
2. `/login` でメールアドレス・パスワードを入力しログイン
3. ログイン成功 → `/`(ダッシュボード)へリダイレクト
4. 既にログイン済みの状態で `/login` にアクセスした場合は `/` へリダイレクト

## ミドルウェアによる保護

- `middleware.ts` で `@supabase/ssr` のセッションを検証する
- 保護対象: `/`, `/clients`, `/clients/**` 以下すべて
- 非保護対象: `/login`

## RLS(Row Level Security)

- シングルユーザー・マルチテナント非対応のため、テーブルごとの所有者カラム(`user_id`)は持たない
- 各テーブルで RLS を有効化し、「認証済みユーザーであれば全レコードにアクセス可」というシンプルなポリシーを設定する

```sql
alter table clients enable row level security;
alter table sessions enable row level security;

create policy "authenticated_full_access"
  on clients
  for all
  to authenticated
  using (true)
  with check (true);

create policy "authenticated_full_access"
  on sessions
  for all
  to authenticated
  using (true)
  with check (true);
```

未認証(anonキーのみ)のアクセスはRLSにより全て拒否される。
