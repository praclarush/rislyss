# Rislyss site

Static character site for CMDR Rislyss (Sarah Waters), Elite Dangerous. Public repo `praclarush/rislyss`; GitHub Pages serves `main` at https://praclarush.github.io/rislyss/. No build step: edit the HTML directly. `README.md` maps the files; read it first.

The content comes from the GameDocs repo (`%USERPROFILE%\Documents\Games`): the game journal, `Elite Dangerous\Role Play\Character\` (Story Profile, Character Profile, and the biography, medical and psychological records), `Elite Dangerous\Role Play\Logbook\` (Inara logbook, Log Notes) and `Elite Dangerous\In Game\Fleet\`. Its `Elite Dangerous\CLAUDE.md` (Flight Log section) holds the writing rules, and its `update-logs` skill runs the "update logs" workflow that edits this site. Follow both when changing content here.

## Publishing

- Commit and push `main` to publish; Pages rebuilds in about a minute (`gh api repos/praclarush/rislyss/pages/builds/latest`). The repo's own `credential.helper` uses `gh auth git-credential`, so pushes need no global git setup.
- Everything in the repo is public, including this file and `README.md`. Never publish nude concept images. Never publish the site as a claude.ai artifact.
- `.nojekyll` must stay: it stops Jekyll from processing the pages.

## Page conventions

- Shared styles live in `site.css`: the tokens, base type, the site nav (opening with the reduced-motion rule) and every component two or more pages use. Each page links it before its own inline `<style>`, which holds only that page's rules and overrides the shared ones. Scripts stay inline; fonts come from Google Fonts only. Each page has a `<meta name="description">`.
- Rules shared by one family of pages sit in `site.css` scoped with `:where(html.<family>)`, which adds no specificity; the page carries the class on `<html>`. Families: `chapter` (`chronicle/1-7`, `journal.html`), `data` (`log.html`, `hangar.html`), `record` (`medical.html`, `psychological.html`). A rule used by one page stays in that page; a rule a second page needs moves to `site.css`, never a copy.
- Palette, defined once in `site.css` `:root` (`log.html` and `hangar.html` add their chart colours in a local `:root`): `--bg #0c0a08`, `--panel #15110d`, `--line #2e251c`, `--fg #ece3d7`, `--muted #998b7b`, `--accent #ff7a1a`, `--accent-dim #6b3a14`, `--cyan #74d4e2`; fonts Chakra Petch (display), Barlow (body), JetBrains Mono (mono). Single dark theme by design.
- The site nav markup is copied into every page, chapter pages included, with `aria-current="page"` on the current section. Adding a page means adding its link to the nav in every page. At 900px and below the nav hides the brand and wraps to two centred rows down to a 360px screen (in `site.css`); its nine links have little room to spare, so a tenth page means tightening the link spacing again and rechecking 360px and 920px. At 600px and below a small script at the end of each page slides the nav away while scrolling down (`.site-nav.away`); copy it to new pages.
- Each page's first CSS comment (`/* Layout: ... */`) states its design intent. Keep it accurate when the layout changes.
- Lightbox: `button.zoom` with `data-src` and `data-cap` around an `<img>`, one `dialog.lightbox` per page and a small script, as in `gallery.html`, `index.html` and `hangar.html`. Copy that pattern for new zoomable images.
- Paths are relative. Pages in `chronicle/` prefix site links with `../` (`../site.css` too). The exception is `404.html`, which GitHub Pages serves at any depth, so its links and stylesheet start with `/rislyss/`; it carries the nav with no `aria-current`.
- Line endings follow `core.autocrlf`; scripts that rewrite pages keep each file's existing newline style.

## Voices

Each page has its own voice; match it when writing:

