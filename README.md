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

Stamp codes are single-use: in database mode a unique constraint stops a
code being redeemed twice or by two passports.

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

## Database setup (Supabase, free) — needed for real stamps

Until this is done, `passport.html` runs in localStorage mode: stamps are
saved on the customer's own phone only (works today, but stamps are lost if
they change phone, and Ali cannot verify them). Database mode fixes both.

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

   alter table public.stamps enable row level security;

   -- anyone may read stamps (passport IDs are unguessable enough for this use)
   create policy "read stamps" on public.stamps
     for select using (true);

   -- anyone may redeem a stamp code; the unique constraint makes it one-time
   create policy "redeem stamp" on public.stamps
     for insert with check (true);
   ```

   No update/delete policies: rows cannot be changed or removed from the
   public page.
3. Go to **Project Settings → API** and copy:
   - **Project URL** → `SUPABASE_URL` in `passport.html`
   - **anon public** key → `SUPABASE_ANON_KEY` in `passport.html`

   The anon key is designed to be published in web pages; the policies
   above are what protect the data. Never put the `service_role` key in
   the page.
4. Paste both values into the `CONFIG` block at the top of the script in
   `passport.html`, commit, and GitHub Pages redeploys automatically.
5. Verify a gift code: Supabase → Table Editor → `stamps` → filter
   `passport_id` = the customer's ID; 7 rows = genuine.

Known limit: anyone who guesses a valid unused stamp code could redeem it,
so stamp codes should be long/random (e.g. `ORD-1042-K7QX`), not sequential.
A stricter setup (codes pre-issued in a table, redeemed via a database
function) can be added later if abuse ever appears.

## Still to decide / later

- Bio link page and landmark story pages will live in this same repo.
- WhatsApp order number for a WhatsApp button (not yet provided).
