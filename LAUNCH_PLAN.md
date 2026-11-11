# BRFC Bot website: launch plan

The site is in `BRFC_Website_Final_Lowercase/`. It has three pages (`index.html`, `tos.html`, `privacy.html`) and a logo. The privacy policy is in good shape. The home page and Terms of Service are still placeholders, and nothing is set up for hosting yet.

## 1. Must fix before launch

| # | Item | Why |
|---|------|-----|
| 1 | **Rewrite `tos.html`** | It has only 3 bullets, and one of them ("We do not collect or share personal information outside of what Discord provides to bots") contradicts the privacy policy, which lists Railway, Google Gemini, stored emails and OAuth tokens. It should cover eligibility (Discord's 13+ minimum age), acceptable use (no abusing commands, the AI assistant or the coin economy), staff moderation and bans, coins and raffles having no real-world value, the AI assistant's replies possibly being wrong, the "as-is" and liability wording, termination, changes to the terms, contact through a Discord ticket, and a "Last updated" date. |
| 2 | **Add a "not affiliated with EA" disclaimer** | The league is built around EA FC Pro Clubs and the bot calls EA's Clubs API. Add a line to the ToS and the footer saying the bot is not endorsed by EA or Discord. |
| 3 | **Add the viewport meta tag to `index.html` and `tos.html`** | Without `<meta name="viewport" ...>` those pages render zoomed out on phones. Only `privacy.html` has it. |
| 4 | **Make footers and navigation consistent** | `index` and `tos` say © 2025 while `privacy` says © 2026. `tos.html` has no link back home. Every page should have the same footer: Home · Terms · Privacy · Discord. |
| 5 | **Fix the privacy-policy gap on images** | The "Where your data is held" section says images for result/lineup scanning go to Gemini, but the "What we store" table and the "Message content" list never mention image scanning. Add a row and a bullet saying what is sent and whether it is kept. |
| 6 | **Use a higher-resolution logo** | `brfc_logo.png` is 64×64 but is shown at 80px, so it looks blurry, especially on high-DPI screens. Export it at 256×256 or more (or as an SVG). |
| 7 | **Set up hosting** | Choose a host (GitHub Pages is free and fits a static site). Either move the site to the repo root or `/docs`, or set up a Pages workflow for this folder. Add a custom domain and `CNAME` if you have one, and turn on HTTPS. |
| 8 | **Add the URLs to the Discord Developer Portal** | Once the site is live, put the ToS and Privacy URLs in the bot's General Information page. |
| 9 | **Check the Discord invite never expires** | `discord.gg/bw8jpqzHxd` must be set to "never expire" and unlimited uses, or the main button will break. |

## 2. Should add (polish and professionalism)

- **A real home page.** Right now it is a single sentence. Add a short hero section, a feature grid (team registration and roles, tournaments, coins and raffles, AI assistant, result/lineup scanning, moderation), a "How to join the league" section, and a link to the staff dashboard login.
- **A commands and help page** listing the `!` commands and what each one does. This cuts down on "how do I..." tickets.
- **Head metadata on every page:** `<meta name="description">`, Open Graph and Twitter tags (so a shared link shows a preview card in Discord), a favicon and `apple-touch-icon`, and `theme-color` set to the gold.
- **One shared `style.css`.** The same CSS block is copied into all three pages, so it will drift. Pull it into one file.
- **Accessibility.** Wrap the fade and float animations in `@media (prefers-reduced-motion: no-preference)`, add `max-width` and `<main>` to `index` and `tos` (only `privacy` has them), and add visible focus styles on links and buttons.
- **A `404.html` page** in the same style with a link home.

## 3. Nice to have, after launch

- Pages that show live league standings or a tournament bracket, using data from the bot's API.
- A FAQ section.
- `robots.txt` and `sitemap.xml`. These are only useful if you want the site found through search.
- A changelog or "what's new" page.
- Analytics. If you add any, you **must** update the privacy policy first. A cookieless option such as Plausible or Cloudflare Web Analytics keeps that simple.

## Suggested order

1. Items 1–5: content and code fixes (about an hour of work).
2. Item 6: logo export.
3. The shared CSS, metadata, a fuller home page and a 404 page.
4. Items 7–9: deploy, then wire up the Discord portal and invite.
5. Do a final pass on a phone and a desktop, check every link, then launch.
