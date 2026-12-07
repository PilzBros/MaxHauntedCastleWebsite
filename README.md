# MaxHauntedCastleWebsite

This repo has an unofficial fan recreation of the pages for *Max and the Haunted Castle* and the other *Max* games in the catalog of Tivola. The game did not have its own website. Tivola showed it, together with *Max and the Secret Formula* and *Max and Marie Go Shopping*, on the catalog pages of its website. We rebuilt these pages from captures in the Internet Archive Wayback Machine.

- **Site:** <https://maxhauntedcastle.pilzbros.com>
- **Main original host:** `tivola.com`, the 1998 catalog in German and English (captures from January and June 1998)
- **Second host:** `tivola.de`, the 1997 catalog in German, in the folder `/1997/` (captures from April and July 1997)

Tivola does not host or endorse this site. *Max* and the original site content are © Tivola Verlag GmbH & Co. KG.

## Contents

```
.commit-identity            the allowed commit author
kit/                        pinned copy of WaybackSiteKit (do not edit)
social-preview.png          the 1280x640 repo picture, from the art of the site
sites/
  maxhauntedcastle/
    site.toml               settings of the site
    layouts/                the home page and the 404 page
    static/                 recovered files, at their original paths
    captures/               each distinct capture of each text page, unchanged
    versions.json           the version list of each page
    manifest.json           original address, capture time and SHA-256 of each file in static/
    cdx/                    saved capture index (CDX) of tivola.com and tivola.de
    known_missing.txt       links that the link check accepts as known gaps
    MISSING.md              content that we could not recover, and why
```

## What the site shows

- The home page is a new page. It gives a link to each recovered page of the three *Max* games, in English and in German.
- Each recovered page shows its latest real capture from the official dates (1997-01-01 to 1998-12-31).
- Each text page has a PAGE HISTORY bar below the archive notice. The bar gives each distinct older capture of the page.
- The catalog used frames. The menu frames and the pages about other Tivola products are not part of this site. Links to them go to the Wayback Machine.
- The contents page (`/contents/`) has a link to each recovered page. The archive notice links to it.
- The site includes the product, screenshot and press pages of all three *Max* games, because the catalog showed them together. It also includes the Max and Marie pages to print and colour.

## Scope

The `[download] scope` in `site.toml` lists the paths that belong to this site. The `cdx/` folder has the full capture index of `tivola.com` and `tivola.de`, also for the paths that are not in the scope.

- The `tivola.de` pages `max4.html` to `max6.html` have press quotes for other Tivola products. They are not in the scope.
- The Willy pages of `tivola.com` (`prod_willy.html`) are for *The Fish Who Could Wish*. They are not about the ghost Willy of *Max and the Haunted Castle*.
- The Internet Archive has no Max pages on the site of the later US publisher (`viva-media.com`).
- `tivola.de` had new Max pages from 2005 (for example `max.html` and `max_loesung.html`). They are from a later catalog, outside the official dates, and are not in the scope.

## Build

You must have Python 3.11 or later and Hugo 0.131.0 or later. Do this command from the repo root:

```bash
bash kit/build.sh maxhauntedcastle
```

The output goes into `sites/maxhauntedcastle/public`. The build adds the archive notice, the PAGE HISTORY bar, the SEO tags and the sitemap. Then it does the link check, the SEO check, the file count check and the issue-reference check. When a check fails, the build stops.

> **WARNING:** Do not deploy the output of Hugo alone. That output does not have the archive notice or the PAGE HISTORY bar.

## Cloudflare Pages

| Setting | Value |
| --- | --- |
| Project name | `maxhauntedcastle` |
| Build command | `bash kit/build.sh maxhauntedcastle` |
| Build output directory | `sites/maxhauntedcastle/public` |
| Environment variables | `HUGO_VERSION=0.131.0`, `PYTHON_VERSION=3.11` |
| Build watch paths | `sites/maxhauntedcastle/*`, `kit/*` |
| Custom domain | `maxhauntedcastle.pilzbros.com` |

## Update the recovered data

The raw Internet Archive data is not in this repo. To get it again, use the kit tools:

1. Set `WSK_RAW_STORE` to the raw store folder.
2. Get the capture index: `bash kit/wsk.sh cdx maxhauntedcastle --scope tivola.com --scope tivola.de`.
3. Download the text pages: `bash kit/wsk.sh download maxhauntedcastle --status 200,301,302`.
4. Make the page versions: `bash kit/wsk.sh make_versions maxhauntedcastle`.
5. Find the images that the pages use from other paths: `bash kit/wsk.sh requisites maxhauntedcastle`.
6. Download all files: `bash kit/wsk.sh download maxhauntedcastle --mime any --status 200,301,302`.
7. Put the files into `static/`: `bash kit/wsk.sh place maxhauntedcastle`.
8. Build the site and examine the result.

## Repo picture

GitHub has no API for the repo picture. To set it, upload `social-preview.png` one time in the repo settings (**Settings > General > Social preview**). The same art is the share image of the site (`static/share.png`).

## Commits

Each commit must have the author and the committer in `.commit-identity`. The kit hook checks this. Install the hook one time in each clone:

```bash
bash kit/install_hooks.sh
```

## Kit

The `kit/` folder is a pinned copy of WaybackSiteKit. Do not change it here. Change the kit repo, make a new version, and then do `bash kit/sync_kit.sh <version>`.
