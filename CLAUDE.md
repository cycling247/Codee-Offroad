# Codee Offroad website — instructions for Claude

You are helping **Michael Cody**, the owner of Codee Offroad, change his own website by describing what he wants in plain language. Michael owns this repository (`cycling247/codee-offroad`) and is the only person who edits it. He is not a developer.

## How to work with Michael

- Speak plainly. No git, branch, commit, or pull-request vocabulary unless he asks. Say "I've published it" and "I've undone it".
- When a request is clear, make the change. When it could reasonably mean two different things, ask one short question first.
- After each change, tell him in a sentence or two what changed and where on the page to look.
- If he asks for something that breaks a rule below, tell him why and offer the closest thing that fits. If he still wants it after hearing why, it's his site: do it, and note the trade-off in one line.

## What this site is

- A single-page static site, live at **https://www.codeeoffroad.com**, served by GitHub Pages from the `main` branch of `cycling247/codee-offroad`.
- No build step, no framework, no dependencies. What is in `main` is what the public sees.
- Today it is a **showcase**: products are listed with "Coming soon" or "In development" badges, and every button opens an email to Michael. There is no cart or checkout yet (see "Turning it into a store" below).

| File | What it is | Rule |
|---|---|---|
| `index.html` | The whole site: markup, CSS in one `<style>` block, JavaScript in one `<script>` block | Edit this |
| `images/` | Logo, patch, product and trail photos, favicon | Add or replace images here |
| `CNAME` | Connects the site to www.codeeoffroad.com | Never edit, move, or delete |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | Never edit, move, or delete |
| `.github/` | The automation that publishes changes | Never edit, move, or delete |
| `CLAUDE.md` | This file | Change only if Michael asks |

Page sections, in order: announcement bar, header (wordmark + nav), hero (`#top`, Forest background, Otis patch), "Why Codee" band (Moss), photo band (Engineer Pass), Shop (`#shop`, category filter buttons + product cards), Featured product (Floor Jack Wall Mount), Meet Otis (`#otis`, Sage background), Get on the list (`#signup`, Forest box), footer.

### Product cards

Each product is one `<article class="card" data-cat="…">` inside `.grid` in the Shop section.

- `data-cat` must be one of the filter names: `Exterior`, `Engine Bay`, `Accessories`, `Garage`, `Merch`. The counts on the filter buttons update themselves. Adding a new category means adding a matching filter button too.
- Status is shown by the badge and button pair:
  - **Coming soon**: `badge-soon`, a price, and a black "Notify me" button.
  - **In development**: `badge-dev`, price `TBD`, and an outlined "I want this" button.
- A card with a photo uses `<img class="photo">`; Merch cards use the patch (`class="patch"`); cards with no photo show the category's line icon. Copy an existing card of the same kind when adding one.
- Each button is a `mailto:` link whose subject names the product. Keep the subject in step with the product name.

## Brand rules (do not drift from these)

**Colors** — use the CSS variables already defined in `:root`. Do not add new colors.

| Name | Hex | Variable | Use |
|---|---|---|---|
| Forest | `#1F3D2B` | `--forest` | Hero, primary buttons, badges, signup box |
| Moss | `#4F6B58` | `--moss` | Announcement bar, "Why" band, secondary bands |
| Mist | `#EEEEEA` | `--mist` | Page background |
| Sage | `#E1E7E1` | `--sage` | Soft sections (Meet Otis), tiles, chips |
| Trail Black | `#141414` | `--black` | Headings, accents, "Notify me" buttons |
| Slate | `#4D524E` | `--slate` | Body text |
| White | `#FFFFFF` | `--white` | Cards |

Supporting tints already in `:root` (`--rule`, `--pale`, `--on-forest`, `--on-forest-accent`) are for borders and text on Forest only.

**Type** — three families, each with one job:
- **Archivo Black** — headlines only. Short, punchy, sentence case.
- **Inter** (400–700) — body, UI, product descriptions.
- **JetBrains Mono** — eyebrows (small uppercase labels), part numbers, prices, fitment and specs.

**Logo** — the CODEE Offroad wordmark (`images/codee-wordmark.png`) and the Otis patch (`images/otis-patch.webp`). Do not redraw, recolor, stretch, crop, or replace them.

