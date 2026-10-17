# byers design — GitHub Pages site

A static one-page site for Byers Design, built to the v1.1 brand guide
(black/navy/teal/white, blush subheads, gold sparing, lowercase teal wordmark).
No build step, no Canva, no monthly fee. Free forever on GitHub Pages.

## What's inside

- `index.html` — the whole site: hero, services, rescue discount note,
  portfolio placeholders, process, about, contact form, footer
- `styles.css` — all styling, mobile-responsive
- `CNAME` — tells GitHub Pages this site lives at kabyers.com

## Deploy it (about 10 minutes)

1. On github.com, create a new public repository. Name it anything,
   e.g. `byers-design-site`.
2. Upload these three files to the repository root (drag and drop on the
   GitHub website works fine, no command line needed).
3. Go to the repo's **Settings > Pages**.
4. Under "Build and deployment", set Source to **Deploy from a branch**,
   Branch to **main**, folder to **/ (root)**. Save.
5. Your site is now live at `https://YOUR-USERNAME.github.io/byers-design-site/`.

## Point kabyers.com at it

The `CNAME` file is already in the package, so GitHub knows the custom
domain. You just need to tell your domain registrar where to send visitors:

1. In your domain's DNS settings, add these four **A records** for `@`
   (the root domain):
   - 185.199.108.153
   - 185.199.109.153
   - 185.199.110.153
   - 185.199.111.153
2. Add a **CNAME record** for `www` pointing to
   `YOUR-USERNAME.github.io` (replace with your actual GitHub username).
3. Back in the repo's **Settings > Pages**, type `kabyers.com` in the
   Custom domain box and save. Turn on **Enforce HTTPS** once it's verified.
4. DNS changes can take a few minutes to a few hours. The old Canva
   suspension doesn't block this; you're just pointing the domain somewhere
   new.

## First contact form submission

The form sends to katie@kabyers.com via FormSubmit. The very first real
submission triggers a one-time activation email. Click the link in it once
and messages come straight through after that.

## Swapping in portfolio work

The Work section has four placeholder tiles. To add a real piece:

1. Drop the image into the repo (e.g. an `images/` folder).
2. In `index.html`, replace a
   `<div class="work-tile"><span>Your project here</span></div>`
   with:
   `<div class="work-tile"><img src="images/your-file.jpg" alt="Project name"></div>`
3. Add this to `styles.css` so images fill the tile:
   `.work-tile img { width: 100%; height: 100%; object-fit: cover; border-radius: 14px; }`

## Editing copy

Everything is plain HTML in `index.html`. Prices, services, and process
steps are all in there with readable labels. Edit the text, commit, and
GitHub Pages republishes automatically in about a minute.

Brand rules baked in: lowercase teal wordmark only, no KB script monogram
(retired), no BD crest (temporary). Footer carries the studio line:
"Ink & Kind Studio is the creative studio brand of Byers Design."
