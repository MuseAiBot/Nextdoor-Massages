> Status: Prototype/archive in duplicate concept group. Canonical project is cross-linked in FedPromptly catalog, this repository is preserved, never deleted.

<div align="center">
# Nextdoor-Massages
![Nextdoor Massages community board archive banner](assets/hero.svg)

> Nextdoor Massages — a static, read-only showcase of the FED-SPA board's verified mugshot and arrest-story posts.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
</div>

---


## Diagrams

![What is on the page — 20 verified posts](images/what-is-on-the-page.png)
![Mirror vs. live board — what stays private](images/mirror-vs-live-board.png)
![One file, everything inside](images/page-anatomy.png)

# Nextdoor Massages

Public showcase of the **Nextdoor Massages** community board (FED-SPA — Florida Spa
Directory & Investigations, Greenacres, FL).

This is a static, read-only mirror of the board's posts that have a real
verified mugshot: each post has an arrest story and a mugshot panel, with a
link back to the original Nextdoor post. Posts with no mugshot are not on
this page at all. It does **not** include the live board's
sign-in, likes, comments, saved posts, or admin review — those run on the private
board, not here.

## What's on the page

- 20 posts with a real verified mugshot, including the Tampa Ou post that
  Nextdoor removed for spam, restored here from the owner's own archive record.
- Login button in the header, wired to Supabase: sign in, sign up, forgot
  password, remember me, session restore.
- Category filters (Raids & Arrests, Licensing, Directory & Map, Community),
  region filters (Florida / US / World), search, and newest/oldest sorting.
- Five dark multi-color themes with a theme switcher; your pick is remembered.
- Free Florida spa map link: https://www.fedpromptly.com/spa

## Arrest stories and mugshots

- Every post leads with an arrest story: named persons, ages, spa, location,
  date, charges, and links to the story sources. Charges are alleged, not
  convictions, except where the story states a conviction and sentence.
- There are no cartoon images anywhere on this page.
- 20 posts show real, verified booking photos (24 photos in total, including
  composites clearly labeled as composites and broadcast/article graphics
  clearly labeled as graphics containing the booking photo). No mugshot was
  faked, generated, or borrowed from an unrelated case.
- All mugshots are inlined in `index.html` itself, so this single file is the
  whole page. There is no separate `images/` folder and no `posts.js` in this
  version.

## Live page

Once GitHub Pages is turned on for this repo (Settings → Pages → Deploy from a
branch → `main`, root), the page is live at:

https://git-fed.github.io/Next-door-massages/

## Files

- `index.html` — the whole page (20 posts, arrest stories, mugshot panels,
  theme switcher, filters, search, feed). All mugshots are inlined in this file.
- `.nojekyll` — tells GitHub Pages to serve the site as-is.
