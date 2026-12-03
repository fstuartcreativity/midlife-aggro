# Midlife Aggro site

Static website for Midlife Aggro, the WoW: Forever channel. Plain HTML and one shared CSS file, no build step, no JavaScript frameworks. Built to be served by GitHub Pages at the custom domain **midlife-aggro.com**.

## Files

- `index.html`: homepage
- `guides/low-level-fishing-gold/index.html`: the low-level fishing gold guide
- `assets/style.css`: shared styles for every page
- `CNAME`: tells GitHub Pages the custom domain (`midlife-aggro.com`)

## GitHub Pages setup

1. **Buy the domain** `midlife-aggro.com` at any registrar (Cloudflare Registrar sells .com at cost).
2. **Create the repo** on GitHub under the `fstuartcreativity` account, for example `midlife-aggro-site`. It can be public (required for free GitHub Pages).
3. **Push this folder's contents** to the repo's `main` branch, with `index.html`, `CNAME`, `assets/` and `guides/` at the repo root.
4. **Turn on Pages:** repo Settings, then Pages, then set the source to deploy from the `main` branch, root folder.
5. **Set the custom domain:** in the same Pages settings, enter `midlife-aggro.com`. The `CNAME` file in the repo does the same job and keeps the setting from being lost. Tick "Enforce HTTPS" once the certificate shows as issued (can take up to a day after DNS is set).
6. **DNS records at the registrar** for the apex domain `midlife-aggro.com`:
   - Either four A records pointing at GitHub Pages:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Or, if the registrar supports it, one ALIAS or ANAME record for the apex pointing at `fstuartcreativity.github.io`.
   - Plus a `www` CNAME record pointing at `fstuartcreativity.github.io`, so `www.midlife-aggro.com` works too.
7. **Wait for DNS to propagate** (minutes to a few hours), then check `https://midlife-aggro.com` and `https://www.midlife-aggro.com` both load.

Keep two-factor authentication on for both the GitHub account and the registrar account. They are the only doors into this setup: the site itself has no database, no admin login and no plugins.

## Adding a new guide page

1. Create a folder under `guides/` named with a short slug, for example `guides/deviate-fish-route/`.
2. Inside it, create `index.html`. Copy an existing guide page as the starting template so the header, footer and styles match.
3. Link the stylesheet with the right relative path: `../../assets/style.css`. Header links back home use `../../` as well.
4. Add a card for the new guide in the Guides section of the homepage `index.html`, linking to `guides/<slug>/`.
5. Commit and push. GitHub Pages redeploys automatically within a minute or two.

House rules for copy: no em dashes, spoken natural English, no invented facts or prices, and the channel persona is Carl, never a real name.
