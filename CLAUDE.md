# jedco-air-systems

The JEDCO Air Systems marketing site: static HTML with no build step, served at jedcoairsystems.com.

This repository is public. Never commit secrets, internal hostnames, account IDs, customer data or anyone's email address, and keep commit messages and PR text fit for public reading.

## Commands
- Preview locally: `npx serve -l 3000 .` and open http://localhost:3000 (the line card is at /line-card/).
- No tests, no lint, no build. Check changes by viewing the pages at desktop and phone widths.
- Social preview image: `npm install`, then `node generate-og.js`. It writes `og-image.png` at 1200x630 using Puppeteer. Commit the PNG; `node_modules/` stays ignored.

## Deploy
- Cloudflare serves the site from the repo root on push to `main` (the history shows Cloudflare Pages; there is no deploy config in the repo). Confirm in the Cloudflare dashboard before changing anything about deployment.
- Open PR #1 is a bot-generated Cloudflare Workers config (`wrangler.jsonc`, assets directory `.`). It has been open since April. Merging it switches deploys to Workers and Cloudflare says it will override the build and deploy commands. Do not merge it without the owner's go-ahead.
- Everything in the repo root is publicly served, including `DESIGN-SYSTEM.md`, `generate-og.js` and `package.json`. Do not add files there that should not be public.
- Netlify is no longer used. Netlify Forms appeared in an early commit and was replaced.

## Git
- Changes go through a PR and are squash-merged (PRs #2, #3, #5, #6). Older history also has direct commits to `main` and one merge commit (#4); follow the PR route.

## Gotchas
- `generate-og.js` still hard-codes the old brand red and blue (`#C8272D`, `#1B4F91`), and `og-image.png` was rendered before the brand colors were corrected. Regenerating as-is keeps the old colors. Use the tokens in `DESIGN-SYSTEM.md` (`--red #BB141B`, `--blue #0C4CA3`).
- The contact form posts straight to HubSpot's Forms Submissions API from inline JS in `index.html`. The HubSpot embed script was removed, although `DESIGN-SYSTEM.md` still lists "HubSpot Forms v2" in its tech stack. Test a form change by submitting once and checking the submission landed in HubSpot.
- All CSS and JS are inline in `index.html` and `line-card/index.html`; both pages carry their own copy of the nav, footer, fonts and tag manager snippet, so a shared change needs both.
- The line card lives at `line-card/index.html` for a clean `/line-card/` URL. The old `_redirects` approach was dropped; do not bring it back.
- Logo and asset paths in `line-card/index.html` must be absolute (`/JedTriangleNew.svg`); relative paths broke once.
- `sitemap.xml` lists only the home page. Add `/line-card/` and update `lastmod` when pages change.

## Decisions made outside the code
- No em dashes in site copy. Reason: house style; a commit removed all of them.
- Brand colors were corrected in April 2026; `DESIGN-SYSTEM.md` is the source for tokens and type.
- The separate "black" site variant and its deploy workflow were removed on purpose; do not restore them.
