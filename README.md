# SAO Advancement Team Assistant

Help site for SAO Advancement Office staff. One searchable page links to every board, form, guide and login the team uses.

## What's in this repository

| File | Purpose |
|---|---|
| `index.html` | The entire site: layout, styles, links and search. No other files are needed. |
| `.nojekyll` | Empty file. Tells GitHub Pages to serve the site as-is without the Jekyll build step. |
| `README.md` | This file. |

The site loads one font (Instrument Sans) from Google Fonts. Everything else is self-contained.

## Site structure

- **Home**: quick actions, JAMES banner, browse-by-area tiles
- **Gifts & pipeline**: new proposal form, MGO pipeline, stewardship and reporting boards
- **JAMES (CRM)**: login, SI JAMES page, 15 quick reference guides, training recordings, weekly update archive
- **Task boards**: the five Monday.com boards
- **Donor collateral**: Flipbook table with a Public/Private filter
- **Admin & travel**: travel, Advisory Board, SWAG, process guides, team folder

The search box on every page searches across all of them.

## Publishing with GitHub Pages

1. Upload `index.html`, `.nojekyll` and `README.md` to the root of the repository's `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
4. The site address appears at the top of the Pages settings after a minute or two.

### Keeping the site private

A private *repository* does not make the Pages *site* private. On GitHub Pro and GitHub Team plans, a site built from a private repo is still visible to anyone who has the address.

Restricting the site so only people with access to the repository can see it (**Visibility: Private** in Settings → Pages) requires the repository to be owned by an organization on **GitHub Enterprise Cloud**. Check which plan the account is on before publishing. If the option isn't there, the site will be public.

## How to update links

All content is in the `<script>` block near the bottom of `index.html`.

- **Add or change a resource**: edit the `L` list. Each entry looks like this:

  ```js
  {a:'tasks', g:'Monday.com boards', t:'Board name', d:'One-line description.', u:'https://…', k:'extra search words'},
  ```

  `a` = area (`gifts`, `james`, `tasks`, `collateral`, `admin`), `g` = group heading on that page, `t` = title, `d` = description, `u` = link, `k` = extra words that help search find it. Add `q:1` to also show it under **Quick actions** on the home page.

- **Add a Flipbook**: add a row to the `FB` list as `['Program', 'Document name', 'flipsnack-slug', 1]`. The slug is the part of the Flipsnack URL after `FFAFB87A9F7/`. Use `1` for Public and `0` for Private.

- **Add a JAMES weekly update**: add `['Month Day', 'google-drive-file-id']` to the `WK` list.

- **Contact details**: edit the `<footer>` section in the HTML.

Commit the change, and GitHub Pages republishes it within a minute or two.

## Contact

Advancement Operations: jason.araujo@cfa.harvard.edu · 617.496.7581 or 617.702.6915
