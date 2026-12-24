# codyni123.github.io

Personal portfolio of **Cody Ni**, a product marketing manager who ships apps.

Live at **https://codyni123.github.io**

## Stack

Hand-written static HTML/CSS with a sprinkle of vanilla JS. No framework, no build step.
GitHub Pages serves the repo root directly.

- `index.html`: home (intro, four project tiles, how they get made, earlier jobs)
- `ipose.html` / `cardful.html` / `liars-dice.html` / `red-10.html`: project case studies
- `404.html`: the page for a wrong address
- `about.html` / `contact.html` / `resume.html` (experience summary)
- `css/style.css`: the whole design system
- `js/main.js`: headline entrance, scroll reveals, header edge, copy button
- `assets/`: portrait (`photo.jpg`), app icons, favicon, share image (`og.png`)
- `assets/shots/`: raw app screens (600px wide WebP) shown inside CSS phone frames

## The apps and their sites

Each project links to its App Store page and to its own marketing site. The sites live in
their own repos; this portfolio only links out.

| App | App Store | Site |
| --- | --- | --- |
| ipose | `apps.apple.com/app/id6818018078` | https://codyni123.github.io/ipose-site/ (repo `ipose-site`) |
| Red 10 | `apps.apple.com/app/id6762503277` | https://red10.web.app/ (Firebase Hosting, `Red 10/firebase/hosting`) |
| Liar's Dice | `apps.apple.com/app/id6767948698` | https://codyni123.github.io/liars-dice-site/ (repo `liars-dice-site`) |
| Cardful | `apps.apple.com/us/app/cardful-credit-card-rewards/id6776520049` | https://getcardful.pages.dev/ (Cloudflare Pages, `cardful/docs`) |

## The numbers on the site

The result line under each home tile and the `.facts` row on each case page show outcomes, not build stats. Cody deliberately uses floors and
rounded-up estimates so the figures stay true as the apps grow and rarely need editing.

| Figure | Where it shows | Basis (checked 2026-09-09) |
| --- | --- | --- |
| 1,000+ Red 10 games played | home, Red 10 | Firestore `users` collection, sum of `gamesPlayed` across signed-in accounts, was 601 across 24 accounts. Signed-out local play is not recorded, so the true number is higher. Rounded up to 1,000+ per Cody so it does not need frequent updates. |
| 1,000+ Liar's Dice downloads | home, Liar's Dice | App Store Connect units, Cody's estimate. |
| 3,000+ Liar's Dice games played | Liar's Dice | Estimate. The app has no analytics by design, so this is 1,000+ downloads times a conservative three games per install (every install opens with a guided game, and review prompts fire at 5, 10, and 20 games). Adjust if it ever feels off. |
| $7,100+ credits tracked in Cardful | home, Cardful | Supabase: annualized `benefit_catalog.value_cents` for every active `user_card`, $7,128. Users had also logged $1,547 of credits as used. A floor. |
| 85 cards, 200+ credits catalogued | Cardful | Supabase `card_catalog` (85 active) and `benefit_catalog` (201 rows). |
| 31 languages | home, Liar's Dice | Localizations in the app itself. |
| 5.0 rating | Red 10, Liar's Dice, Cardful | Public App Store pages (checked 2026-12-22): Red 10 (3 ratings), Liar's Dice (10), Cardful (1). ipose has no ratings yet, so it shows none and nothing on the site says "all apps rated 5.0". |

## Search and analytics

- **Google Search Console:** `https://codyni123.github.io/` is a URL-prefix property, verified by
  the `google-site-verification` meta tag in `index.html` (keep it; removing it drops verification).
  The three app sites are separate properties in the same Google account. The Liar's Dice site is
  also covered by this property because it lives under the same origin.
- **`robots.txt` and `sitemap.xml`** live at the repo root. Crawlers only read robots.txt at the
  origin root, so this file also governs `/liars-dice-site/` and `/ipose-site/` and lists all three sitemaps. Add any new
  page to `sitemap.xml` (the sitemap has no `lastmod` on purpose; a stale date is worse than none).
