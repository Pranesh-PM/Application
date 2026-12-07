# Photo Selection App (hybrid)
Originals stay on your PC. Previews + data live in Supabase (free). Front end runs on GitHub Pages.

## 1. Supabase
1. Create a free project. Run `supabase/schema.sql` in SQL Editor.
2. Authentication > Users > Add user (your admin email/password).
3. Authentication > Sign In / Providers: turn OFF "Allow new users to sign up" (otherwise anyone could become admin).
4. Project Settings > API: copy the Project URL and the anon public key into `config.js`.

## 2. Local server (your PC, Node 20+)
    cd server && npm install
    copy .env.example to .env and fill it
    npm start
Make it reachable: `cloudflared tunnel --url http://localhost:3000` and put the https URL into `server` in `config.js`
(quick tunnels change each run; use a named Cloudflare tunnel for a fixed URL). Set ALLOWED_ORIGIN in .env to your GitHub Pages origin.

## 3. GitHub Pages
Push the repo, then Settings > Pages > deploy from branch (root).
Admin: `https://<you>.github.io/<repo>/admin.html`  — share links look like `index.html?t=TOKEN`.

## Notes
- Previews and likes work even when your PC is off; uploads and downloads need the local server running.
- Limits, passwords and the download toggle are enforced in the database/server, not only in the browser.
- Back up `server/originals/`.
