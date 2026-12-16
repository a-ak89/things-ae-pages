# things.ae pages

Static pages for things.ae, hosted free on GitHub Pages.

| File | What it is | Live URL after deploy |
|---|---|---|
| `index.html` | NFC thank-you card page (black & gold, Arabic RTL, follow button) | `https://a-ak89.github.io/things-ae-pages/` |
| `passport.html` | Collector Passport (جواز الجامع): 7 stamps, 20% off after the 7th | `https://a-ak89.github.io/things-ae-pages/passport.html` |

## How the Collector Passport works

Rules (settled by Ali, 2026-12-16): one stamp per purchase, any piece, no
minimum order value. After 7 stamps the customer gets a 20% discount code
for the next order.

1. Every order ships with an NFC card or QR code carrying a one-time stamp
   code, e.g. `passport.html?stamp=ORD-1042` (first purchase) — the page
   creates the customer's passport ID and stamps it.
2. The customer's personal passport link is `passport.html?id=XXXXXX`.
   That link is their passport; no account or password.
3. Later orders carry new stamp codes; tapping opens
   `passport.html?id=XXXXXX&stamp=ORD-1077` (or just `?stamp=...` on the
   same phone — the page remembers the ID) and adds the next stamp.
4. At 7 stamps the page shows the gift code `THINGS20-XXXXXX`. The customer
   sends it to Ali on WhatsApp/Instagram DM; Ali verifies it against the
   database (7 stamp rows for that passport ID) before applying the discount.

Stamp codes must be **pre-issued by Ali** in the private `stamp_codes`
table (SQL below generates a batch). In database mode the page cannot
insert stamps directly; it calls the `redeem_stamp` function, which
accepts only a pre-issued, unused code and marks it used exactly once.
An invented `?stamp=XYZ` link is rejected — without this, anyone could
open seven made-up links and claim the 20% code without buying.

## Deploy to GitHub Pages

1. Create a **public** repository named `things-ae-pages` on GitHub
   (account `a-ak89`).
2. Grant Muse access to it (GitHub App installation → select the repo),
   or push these files manually:
   `index.html`, `passport.html`, `README.md` at the repo root, branch `main`.
3. Repo → Settings → Pages → Source: **Deploy from a branch**,
   Branch: `main`, Folder: `/ (root)` → Save.
4. After a minute the site is live at
   `https://a-ak89.github.io/things-ae-pages/`.
5. Write the NFC thank-you cards with that URL. Keep the old Netlify URL
   alive for any cards already written with it.
6. Test one card end to end before writing the rest. Do not lock cards
   irreversibly.

## Database setup (Supabase, free) — required before giving the passport to customers

Until this is done, `passport.html` runs in localStorage trial mode:
stamps are saved on the customer's own phone only, Ali cannot verify
them, and anyone can fake them. The page shows a trial-mode notice in
that state. Do not write customer stamp cards until database mode is on.

1. Create a free project at https://supabase.com (any name, e.g.
   `things-ae-passport`). Wait for it to finish provisioning.
2. Open **SQL Editor**, paste and run:

   ```sql
   create table public.stamps (
     id bigint generated always as identity primary key,
     passport_id text not null,
     stamp_code text not null unique,
     created_at timestamptz not null default now()
   );

   -- private list of codes Ali issues; no public access at all
   create table public.stamp_codes (
     code text primary key,
     created_at timestamptz not null default now(),
     redeemed_at timestamptz,
     passport_id text
   );

   alter table public.stamps enable row level security;
   alter table public.stamp_codes enable row level security;

   -- anyone may read stamps for a passport ID they hold
   create policy "read stamps" on public.stamps
     for select using (true);
   -- deliberately NO insert/update/delete policies on either table:
   -- the only way in is the function below

   create or replace function public.redeem_stamp(p_passport_id text, p_code text)
   returns text
   language plpgsql
   security definer
   set search_path = public
   as $$
   declare
     v_count int;
     v_code text := upper(trim(p_code));
   begin
     select count(*) into v_count from public.stamps
       where passport_id = p_passport_id;
     if v_count >= 7 then
       return 'full';
     end if;

     update public.stamp_codes
        set redeemed_at = now(), passport_id = p_passport_id
      where code = v_code and redeemed_at is null;
     if not found then
       if exists (select 1 from public.stamp_codes where code = v_code) then
         return 'used';
       end if;
       return 'invalid';
     end if;

     insert into public.stamps (passport_id, stamp_code)
     values (p_passport_id, v_code);
     return 'ok';
   end;
   $$;

   grant execute on function public.redeem_stamp(text, text) to anon;
   ```

3. Issue a batch of stamp codes (run in SQL Editor whenever Ali needs
   more; it prints the new codes to write on NFC cards / QR links as
   `passport.html?stamp=CODE`):

   ```sql
   insert into public.stamp_codes (code)
   select 'TH-' || upper(substr(md5(random()::text || clock_timestamp()::text), 1, 10))
   from generate_series(1, 100)
   on conflict do nothing
   returning code;
   ```

   One code per order, never reuse a code, and keep unused codes
   private — whoever holds a code can redeem its stamp.
4. Go to **Project Settings → API** and copy:
   - **Project URL** → `SUPABASE_URL` in `passport.html`
   - **anon public** key → `SUPABASE_ANON_KEY` in `passport.html`

   The anon key is designed to be published in web pages; the policies
   and function above are what protect the data. Never put the
   `service_role` key in the page.
5. Paste both values into the `CONFIG` block at the top of the script in
   `passport.html`, commit, and GitHub Pages redeploys automatically.
6. Verify a gift code: Supabase → Table Editor → `stamps` → filter
   `passport_id` = the customer's ID; 7 rows = genuine. The 20% code is
   one-time: note it as used when applying it so it is not reused on a
   later order.

## Still to decide / later

- Bio link page and landmark story pages will live in this same repo.
- WhatsApp order number for a WhatsApp button (not yet provided).
