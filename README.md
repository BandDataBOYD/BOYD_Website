# Bring Out Yer Dead — website

Static site for bringoutyerdead.net. Plain HTML, CSS and JavaScript, no build step. Hosted on Cloudflare Pages.

- `index.html` — main page
- `epk/index.html` — hidden press kit (noindex), also reachable at /EPK via `_redirects`
- `css/site.css`, `js/site.js` — shared styles and scripts
- `img/` — photos, logo, stage plot
- Hosted on Cloudflare Pages (project `boyd-website`), auto-deploys from `main`
- Forms post to Cloudflare Pages Functions in `functions/api/`: signups go to the Brevo fan club list, contact messages are emailed via Brevo. Both need the `BREVO_API_KEY` secret set in the Cloudflare project.
- Setlists: `functions/api/setlists.js` pulls the latest setlists from setlist.fm every 6 hours. It needs the `SETLISTFM_API_KEY` secret; without it the page shows the fallback list in `js/site.js`.

## Notes for whoever works on this next
- The full record (accounts, DNS, secrets, Kirk's content decisions) is the "claude/BOYD website.md" doc in the BOYD Management project.
- The setlist.fm secret is currently named `SETLISTFM_API_KEY_2`; the code accepts either name.
- The Watch player uses the full-length-videos playlist (`UULF…`), which skips Shorts. Don't switch back to the all-uploads list (`UU…`).
- Cloudflare's DNS zone also holds the IONOS email and Brevo records. Don't touch them when changing the site.
- A new or changed secret takes effect on the next deploy; push an empty commit to redeploy.
