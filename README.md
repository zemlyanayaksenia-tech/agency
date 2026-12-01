# Beyond Reach — website

Static site, no build step. EN pages in the root, RU pages in `/ru/`.

## Publish on GitHub Pages
1. Create a repository and upload all files from this archive to its root (keep the `cases/` and `ru/` folders).
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: `beyondreach.agency` (already set in the `CNAME` file). Tick "Enforce HTTPS" once it becomes available.
4. At your domain registrar, add DNS records:
   - `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` for `www`: `<your-github-username>.github.io`

## Still to connect
- Booking: replace `#book` links / form handler with your Calendly link.
- The request form doesn't send data yet (needs Formspree, Tally, a Telegram bot or similar).
