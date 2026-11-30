# acalog-catalog-scraper

A userscript that exports Washington and Lee's whole course catalog (Modern Campus, formerly Acalog) into files an LLM or a script can actually read. **It's hardwired to `catalog.wlu.edu`, so it's only useful if your school's catalog lives there too.**

## Huh?

The catalog is a few thousand courses spread over a pile of paginated pages, and I wanted all of it in one place for planning and for feeding to an AI without copy-pasting. It runs inside your normal logged-in browser tab, so there are no cookies to copy and no tokens to leak. The first versions were console scripts (still in the repo); v3 is a proper userscript with tests.

## The fun parts

- **It won't lie about being done.** It reads the real page count from the catalog, fetches every page, and if one is missing, empty or stays throttled, you get no files at all instead of a quietly truncated catalog.
- **Polite about the 202 throttle.** The catalog likes to answer "come back later" if you go fast, so it jitters its pacing and backs off with retries (up to 6) instead of dying after a few pages.
- **Department filter.** Type `CSCI,MATH` and get only those prefixes, or leave it blank for everything.
- **One Markdown file per department.** A tar archive with `_INDEX.md` plus a file per prefix, with rough token counts so you know what fits in a context window.
- **Diffs between runs.** Run it again next term and it downloads a compact JSON diff (added, removed, changed courses) against the last snapshot stored in your browser.
- **Receipts.** Every export records expected vs fetched pages, source URL, capture time and a stable fingerprint per course.
- **Real fields.** Code, title, prerequisites, corequisites, FDR, credits and description, split on the catalog's inline markers rather than by line (the catalog crams them onto one line).

## How?

`src/catalog-core.js` does the parsing, rendering, fingerprints and diffs. `src/browser.js` does the same-origin fetching and downloads. `scripts/build.js` bundles them into `dist/acalog-catalog-export.user.js`, which is the thing you install.

## Run it

1. Install `dist/acalog-catalog-export.user.js` in a userscript manager (Tampermonkey, Violentmonkey, etc.).
2. Open the catalog's Courses page (`https://catalog.wlu.edu/content.php...`) while signed in the usual way.
3. Click **Export catalog**. Enter prefixes like `CSCI,MATH`, or leave it empty for all of it.
4. Leave the tab open until the green banner says every page was fetched. You get JSON, Markdown and the per-department tar (plus a diff if there's a previous snapshot).

Chrome may ask if the site can download multiple files. Say yes for this site or you'll only get some of the outputs.

To hack on it:

```bash
npm run build   # regenerate dist/
npm test        # parser, filter, diff and syntax checks, no network
npm run check   # build + test + fail if dist/ is stale
```

## Jank

- The tests never touch the live catalog, so whether it works against the real site today is something I only find out by running it in a browser.
- `catalog_grabber_v2.js` and `screaper code.js` are the old console scripts. They're kept for history and aren't maintained. New work goes in `src/`.

## License

None, all rights reserved.