| Page | Voice |
|---|---|
| `index.html` | Formal Pilots Federation personnel file |
| `chronicle.html`, `chronicle/` | Precise third-person technical record |
| `journal.html` | Sarah's own first-person journal (the Inara logbook), written for herself |
| `log.html` | Factual journal data, real times |
| `engineers.html` | Factual record of engineer grades and Inara awards |
| `medical.html` | Clinical Pilots Federation medical record |
| `psychological.html` | Clinical Pilots Federation psychological assessment |

In the chronicle keep time frames ambiguous (no day dates or short durations, but start-up and shutdown times and month gaps stay) and keep game mechanics out (logins, menus, relaunches, crashes). Real times and relaunches belong only in `log.html`.

## Chronicle

- `chronicle.html` is the index: header with the latest-entry card, prologue (`#prologue`), then a two-column block with "Where she stands now" (`#now`) on the left and the chapter list on the right, stacking at 900px and below with the chapter list first. Keep "Where she stands now" to four short lines (where she is, the fleet, her standing, unfinished business) and its pointer to the hangar and engineers pages; engineering detail lives there.
- Each chapter is `chronicle/<n>.html`: the chapter `<section class="chapter">` with its label (`Chapter seven · October 3312`), `<h1>` title, optional lead paragraphs and `<article class="entry">` entries, then a pager to the previous and next chapter. Chapter 1's previous link is `../chronicle.html#prologue`; the last chapter's next link is `../chronicle.html#now`.
- New entries go at the end of the highest-numbered chapter, which carries the `a.tolatest` jump under its title (remove it from the previous chapter when a new one starts). Entry stamp: `<b>Mon 3312</b>`, GST start and shutdown times, location (`class="loc"`). The newest entry carries `id="latest"`: move it to each new entry, and keep the latest cards pointing at it: `nav.latest` in the `chronicle.html` header (chapter, month, title, one-line summary) and in the biography hero (month, title).
- When an entry changes the latest chapter's date range or story, update its label on the chapter page and its date range and blurb in the index list. Also update the index's "Where she stands now" and the header's last-entry month.
- Start a new chapter only when the user asks: copy the latest chapter page to `chronicle/<n+1>.html`, add it to the index list with a blurb, and repoint the previous page's next link and the new page's pager.

## Journal

- `journal.html` carries the Inara logbook from GameDocs (`Elite Dangerous\Role Play\Logbook\rislyss-inara-logbook.md`) word for word.
  - **Markup.** Each entry is `<article class="jentry" id="entry-N">` holding a list row and the hidden text:
    - The row is `<a class="row" href="#entry-N">` with `<span class="no">Entry N</span><span class="dt">Mon 3312</span><span class="t">Title</span>`.
    - The text is `<div class="full" hidden>`: a `div.meta` with the logbook header's GST time and place as `<span>`s (the place gets `class="loc"`, and the real-year bracket is dropped), then one `<p>` per paragraph.
  - **Modal.** Clicking a row, or any `#entry-N` link such as the latest card, opens the entry in `dialog.reader`, which has previous/next buttons and arrow keys. The script copies the row and the `.full` content into the dialog and keeps the URL hash in step, so `journal.html#entry-N` opens that entry on load.
  - **Order.** Entries run oldest first inside one `section.chapter.month` per month (`id="m-nov-3312"`). Entries 1 and 2 sit in `#looking-back`.
- Don't edit the entries by hand. GameDocs' `Elite Dangerous\Tools\Scripts\sync_journal.py` writes them from the logbook (run by the `update-logs` skill, and after any logbook edit).
  - It rewrites entries whose text changed and adds new ones at the end of their month's section, creating the section and its `nav.months` link for a new month.
  - It points the header's `nav.latest` card at the last entry and updates the last-entry month in the eyebrow and footer.
  - Layout and script changes are made here as usual; keep the markup above, since the script matches it.

## Hangar and gallery

