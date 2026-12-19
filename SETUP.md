# StudyPal setup

## 1. Put the app online (free, 3 minutes)
1. Go to https://app.netlify.com/drop (or use GitHub Pages).
2. Drag the whole folder in: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png.
3. You get a link like https://yourname.netlify.app

## 2. Install it like a real app
- Android (Chrome): open the link, tap the 3 dots, "Add to Home screen" / "Install app".
- iPhone (Safari): Share button, "Add to Home Screen".
- Android APK: go to https://www.pwabuilder.com, paste your link, choose Android, download.
After the first open it works offline.

## 3. Turn on the leaderboard (free Supabase)
1. Make a free project at https://supabase.com
2. Open SQL Editor, paste this and press Run:

```sql
create table leaderboard (
  uid text primary key,
  name text,
  avatar text,
  level int default 1,
  xp_total int default 0 check (xp_total >= 0),
  xp_week int default 0 check (xp_week >= 0),
  week_key text,
  xp_day int default 0 check (xp_day between 0 and 3000),
  day_key text,
  updated_at timestamptz default now()
);
alter table leaderboard enable row level security;
create policy "read all" on leaderboard for select using (true);
create policy "insert" on leaderboard for insert with check (true);
create policy "update" on leaderboard for update using (true) with check (true);
```
3. Project Settings > API: copy the Project URL and the anon public key.
4. In the app: tap your avatar (Profile), paste both, Save.

Note: this is a simple setup for friends and classmates. A determined person could edit scores. For a big public leaderboard, add Supabase Auth later.

## 4. Smart AI chat (optional)
Profile > paste your Claude API key. Without a key, Pal still replies using built-in rules
(plan my day, progress report, quiz, add task). The key stays on your phone only.

## 5. Edit donation text and ads
Open config.js on GitHub (pencil icon), change the bKash/Nagad number and your sponsor ads, then Commit.
Users who tick "I have donated" get an ad-free day. This is honor-based; the app cannot verify payments by itself.

## 6. Smart AI for everyone (optional, no key on phones)
Create a Supabase Edge Function named `ai`, and set a secret ANTHROPIC_KEY with your key:
```ts
Deno.serve(async (req) => {
  const cors = {'Access-Control-Allow-Origin':'*','Access-Control-Allow-Headers':'authorization, x-client-info, apikey, content-type'};
  if (req.method === 'OPTIONS') return new Response('ok', {headers: cors});
  const b = await req.json();
  const r = await fetch('https://api.anthropic.com/v1/messages', {method:'POST',
    headers:{'content-type':'application/json','x-api-key':Deno.env.get('ANTHROPIC_KEY')!,'anthropic-version':'2023-06-01'},
    body: JSON.stringify({model:'claude-sonnet-4-6',max_tokens:1500,system:b.system,messages:b.messages})});
  return new Response(await r.text(), {status:r.status, headers:{...cors,'content-type':'application/json'}});
});
```
Warning: you pay for every message. Add a per-user daily limit before sharing widely.

---
# v3 setup (ranks, seasons, medals, events, friends, Google login)

## A. Database (Supabase > SQL Editor > Run)
```sql
-- profile + leaderboard columns (run even if you already created the table)
alter table leaderboard
  add column if not exists season_key text, add column if not exists xp_season int default 0,
  add column if not exists total_min int default 0, add column if not exists best_streak int default 0,
  add column if not exists tasks_done int default 0, add column if not exists cards_done int default 0,
  add column if not exists badges int default 0, add column if not exists bio text,
  add column if not exists banner text, add column if not exists frame text, add column if not exists title text,
  add column if not exists fav text, add column if not exists showcase text, add column if not exists since text,
  add column if not exists code text unique;

-- one row per user per season (keeps history for Top 100 / Researcher medals)
create table if not exists season_xp (
  uid text, season_key text, name text, avatar text,
  xp int default 0 check (xp between 0 and 100000), bot_uses int default 0,
  updated_at timestamptz default now(), primary key (uid, season_key));
create or replace view season_ranks as
  select *, rank() over (partition by season_key order by xp desc) as pos,
            rank() over (partition by season_key order by bot_uses desc) as bpos from season_xp;
grant select on season_ranks to anon, authenticated;

-- events (you edit these rows each month)
create table if not exists events (id text primary key, title text, descr text,
  starts_at date, ends_at date, tasks jsonb);

-- security: everyone can read, only the signed-in owner can write their own rows
alter table leaderboard enable row level security; alter table season_xp enable row level security; alter table events enable row level security;
drop policy if exists "read all" on leaderboard; drop policy if exists "insert" on leaderboard; drop policy if exists "update" on leaderboard;
create policy lb_read on leaderboard for select using (true);
create policy lb_ins on leaderboard for insert with check (auth.uid()::text = uid);
create policy lb_upd on leaderboard for update using (auth.uid()::text = uid) with check (auth.uid()::text = uid);
create policy sx_read on season_xp for select using (true);
create policy sx_ins on season_xp for insert with check (auth.uid()::text = uid);
create policy sx_upd on season_xp for update using (auth.uid()::text = uid) with check (auth.uid()::text = uid);
create policy ev_read on events for select using (true);
```

