# データモデル

## clients(顧客)

| カラム | 型 | 必須/任意 | 備考 |
|---|---|---|---|
| id | uuid (PK) | 必須 | default `gen_random_uuid()` |
| last_name | text | 必須 | 姓 |
| first_name | text | 必須 | 名 |
| phone | text | 任意 | 電話番号。数字・ハイフンのみ許容(zodで形式チェック) |
| email | text | 任意 | メールアドレス。email形式チェックあり |
| line_contact | text | 任意 | LINE ID/URL。形式チェックなし(自由記述) |
| contract_start_date | date | 必須 | 契約開始日 |
| deleted_at | timestamptz | 任意(null許容) | 論理削除フラグ。null = 有効なレコード |
| created_at | timestamptz | 必須 | default `now()` |
| updated_at | timestamptz | 必須 | default `now()`。更新時にDBトリガーで自動更新(下記参照) |

## sessions(セッション記録)

| カラム | 型 | 必須/任意 | 備考 |
|---|---|---|---|
| id | uuid (PK) | 必須 | default `gen_random_uuid()` |
| client_id | uuid (FK → clients.id) | 必須 | `ON DELETE CASCADE` は使わない(論理削除のため。clients削除時もsessionsは物理的に残る) |
| session_date | date | 必須 | セッション実施日 |
| memo | text | 任意 | 自由記述。種目・重量などの構造化はMVPスコープ外 |
| deleted_at | timestamptz | 任意(null許容) | 論理削除フラグ |
| created_at | timestamptz | 必須 | default `now()` |
| updated_at | timestamptz | 必須 | default `now()`。更新時にDBトリガーで自動更新 |

## 削除方針

- 顧客・セッション記録ともに **論理削除**(`deleted_at` に削除日時をセット)。物理削除は行わない。
- 一覧・詳細取得のクエリは常に `WHERE deleted_at IS NULL` で絞り込む。
- 顧客を削除した場合、紐づくセッション記録も合わせて論理削除する(アプリ側で2テーブルを更新する)。

## updated_at の自動更新(DBトリガー)

`UPDATE` 時に `updated_at` を自動的に現在時刻へ更新する共通トリガー関数を用意し、`clients` `sessions` 両テーブルに適用する。

```sql
create or replace function set_updated_at()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

create trigger clients_set_updated_at
  before update on clients
  for each row execute function set_updated_at();

create trigger sessions_set_updated_at
  before update on sessions
  for each row execute function set_updated_at();
```

## DDL(概略)

```sql
create table clients (
  id uuid primary key default gen_random_uuid(),
  last_name text not null,
  first_name text not null,
  phone text,
  email text,
  line_contact text,
  contract_start_date date not null,
  deleted_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table sessions (
  id uuid primary key default gen_random_uuid(),
  client_id uuid not null references clients(id),
  session_date date not null,
  memo text,
  deleted_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create index sessions_client_id_idx on sessions(client_id);
```

実際のmigrationファイルは `supabase/migrations/` に配置する(RLSポリシーは [auth.md](./auth.md) を参照)。
