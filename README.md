# Engage Africa — setup
Static site: deploy the folder to Netlify / Vercel / GitHub Pages (HTTPS required for PWA).
## Supabase
Run in SQL editor, then set SUPABASE_URL + anon key in the CONFIG block inside each HTML file (search "CONFIG") (never the service-role key):
```sql
create table enquiries(id uuid default gen_random_uuid() primary key,created_at timestamptz default now(),data jsonb not null);
create table applications(like enquiries including all);
alter table enquiries enable row level security; alter table applications enable row level security;
create policy "anon insert" on enquiries for insert to anon with check (true);
create policy "anon insert" on applications for insert to anon with check (true);
```
No select policy = the public cannot read submissions; view them in the dashboard. Bump `V` in `sw.js` on each release.
## Needs official info
Phone, email, WhatsApp number, address, social links, logo approval, founder/leadership details, photography.
## Not yet built
Replace YOUR-DOMAIN in sitemap.xml and robots.txt. Still missing: CV upload, structured data. Images: assets/images (Unsplash).
Forms now open WhatsApp (233554196068) with the details pre-filled. Supabase is optional and unused. Update the number/email in the CONFIG block of each page (search "CONFIG").
PWA files (manifest, service worker, offline page) are parked in pwa-later/ and are not linked. Home loader plays once per browser session.