## B. Google sign-in
Supabase > Authentication > Providers > Google: enable it (needs a Google Cloud OAuth client; Supabase shows the steps).
Then Authentication > URL Configuration: add your app link (https://yourname.github.io/studypal/) to Redirect URLs.

## C. Monthly event (Supabase > Table Editor > events > Insert row)
id: `2027-01`, title: `January Sprint`, descr: `Study hard this month!`, starts_at / ends_at: dates,
tasks (JSON):
```json
[{"id":"t1","type":"min","target":600,"xp":300,"title":"Study 10 hours"},
 {"id":"t2","type":"tasks","target":20,"xp":250,"title":"Finish 20 tasks"},
 {"id":"t3","type":"pomos","target":15,"xp":200,"title":"15 focus sessions"},
 {"id":"t4","type":"cards","target":100,"xp":150,"title":"Review 100 cards"}]
```
type can be: min, tasks, pomos, cards. Change the row each month; the app picks it up automatically.

## D. Ads: which platform
- Best: Google AdMob inside an Android app (needs the Capacitor build). Set max ad content rating to G or PG, block the Sensitive categories (gambling, dating, sexual, alcohol...), and block unwanted advertisers by URL.
- Until then: only paste links from advertisers YOU choose (your own sponsors, product affiliate links, game install links). Avoid random "smartlink" rotators: you cannot control what they show.

---
# v4 setup (no data reset, Claude AI for everyone, events from Firebase)

## 1. Put your keys in config.js (not in the app screens)
Open config.js on GitHub, fill supabaseUrl, supabaseKey (anon public key), firebaseProject, firebaseKey. Commit.
From now on the app asks every user to sign in with Google first, so progress is saved on your server.
If a user clears their phone data or reinstalls, signing in again brings everything back (XP, streaks, tasks, friend code, trophies, daily limits).
Backup/Restore/Erase buttons were removed.

## 2. SQL (run once, after the v3 SQL)
```sql
alter table leaderboard add column if not exists state jsonb;

-- scores can only go up (blocks resets and tampering)
create or replace function lb_no_decrease() returns trigger language plpgsql as $$
begin
  new.xp_total := greatest(new.xp_total, old.xp_total);
  if new.season_key = old.season_key then new.xp_season := greatest(new.xp_season, old.xp_season); end if;
  new.tasks_done := greatest(new.tasks_done, old.tasks_done);
  new.total_min := greatest(new.total_min, old.total_min);
  new.best_streak := greatest(new.best_streak, old.best_streak);
  return new; end $$;
drop trigger if exists lb_no_decrease on leaderboard;
create trigger lb_no_decrease before update on leaderboard for each row execute function lb_no_decrease();

create or replace function sx_no_decrease() returns trigger language plpgsql as $$
begin new.xp := greatest(new.xp, old.xp); new.bot_uses := greatest(new.bot_uses, old.bot_uses); return new; end $$;
drop trigger if exists sx_no_decrease on season_xp;
create trigger sx_no_decrease before update on season_xp for each row execute function sx_no_decrease();

create table if not exists ai_usage (uid text, day text, n int default 0, primary key (uid, day));
alter table ai_usage enable row level security;   -- no policies: only the Edge Function can use it
```

## 3. Claude AI (your key stays secret on the server)
Never put the Claude API key inside index.html or config.js: anyone could copy it and spend your money.
1. Supabase > Edge Functions > Secrets: add `ANTHROPIC_KEY` = your Claude API key.
2. Supabase > Edge Functions > Create function named `ai`, paste this, Deploy:
```ts
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';
const cors = {'Access-Control-Allow-Origin':'*','Access-Control-Allow-Headers':'authorization, x-client-info, apikey, content-type'};
const LIMIT = 60; // AI messages per user per day
Deno.serve(async (req) => {
  if (req.method === 'OPTIONS') return new Response('ok', {headers: cors});
  const sb = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!);
  const tok = (req.headers.get('Authorization') || '').replace('Bearer ', '');
  const { data: { user } } = await sb.auth.getUser(tok);
  if (!user) return new Response(JSON.stringify({error:'login'}), {status:401, headers:cors});
  const day = new Date().toISOString().slice(0,10);
  const { data: u } = await sb.from('ai_usage').select('n').eq('uid', user.id).eq('day', day).maybeSingle();
  if ((u?.n || 0) >= LIMIT) return new Response(JSON.stringify({error:'limit'}), {status:429, headers:cors});
  await sb.from('ai_usage').upsert({uid:user.id, day, n:(u?.n||0)+1});
  const b = await req.json();
  const r = await fetch('https://api.anthropic.com/v1/messages', {method:'POST',
    headers:{'content-type':'application/json','x-api-key':Deno.env.get('ANTHROPIC_KEY')!,'anthropic-version':'2023-06-01'},
    body: JSON.stringify({model:'claude-sonnet-4-6', max_tokens:1500, system:b.system, messages:b.messages})});
  return new Response(await r.text(), {status:r.status, headers:{...cors,'content-type':'application/json'}});
});
```
Pal then answers any question in Bangla (math, images, PDFs). You pay per message; change LIMIT to control cost.

## 4. Events and tournaments from Firebase
1. Firebase console > Build > Firestore Database > create (production mode).
2. Rules tab: paste and Publish:
```
rules_version = '2';
service cloud.firestore { match /databases/{db}/documents {
  match /events/{id} { allow read: if true; allow write: if false; }
}}
```
3. Data tab: start a collection named `events`. Add a document (any ID) with fields:
   - title (string), descr (string), emoji (string, optional), link (string, optional)
   - kind (string): `event`, `tournament` or `announcement`
   - starts_at (string, 2027-01-01), ends_at (string, 2027-01-31)
   - tasks (array of maps, optional): each map has id (string), type (string: min, tasks, pomos or cards), target (number), xp (number), title (string)
4. Project settings: copy the Project ID and Web API key into config.js.
A new document appears on every user's Tasks page and on Compete > Events within a few minutes. Users claim the XP themselves when a task is complete.
