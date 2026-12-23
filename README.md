# multabilities.org

Hugo static site for MultAbilities, deployed as an assets-only Cloudflare
Worker named `multabilities-org`. Approved page text: Dec 20, 2026.

Build: `hugo` (Hugo extended 0.173.0, matching lanie.work; pinned in
`mise.toml` for local work and via the `HUGO_VERSION` build variable in
Cloudflare Workers Builds). Output: `public/`.

Test site: https://multabilities-org.laniegcarmelo.workers.dev
The multabilities.org domain is not pointed here yet.

Logo resized to 256px (header) and 64px (favicon) from figure v3.

## Cloudflare Workers Builds settings

Connect this repository in the Cloudflare dashboard (Workers & Pages →
`multabilities-org` → Settings → Builds → Connect) with exactly:

- Repository: `RareBird15/multabilities.org`
- Branch: `main`
- Build command: `hugo`
- Deploy command: `npx wrangler deploy`
- Preview command: `npx wrangler preview`
- Path: `/`
- Build variable: `HUGO_VERSION=0.173.0`

Note: last time (lanie.work, Dec 19, 2026) the API could not finish the
Workers Builds configuration because build-token creation required a
Cloudflare API token secret; Lanie completed the connection in the
dashboard. Expect the same here.

Workers Builds connected Dec 20, 2026. Pushes to main deploy automatically.
