# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

HAREMAP (ハレマップ) is a single-page store-directory microsite for "HARE COLLECTION" — it lists curated shops (cafes, restaurants, salons, gyms, etc.) across Osaka/Kyoto/Kobe, searchable and filterable by category and area. It is a static site with **no backend, no database, and no build step**: all store data lives inline as a JS array inside `index.html`. The site is published to GitHub Pages at `https://wtrishizaki-cell.github.io/haremap/`.

## Repository structure

- `index.html` — the entire application: inline `<style>`, HTML skeleton, and inline `<script>` containing both the store data and all rendering/filtering logic. This is the only file you'll edit for almost any request (adding/editing a store, changing copy, adjusting styles, tweaking pricing plans).
- `shop/cafe-lumiere.html` — a standalone prototype for a per-shop detail page. It is **not linked from `index.html`** (store cards link out directly to Instagram/Google Maps instead) and uses fabricated sample data plus a completely different visual theme (neon pink/black, Leaflet + CartoDB dark tiles) from the live site (monochrome/gold, Google Maps embed). Treat it as a design reference/scratch prototype, not a live feature — don't assume it stays in sync with `STORES` in `index.html`.
- `404.html` — GitHub Pages 404 fallback; just meta-refreshes to `index.html`.
- `publish.sh` — the deploy script (see Commands below).

## Commands

There is no package manager, build tool, linter, or test suite in this repo — it's hand-written HTML/CSS/JS with no dependencies.

**Preview locally:** open `index.html` directly in a browser, or serve the directory (needed for the `fetch()`-based auto-update check to behave like production):
```bash
python3 -m http.server 8000
```

**Publish to production:**
```bash
./publish.sh
```
This stamps a new `build-time` meta tag (used for cache-busting, see Architecture below), commits `index.html`, and `git push`es directly to the tracked branch (normally `main`) — there is no PR/review step in this repo's normal workflow, and GitHub Pages redeploys automatically on push. Because this pushes straight to production, don't run it without the user's intent to actually publish.

⚠️ `publish.sh` uses BSD/macOS `sed -i ''` syntax. It fails under GNU sed (Linux) with a "no such file" error because GNU sed parses the empty string as the script and the real script as a filename. If you need to bump the build-time tag or replicate `publish.sh` in a Linux dev environment, edit the meta tag with the `Edit` tool (or use `sed -i "s|...|...|"` without the empty extension arg) instead of running the script as-is.

## Architecture

### Data model
All store data is a single `STORES` array literal near the top of the `<script>` block in `index.html`. Each entry is a plain object, e.g.:
```js
{id:'s10', name:'...', area:'堀江', addr:'...', phone:'', hours:'...', holiday:'...',
 cat:'カフェ', tags:['カフェ'], bg:'g-cafe', lat:34.6696, lng:135.4916, region:'堀江',
 plan:'matsu', photo:'...', photos:[...], desc:'...', igUrl:'...', mapUrl:'...'}
```
- `id` follows an `sNNN` sequence assigned in historical batches (current max is `s259`, but only 250 ids are in use — gaps exist from removed stores). When adding a store, pick a new number above the current max rather than reusing or reordering existing ids.
- `cat` must be one of the fixed values wired into the category filter pills (`カフェ`, `飲食`, `美容室`, `ジム`, `整体`, `ショップ`, `雑貨`, `その他`) or it will only be reachable via "すべて" / search, never via a category pill.
- `region` drives area filtering. The sticky area-nav bar only has hardcoded pill buttons for a curated subset of regions (堀江, 梅田・北区, 心斎橋・難波, 玉造・東成, 天王寺, 中之島・北浜, 神戸・兵庫, 京都, その他 — note `その他` currently matches zero stores, so that pill is presently a dead end). The `COVERAGE AREA` stats grid just below it, however, is generated dynamically from whatever `region` values actually exist in `STORES` (see `renderAreaStats()`), so a brand-new region works immediately for filtering/stats but won't get a shortcut in the top nav bar unless you add a `<button class="area-pill" data-region="...">` by hand.
- `bg` (`g-cafe`/`g-food`/`g-gym`/`g-hair`/`g-shop`/`g-other`) used to color-code free-tier cards by category but was unified to a single neutral black/white scheme in the "モノクローム×ゴールドアクセント" redesign — all `bg` values currently resolve to the same colors. It's still required (used for the free-card left border selector) but don't expect it to change a card's color.
- Some fields (`comment`, `tiktokId`, `tiktokUrl`, `hareMedia`, `booking`) appear on a few store entries but are **not read by any current render function** — they're leftovers from earlier design iterations. Don't assume setting them has any visible effect; check `renderCard()` before relying on a field.

### Listing tiers (`plan` field)
Three paid/free tiers gate which of three distinct card layouts `renderCard()` produces, and their sort order (`PLAN_ORDER`):
- `plan:'matsu'` → Premium: full-width 2-column card with cover photo, photo gallery, description, Instagram/Google Maps links (`badge-matsu`, "PREMIUM").
- `plan:'take'` or `plan:'ume'` → Standard: HotPepper-style horizontal card with a single photo and hours (`badge-take`, "STANDARD" — both plan values render identically and are grouped into the same `shop-grid-std` grid).
- no `plan` → Free: compact 2-line card, name only, no photo.

This 4-code (`matsu`/`take`/`ume`/none) data model is a legacy holdover; the current pricing section (`#plan`) only markets two paid tiers (Standard ¥1,000〜, Premium ¥2,000〜) plus Free, with `take`/`ume` both mapping to "Standard".

### Render/filter pipeline
State is three module-level variables: `activeCat`, `activeRegion`, `searchQ`. Any filter/search interaction mutates one of these and calls `renderGrid()`, which re-runs `filtered()` over the full `STORES` array and re-generates the entire grid's `innerHTML` from scratch (no diffing/virtual DOM — it's a brute-force full re-render every time, which is fine at this data size). `renderGrid()` splits filtered results into premium/standard/free buckets and renders each bucket into its own grid container so the three layouts don't mix in one CSS grid.

### Cache-busting / mobile auto-refresh
A `<meta name="build-time">` tag is stamped with a Unix timestamp by `publish.sh` on every publish. An IIFE at the bottom of the script listens for `visibilitychange`, and when the tab/app becomes visible again it re-fetches the current page and compares the embedded build-time to the one already loaded — if they differ, it force-reloads. This exists specifically so mobile users returning to a backgrounded browser tab pick up new store listings without manually refreshing.

## Conventions

- All user-facing copy and store data is Japanese; keep new copy consistent with that.
- Commit messages are Japanese. Routine data-only updates pushed via `publish.sh` use the auto-generated `ハレマップ更新 YYYY/MM/DD HH:MM` format; substantive changes use short `feat:`/`fix:`/`style:` prefixes with a Japanese description.
- Since everything lives in one big `index.html`, prefer minimal, targeted edits (e.g. `Edit`) over rewriting large sections — the file mixes CSS, markup, and a large data array, so it's easy to accidentally clobber unrelated store entries when doing broad find/replace.
