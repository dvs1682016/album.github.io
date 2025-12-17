☁️ 我的雲端相簿 (My Cloud Album)

這是一個基於 React (單一 HTML 檔案) 與 Supabase 構建的輕量級雲端相簿應用程式。

✨ 功能特色

極簡架構：單一 HTML 檔案，無需安裝 Node.js 環境，隨開即用。

瀑布流佈局：使用 Masonry layout 美觀展示照片。

即時上傳：支援照片預覽與上傳。

資料安全：整合 Supabase RLS (Row Level Security) 權限管理。

響應式設計：支援手機與電腦版面，使用 Tailwind CSS。

🚀 如何使用

1. 建立 Supabase 後端

前往 Supabase 建立一個新專案。

進入 SQL Editor，執行以下指令以建立資料表與儲存桶：

```sql
-- 建立資料表
create table public.photos (
id uuid default gen_random_uuid() primary key,
user_id uuid references auth.users not null,
storage_path text not null,
description text,
location text,
created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

-- 啟用 RLS
alter table public.photos enable row level security;

-- 設定存取政策
create policy "使用者可以看到自己的照片" on public.photos for select using ( auth.uid() = user_id );
create policy "使用者可以上傳照片記錄" on public.photos for insert with check ( auth.uid() = user_id );
create policy "使用者可以刪除自己的照片" on public.photos for delete using ( auth.uid() = user_id );

-- 建立儲存桶
insert into storage.buckets (id, name, public) values ('photos', 'photos', true);

-- 設定儲存桶權限
create policy "Public Access" on storage.objects for select to public using ( bucket_id = 'photos' );
create policy "Auth Upload" on storage.objects for insert to authenticated with check ( bucket_id = 'photos' AND (storage.foldername(name))[1] = auth.uid()::text );
create policy "Auth Delete" on storage.objects for delete to authenticated using ( bucket_id = 'photos' AND (storage.foldername(name))[1] = auth.uid()::text );
```

2. 開啟應用程式

打開 index.html (或瀏覽 GitHub Pages 連結)。

輸入您的 Supabase Project URL 與 Anon Key。

註冊/登入帳號即可開始使用。

🛠️ 技術棧

React 18 (CDN)

Tailwind CSS (CDN)

Supabase JS Client

Lucide Icons