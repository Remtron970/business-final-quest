# Turning on the suggestion board

The suggestion board stores posts in a free Supabase database.

1. Sign up at https://supabase.com and create a new project (any name, free plan).
2. In the project, open **SQL Editor**, paste everything below, and click **Run**.
3. Open **Project Settings → API** (or **Data API**) and copy the **Project URL** and the **anon public** key.
4. Send those two values to Claude (or paste them into `const BOARD={url:"",key:""};` in `index.html`).

```sql
create table comments (
  id bigint generated always as identity primary key,
  created_at timestamptz not null default now(),
  name text not null check (char_length(name) between 1 and 30),
  kind text not null check (kind in ('idea','class','question')),
  class_name text check (class_name is null or char_length(class_name) <= 60),
  message text not null check (char_length(message) between 2 and 400),
  hidden boolean not null default false
);
alter table comments enable row level security;
create policy "anyone can read visible posts" on comments for select to anon using (hidden = false);
create policy "anyone can post" on comments for insert to anon with check (hidden = false);
grant select, insert on public.comments to anon;
grant usage on all sequences in schema public to anon;
```

## Reading and removing posts

Open **Table Editor → comments** in Supabase. You see every post there.
To remove one, delete the row, or tick `hidden` to hide it from the site without deleting it.
Visitors can only read and add posts; they can't edit or delete anything.