- **`llms.txt`** lists the four apps for AI assistants. **`6aca7462c36e0ec0375117e6aea916be.txt`** is the IndexNow key;
  at the root it covers every site under this origin.
- **Google Analytics 4:** property "Cody Ni Portfolio", web stream `G-BJH40EXPVB`, same Google
  account. The gtag snippet sits in the `<head>` of every page; copy it into any new page.
  Enhanced measurement is on, so outbound clicks (App Store, app sites, LinkedIn) are tracked
  as events without extra code.
- Every page carries a canonical URL, description, Open Graph and Twitter card tags, and a
  `robots` meta. `index.html` has Person + WebSite JSON-LD, `about.html` a ProfilePage.

## Editing notes

- **Copy style:** no em dashes. Use a period, a comma, or a colon instead. En dashes appear
  only in year ranges on the Experience page. No italics anywhere.
- **Swap the photo:** the portrait is `assets/photo.jpg` (currently an 800x1023 JPEG, ~74 KB),
  referenced from the `<div class="portrait">` block in `index.html` and `about.html` and from
  the Person JSON-LD `image` in both. Replace the file and keep the name; no markup changes.
  Both slots crop with `object-fit: cover` (4:5, square on phones for home), so a portrait source
  near 4:5 with the face centered works best. This is how the current file was made (Pillow,
  800px wide, progressive JPEG, color profile kept):

  ```bash
  python3 - <<'EOF'
  from PIL import Image
  im = Image.open("new.webp")  # the new photo, any format Pillow reads
  icc = im.info.get("icc_profile")
  im = im.convert("RGB")
  im = im.resize((800, round(im.height * 800 / im.width)), Image.LANCZOS)
  im.save("assets/photo.jpg", quality=86, optimize=True, progressive=True, icc_profile=icc)
  EOF
  ```

  The OG image (`assets/og.png`) has no photo in it, so it never needs redoing.
  GitHub Pages caches assets for 10 minutes, so hard-refresh to see a swap right after deploy.
- **Add a project:** copy one of the case-study pages, draw a poster in `index.html` (`.poster--name`), add its `.stage--name` and `.w-name` colours in `css/style.css`, add the
  site link to every footer, wire the "Next project" links so the cycle stays closed, and add
  the new URL to `sitemap.xml`.

The site deliberately hosts no résumé file. The experience page is a summary only.

**Project order** (home tiles, next-project links, footers): Cardful, Liar's Dice, ipose, Red 10.
Cardful and Red 10 get the wide posters (`.project--wide`, 7 of 12 columns), the other two 5 of 12.

**Voice:** plain first person, like Cody talks. Say what an app does and "from idea to launch";
avoid lines that claim credit ("I made the calls") or list small tasks as wins.

**Before pushing a layout change**, check widths between phone and desktop too, especially 700 to
1000px. The project tiles switch layout at 960px and 720px.

Design (December 2026): a quiet white gallery in one font, San Francisco (the system stack, nothing
loaded), which the apps and all their sites share. Each app is a poster in its own site's colours and
art: Cardful's wallet, Mochi at the dice table, ipose's viewfinder, Red 10's cards. The posters
are HTML and CSS sized in container units (`cqw`); the images are in `assets/posters/`. Each project
page opens in that same world, header included (`body.w-name`). Sections fade in without sliding, and hover
moves start only when the mouse moves (`.hot`, set in `js/main.js`), so scrolling never sets them off.
Motion is one small move per poster on
hover, and ipose's camera drops to the right height once. All off under reduced motion.
The posters use each site's exact colors (the variables at the top of `css/style.css`), so when an app
site's color changes, change it here and redo `assets/og.png`, a screenshot of the same posters. The
turquoise strip under the wall links to waitly
until it launches.
