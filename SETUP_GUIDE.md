# Daily Nest — Mac, iPhone, Auto Cloud Sync & Fitbit (Google Health) Guide

## 1. Put Daily Nest on Your Mac & iPhone (Free, 2 Minutes)

Host this `daily-nest` folder on any free static host so your Mac and iPhone open the same URL:

- **Netlify Drop (Fastest, zero coding):** Go to `app.netlify.com/drop`, sign in free, and drag-and-drop the `daily-nest` folder.
- **GitHub Pages (Free):** Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to a GitHub repo and enable `Settings → Pages`.

Then install it like a real app:
- **iPhone (Safari):** Open your link → **Share** → **Add to Home Screen**.
- **Mac (Safari):** Open your link → **File → Add to Dock…**

---

## 2. Set Up Instant Automatic Cloud Sync (Supabase — Free!)

1. Sign up free at **supabase.com** and click **New Project** (choose any name, database password, and nearest region).
2. In the left sidebar, click **SQL Editor → New Query**, paste this, and click **Run**:

```sql
create table if not exists daily_nest_sync (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz default now()
);
create table if not exists daily_nest_steps (
  sync_id text not null,
  day text not null,
  steps integer not null,
  updated_at timestamptz default now(),
  primary key (sync_id, day)
);
alter table daily_nest_sync enable row level security;
alter table daily_nest_steps enable row level security;
create policy "sync_rw" on daily_nest_sync for all using (true) with check (true);
create policy "steps_rw" on daily_nest_steps for all using (true) with check (true);
```

3. Go to **Project Settings → API** (or **Data API / API Keys**) and copy:
   - **Project URL** (looks like `https://abcdefgh.supabase.co`)
   - **Publishable / anon public key**
4. Open Daily Nest on your **Mac**, tap **☁️ Cloud Sync → ⚡ Auto Cloud**, paste both values, pick a unique **Private Sync Passphrase / ID** (like `my-nest-9482`), and tap **Save & Connect**.
5. Open Daily Nest on your **iPhone**, enter the exact same 3 fields, and tap **⬇️ Pull Now**. Everything now syncs automatically!

---

## 3. Auto-Sync Your Fitbit Steps (Using Google Health + Apple Health + iPhone Shortcuts!)

In 2026, Google renamed the Fitbit app to **Google Health** and added **free native Apple Health sync** directly on iPhone (while retiring the legacy Fitbit Web API in Oct 2026).

### Step A: Turn on Fitbit → Apple Health sync (1 minute)
1. Pair your Fitbit in the **Google Health** app on iPhone.
2. In Google Health, tap **Connections → Apps and services → Apple Health → Get started**.
3. Turn on **Steps** and tap **Allow**.

### Step B: Auto-send Apple Health steps to Daily Nest (iPhone Shortcuts, 2 minutes)
1. Open Apple's built-in **Shortcuts** app on iPhone → tap **+** (New Shortcut) and name it `Sync Nest Steps`.
2. Add these 4 actions:
   - **Find Health Samples** → Type: `Steps`, Start Date: `is today`
   - **Calculate Statistics** → Operation: `Sum` of `Health Samples`
   - **Format Date** → Date: `Current Date`, Date Format: `Custom`, Format String: `yyyy-MM-dd`
   - **Get Contents of URL**:
     - URL: `https://YOUR-PROJECT.supabase.co/rest/v1/daily_nest_steps`
     - Method: `POST`
     - Headers:
       - `apikey`: *(your Supabase anon/publishable key)*
       - `Authorization`: `Bearer YOUR_SUPABASE_KEY`
       - `Prefer`: `resolution=merge-duplicates`
     - Request Body (`JSON`):
       - `sync_id` (Text): *(your exact Private Sync ID)*
       - `day` (Text): *(Formatted Date)*
       - `steps` (Number): *(Sum)*
3. Go to the **Automation** tab in Shortcuts → **+** → **Time of Day** (e.g., 12:00 PM and 9:30 PM, **Run Immediately**) → pick `Sync Nest Steps`.
4. Whenever you open Daily Nest on Mac or iPhone, it automatically pulls your latest Fitbit step count!