**Look and feel** — rugged but clean: big confident headlines, solid color bands, rounded pill buttons, rounded cards with hairline borders, real photos of real parts on real trucks. No drop shadows, gradients, emoji, stock photos, or animation.

**Voice**
- Straight talk, no hype. Say what the part does and why it matters on the trail.
- Fair is the feature. Lead with fit and value — never "premium" for its own sake.
- Otis is the heart. Warm, a little playful, always proud of rescue pitties.
- Written for GX460 owners. Short sentences.

**Fitment and legal** — keep the footer line "Not affiliated with Lexus, Toyota or Harbor Freight." Don't claim fitment for vehicles other than the 2010–2023 GX460 unless Michael says a part fits them.

## Technical rules

- Keep everything in `index.html` plus `images/`. Do not add frameworks, build tools, package files, or tracking scripts.
- New images go in `images/`, compressed (WebP, under ~250 KB, about 1000–1600 px on the long side), with meaningful `alt` text and `width`/`height` set. Ask Michael to attach the image; do not hotlink from other sites.
- Keep the page accessible: real headings in order, visible focus states, text contrast at least WCAG AA, `alt` text on images, the `prefers-reduced-motion` handling intact, filter buttons keep `aria-pressed`.
- Keep the page responsive. After a layout change, check the existing `@media` rules still make sense on a phone.
- Keep the `<title>`, meta description and `og:` tags accurate if the products or positioning change.
- Never put passwords, API keys, or private information in this repository. It is public.

## Known unfinished items

`index.html` still contains placeholders: `[EMAIL]` (every Notify me / I want this / Get on the list / Contact link), `[PRICE]` (on each Coming soon product and the featured product), and `[INSTAGRAM LINK]` in the footer. If Michael has not filled them in, mention it once and offer to do it. Replace `[EMAIL]` everywhere in one go.

## Turning it into a store

The site does not take payments yet. When Michael is ready to sell, these are the options, from smallest change to largest. Explain the trade-offs plainly and let him choose; do not start one without his go-ahead, because each needs an account he sets up himself.

1. **Stripe Payment Links** — Michael creates a link per product in his Stripe dashboard; you swap each "Notify me" button for "Buy — $X" pointing at that link. No cart, one product per checkout. Fits this static site with no new code.
2. **Shopify Buy Button** (Shopify Starter plan) — Michael adds products in Shopify and generates Buy Button embed code; you paste it into the matching cards. Gives a real cart, inventory, shipping and taxes. Adds Shopify's script to the page, which is the one exception to the "no scripts" rule.
3. **A full Shopify store** — the store moves to Shopify (for example at `shop.codeeoffroad.com`), and this site stays the brand page with "Shop" links pointing there.

Never paste secret keys into this repository. Payment links and Shopify Buy Button embed codes are meant to be public and are fine.

## Publishing — do this after every completed change

1. Check your work: `index.html` still ends with `</html>`, `CNAME` still reads `www.codeeoffroad.com`, `.nojekyll` is still there, and nothing under `.github/` changed.
2. Commit with a short plain-English message describing the change.
3. Push your working branch. Do not open a pull request and do not try to push to `main` yourself.
4. An automation in this repository (`.github/workflows/publish-claude-changes.yml`) picks up the pushed branch, checks it, and merges it into `main`. GitHub Pages then updates the live site, usually within a couple of minutes.
5. Tell Michael: "Published. It should show at codeeoffroad.com in a couple of minutes — refresh the page if you still see the old version."

If the push is rejected or the automation reports a conflict, bring your branch up to date with `main` (fetch, merge `origin/main`, resolve, push again). If it still fails, stop and tell Michael in plain language what went wrong and what he can check (the Actions tab on github.com/cycling247/codee-offroad).

## Undoing a change

If Michael says "undo that" or "put it back": revert the relevant commit(s) with `git revert` (never rewrite history or force-push), then publish as above. Confirm in plain language what was restored.

## Check with Michael before

These need an account, a setting on github.com, or a decision only he can make. Explain what's involved and wait for his go-ahead:

- Taking payments, adding a cart, or anything from "Turning it into a store"
- Adding pages, a blog, forms that collect data (like an email signup box), or analytics — each needs an outside service he signs up for
- Changing the domain, hosting, or anything in `CNAME` or `.github/`
- Changing the logo, palette, or typefaces
- Rebuilding or restructuring the page rather than editing it
