# Gossip for Vivibra

Private analytics dashboard for Vivibra, served at https://gossip.vivibra.app (gossip.vivibra.xyz until Dec 2026) from GitHub Pages.

- One static page, `index.html`, no build step.
- Numbers come from the `gossip` Supabase Edge Function (`/functions/v1/gossip/stats`), which checks the signed-in user's email against the `GOSSIP_ALLOWED_EMAILS` secret. The page itself holds no data.
- Sign-in: Google or an email link, through Vivibra's own Supabase Auth.
- The Supabase URL and anon key in the page are public by design. No secrets belong in this repo.
- `?demo` renders sample numbers for design review.
