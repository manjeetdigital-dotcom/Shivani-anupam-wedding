# Wedding site — setup

**Front end:** `index.html` + `assets/` (static; host anywhere). `template.html` + a build step is not required — edit `CFG` at the top of the script in `index.html`.

## Wishes backend (Supabase + Resend) — not yet configured
1. Create a Supabase project. Run `supabase/schema.sql` in the SQL editor.
2. Auth → create an admin user (email + password). Then run: `insert into public.admins values ('<that user id>');`
3. Set function secrets (server-side only):
   `supabase secrets set RESEND_API_KEY=... FROM_EMAIL="Shivani & Anupam <wishes@your-verified-domain>" NOTIFY_TO=shivani.anupam.wishes@gmail.com ALLOWED_ORIGIN=https://your-site.com`
   (`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are provided to functions automatically.)
4. Deploy: `supabase functions deploy submit-wish --no-verify-jwt` and `supabase functions deploy reply-wish`
5. In `index.html` set `CFG.wishes.endpoint` to `https://<project-ref>.supabase.co/functions/v1/submit-wish`
6. In `admin.html` set `C.url` and `C.anon` (the public anon key). Host `admin.html` anywhere; access is enforced by login + Row Level Security.
Note: Resend's test sender only delivers to the Resend account owner; verify a domain to email guests.

## Music
Copy the supplied audio file into `assets/` and set `CFG.music:'assets/<exact-filename>'`. Controls appear only when set.

## Meet the Couple
The locket reveals `CFG.photos[0]` (3:4 portrait works best); the full-screen viewer cycles through every entry in `CFG.photos`. Replace the files in `assets/` or edit the list at the top of the script. If the list is empty a neutral floral frame is shown (no text).

## Music
Soundtrack: `assets/jashn-e-bahaaraa-instrumental.mp3` (Jashn-E-Bahaaraa – Instrumental (Flute), A.R. Rahman — supplied by the owner). It is set in `CFG.music`, starts at ~40% volume with a fade-in after the guest's first tap on the envelope, loops, and is never restarted by scrolling. One small play/pause button (bottom-right) controls it. To change the track, replace the file and the path in `CFG.music`.
Note: the single-file preview build embeds an 80 kbps copy (the page has a 16 MB limit); this zip keeps your original 160 kbps file.