- `hangar.html` has one `article.ship-active` panel per ship (`id` is the lowercased fleet ID, e.g. `ri-x05`), its name an `h3.nm`. A ship's screenshot sits at the top of its panel as a zoom button; caption `<Model> <NAME> · <ID>`. Modules are a `ul.mods`: engineered ones as `<li><span class="mn">Module</span><span class="me">Engineer · <b class="g">G5</b> Blueprint</span></li>`, stock ones folded into one `li.stock` (`+N stock` over the names). Each `ul.mods` sits in a `details.modfold` whose summary counts it (`Modules · N engineered · M stock`). The active ship's panel carries class `active` and goes first in `.fleet-grid`, where it spans both columns, and the header's `Active` line names it. The registry key sits under the Ships heading; the ship index under it is built by the script from the panels. Each panel's `.specs` starts with Flown (light years on her own drive), written by `Tools\Scripts\fleet_distance.py` in the GameDocs repo; don't edit those figures by hand. The fleet-value chart follows the ships.
- Ship screenshots come from `%USERPROFILE%\Pictures\Screenshots\Elite Dangerous\Ships`, named `<Model> <NAME>.jpg` to match the panel heading. Copy them to `gallery/ships/<ship-name>.jpg` (lowercase, hyphens: `hymn-of-the-long-night.jpg`), resized to 1600x900 JPEG, quality about 82, for the panel, plus a 2560x1440 copy (quality 85) in `gallery/ships/full/` under the same name for the zoom (`data-src`). Since 2026-12-14 both are made from the 5120x2880 upscales in `%USERPROFILE%\Pictures\Elite Dangerous\Ships\Upscaled` (`<Name>.png`, made by `ships_upscale_siax.py`); a new screenshot should be upscaled first.
- `gallery.html` shows the concept sheets from `gallery/concepts/`; the flight-suit turnaround stays on the biography beside the physical record.

## Engineers and awards

- `engineers.html` renders from two arrays in its script: `engs` (`[name, grade 1-5, "Mon YYYY"]`, or `[name, "Invited"|"Known"|"Undiscovered", date]`) and `awards` (`[name, tier, percent, detail]`). The script groups `engs` into three tiers: grade 5, in progress, and not yet unlocked as a plain list. Update the counts in the paragraph under each grid to match.

## Flight log

- `log.html` holds its data in its script: `sys` and `LEGS` get every leg, and `TRIPS` groups the legs into the trips of the map's picker (each starts at its `from` leg and runs to the next trip, so a new leg joins the last one; add a row when a new trip begins). The map and jump list open on the last trip and mark the last `sys` row as "now"; `labels` names systems. The jump total counts all legs.
- Sections carry ids (`career`, `path`, `sessions`, `log-events`, `ledger`, `totals`) for the sticky "On this page" index; a new section needs an id and an index link. Order: flight path, sessions, log, ledger, career, totals. Career history is a timeline of `div.era` (`p.when` with the date range and a `<small>` count, then `div.what` holding a `details.efold` with the `h3` and entry count in its summary, then the list; only the latest era is open). Keep eras, `TRIPS` and `sys` in date order in the source; the script shows eras, the trip picker and the jump list newest first. The route, session and ledger notes sit in `<details class="notes">` as short paragraphs. Sessions and the event log render from the `sessions` and `log` arrays, folded by day, newest first, with the latest open; the latest-session link under the h1 fills itself from the last session. Charts redraw at their real width on resize, so give them no fixed sizes.
- After editing `log.html`, extract its `<script>` blocks and run them under Node with a DOM stub to confirm they run. Headless Edge returns blank output.

## Checking changes

- Serve the folder locally (`python -m http.server 8790 --bind 127.0.0.1`) and open it in the browser pane. The pane cannot drive `file://` pages.
- Check desktop and phone (375px) widths for sideways scroll (`scrollWidth` against `innerWidth`).
- To check links, crawl from `index.html` with `fetch(url, { cache: "no-store" })`: the pane caches pages, and a cached copy shows stale paths after a move.
