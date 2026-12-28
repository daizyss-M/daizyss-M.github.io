# Divya Sawool — Portfolio site

A free, static, single-page portfolio tailored to Product Owner, Scrum Master / Agile Coach, Senior QA Engineer and freelance opportunities in automotive software. No frameworks, no build step, no paid services.

## Files

- `index.html` — all page content (English default)
- `i18n.js` — German translations, the EN / DE switcher, and CV-link availability check
- `styles.css` — styling (fresh teal palette, responsive, no external fonts or assets)
- `cv/` — your live CV (`Divya_Sawool_CV_EN_2026-12-28_v2.pdf`, original format), plus dated source/PDF versions and earlier drafts (see `cv/README.md`)
- `versions/` — dated snapshots before each modification (nothing is ever overwritten)
- `README.md` — this guide

## Before publishing (quick edits)

1. **Email:** already set to `divya.sawool@gmail.com` (from your CV). Change it in `index.html` if you prefer a different address. Your phone number is deliberately not shown on the site — add it if you want.
2. **Freelance profile links:** in the `#freelance` section of `index.html`, replace the placeholder `href` values on the Fiverr, PeoplePerHour and freelancermap cards with your real profile/gig URLs (search for `data-i18n="pl.*.cta"`).
3. **CV:** `cv/Divya_Sawool_CV_EN_2026-12-28_v2.pdf` is linked from both "Download CV (EN)" buttons. Versioned copies and source text live in `cv/` — see `cv/README.md`. Never overwrite a CV file: create a new dated version and update the links in `index.html` and `i18n.js`.
4. **German proofread:** the DE translations in `i18n.js` are professional but should be checked by a native German speaker before you publish them to German recruiters. You can also share `?lang=de` to open directly in German, or remove the switcher if you prefer English only.
5. **Confidentiality check:** case studies deliberately avoid client names, vehicle series names, internal tool names and numbers. Review every line against your NDA before publishing. You can safely name PARADOX CAT GmbH and L&T Technology Services (your employers), but keep OEM/client references generic unless you have written permission.
6. **Check dates and titles** against your current LinkedIn/XING profile (they were populated from your public profiles in December 2026). The "Certifications & continuous learning" block lists all 10 credentials from your public LinkedIn profile (4 professional certifications + 6 LinkedIn Learning courses); 8 of them link directly to their verification pages. If you earn new certificates later, add them there in both `index.html` and the `DE` object of `i18n.js`.

## Language switcher

The **EN / DE** control in the header switches the entire page instantly and remembers the choice in the browser (`localStorage`). English text lives in `index.html`; German text lives in the `DE` object in `i18n.js`. To change wording, edit the corresponding key in one or both files. The page also supports `index.html?lang=de` for a direct German link.

## Publish for free on GitHub Pages

You do **not** need to share any login or credentials with anyone. Create the account yourself:

1. Create a free GitHub account at https://github.com/signup. Your username determines your address: `https://<username>.github.io`. Pick something professional (e.g. `divyasawool`).
2. Create a new public repository named exactly **`<username>.github.io`** (e.g. `divyasawool.github.io`). Leave "Add a README file" unchecked.
3. In the repo, click **Add file → Upload files**, and drag in `index.html`, `styles.css`, `i18n.js` and the `cv` folder (with your PDF inside). Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, and click **Save**.
5. Wait ~1 minute, then open `https://<username>.github.io`. Automatic HTTPS is included.

Optional later: buy a domain (~$10–15/yr) and add a `CNAME` file containing just `www.yourdomain.com` at the repo root, then set the custom domain in Settings → Pages.

### If you prefer the terminal (optional)

```sh
git init
git add index.html styles.css i18n.js cv/
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

### Alternative with no GitHub account at all

Cloudflare Pages (https://pages.cloudflare.com) lets you drag-and-drop the whole project folder (`index.html`, `styles.css`, `i18n.js`, `cv/`) to get a free `*.pages.dev` URL with HTTPS and custom-domain support.

## Updating the site later

Edit the text in `index.html` directly in the GitHub web UI (pencil icon) and commit — the site updates automatically within a minute. No coding needed.

## Add your site to your profiles

- LinkedIn → Featured section → Add a link to `https://<username>.github.io`
- Put the URL in your résumé header and XING profile
- Optional: add a link to this case-study site at the end of your LinkedIn "About" section
