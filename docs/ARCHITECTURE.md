# Architecture

## What it makes

`profile.toml` is the single source of truth for the profile, and
`holidays.toml` for its holiday themes. Two pipelines turn them into what
visitors see.

```mermaid
flowchart TD
  T["profile.toml"] --> B["tools/build.py"]
  HT["holidays.toml"] --> B
  B --> M["main: README.md + assets/*.svg (static panels)"]
  R["crates.io, PyPI via ClickPy, npm, GitHub, site articles"] --> L["tools/live.py"]
  L --> D["profile-data: assets/numbers, card-*, article-N SVGs, profile.json, state.json"]
  M -->|"img src"| D
  W["profile-clock Worker"] -->|"live London time"| H["hero SVG"]
  M -->|"img src"| W
```

* **Static panels** (hero, sections, paper, finale) are a pure
  function of `profile.toml` and `tools/`. `make` writes them to `main`.
  CI rebuilds and fails on any difference, so the committed files can
  never drift.
* **Live panels** (the numbers, the project cards with each repo's stars
  and downloads, and the three latest articles) change every few hours.
  They are rendered onto the `profile-data` branch so a refresh never needs
  a commit to the protected `main`.
* **Delivery**: `README.md` loads both kinds from `cloudcdn.pro/live/`, which
  reads the two branches and keeps the last good copy. GitHub's raw file
  server answers some requests with 503, which left broken images.
* **The hero clock** is served by a separate Cloudflare Worker (source in
  the sebastienrousseau.github.io repository, `workers/clock.js`). It
  replaces the `/*clock*/` marker in the committed hero SVG with CSS that
  sets London time, and redirects to the static SVG if anything fails.
  `make` also writes the clock alone, `assets/clock-<mode>.svg` and
  `assets/clock-<key>-<mode>.svg` per holiday: the hero's glow, emblem,
  lattice and clock, drawn by the same code and cropped to the hero's
  right half (640 by 600), with no text and no panel. The website's hero
  embeds it through the same Worker, so both show one clock in one
  design.
* **Holiday heroes** are static panels too: `make` renders
  `assets/hero-<key>-<mode>.svg` per holiday and `assets/holidays.json`,
  the London calendar. The Worker picks the hero for today from that file
  (docs/HOLIDAYS.md); the build decides nothing about today's date.

## Modules

| File | Role |
| --- | --- |
| `tools/build.py` | Static build: panels and `README.md`. No network except the pinned fonts. |
| `tools/live.py` | Live build: fetch, validate, render, save state. |
| `tools/metrics.py` | One function per registry. Returns numbers, never publishes. |
| `tools/articles.py` | Latest articles from the site's `/articles/` index. |
| `tools/net.py` | The only network code: curl with timeouts, bounded retries, `Retry-After`, token on stdin. |
| `tools/smoke.py` | After each publish and every 30 minutes: every image `README.md` shows is a well-formed SVG, the clock Worker has not fallen back, and `profile.json` parses. |
| `tools/manual.py` | The manual, in the format of doc.dotfiles.io/manual/: the repository's documents as Lucid pages in `docs-site/content/`, then anchors and checks ssg's output. |
| `tools/ceilings.py` | The complexity ceilings ruff and complexipy do not check: Halstead difficulty, function and file length. |
| `tools/panels.py` | Each panel as a function of a theme and config, including `clock()`, the hero's art alone; `write()` also deletes orphan SVGs. |
| `tools/fonts.py` | Pinned font sources, per-SVG subsetting, text measurement. |
| `tools/svg.py`, `tools/theme.py` | SVG builder (with an optional crop of the canvas) and colour tokens. |
| `tools/holidays.py`, `tools/almanac.py` | `holidays.toml` loaded and validated; date rules expanded into the calendar. |
| `tools/palette.py` | A holiday's colours, derived from two accents and held to WCAG contrast. |
| `tools/motifs.py`, `tools/emblems.py` | Holiday glyphs and placeholder emblems, in `currentColor`. |
| `tools/icons.py`, `tools/credits.py` | Noun Project icons sanitised and pinned in `art/icons/`; `CREDITS.md`. |
| `tools/preview.py` | `make preview`: a local gallery of every hero. |
| `tools/commit.sh` | Signed commits through the GraphQL API; creates `profile-data` on first run. |
| `tools/alert.sh` | Opens or closes the "profile data is stale" issue. |

## How the live numbers stay current

`.github/workflows/refresh.yml` runs every three hours, on every merge that
touches the tools or `profile.toml`, and on demand.

1. Each source is fetched on its own. A failed source keeps its last good
   value, so one outage never freezes the others.
2. A value is held (and the previous one kept) if it falls past a band in
   `BANDS`: all-time totals cannot really drop, and a partial API response
   looks exactly like a collapse. The summary logs what the source returned.
3. A source older than two days fails the run. The workflow still publishes
   the panels first, then opens an issue; a healthy run closes it.
4. The numbers panel says when its oldest figure was fetched.
5. After publishing, `tools/smoke.py` fetches every image the README shows.
   A malformed SVG, a missing file or a clock Worker that redirected to the
   stopped clock fails the run and opens the same issue. `smoke.yml` runs
   the same check every 30 minutes; it can open the issue but never closes
   it, since only a refresh also vouches for the data.
6. Each refresh writes `profile.json` beside the panels: the same figures as
   data, described in [DATA.md](DATA.md), and under `numbers.display` the
   exact strings the numbers panel prints, so the website shows the same
   figures as the profile.

A project card's downloads are those of every package whose own metadata
links to its repository: crates.io's `repository`, npm's
`repository.url` (read once per package and kept in the ledger) and
PyPI's `project_urls`. A zero is left off the card.

The workflow has two jobs. `fetch` fetches and renders with a read-only
token and uploads the result; `publish` commits it to `profile-data`, runs
the smoke check and opens or closes the issue. Only `publish` can write,
and it runs no third-party code.

Three sources need care:

* **PyPI's package list** comes from PyPI itself: the XML-RPC
  `user_packages` call lists every project the `wwdseb` account owns or
  maintains. Matching GitHub repos by language missed packages whose repo
  GitHub labels as another language.
* **npm** rate-limits hard. A ledger in `state.json` keeps each package's
  settled history and last result. A normal run asks npm for one range of
  daily counts per package, oldest first, and stops at the first refusal.
  The published figure sums each package's latest result, so a throttled
  run still publishes a complete number. npm's search sometimes answers
  short, so a package leaves the ledger only after three runs in a row
  without it, and keeps its history until then.
* **ClickPy** (PyPI downloads) sometimes answers from a replica missing
  older rows. All-time totals only grow, so the query runs four times and
  keeps the fullest answer.

## Decisions

* **Live data off `main`.** `main` requires a pull request with `check`
  and `audit` passing, which a bot pushing every few hours cannot meet.
  Keeping live output on its own branch keeps both properties.
* **curl, not an HTTP library.** The site's TLS is negotiated by curl where
  urllib fails. `net.py` is the only place that shells out.
* **The clock is a contract between two repositories.** The Worker writes
  rules for `.hand`, `.hh`, `.mm` and `.ss` in place of the `/*clock*/`
  marker. A test pins those selectors and the single marker in every hero
  and clock SVG, because renaming one would freeze the live clock without
  an error.
* **The holiday calendar is computed here, not in the Worker.** Lunar and
  astronomical dates come from published tables with their sources; one
  Python owner of that data, tested offline, keeps two calendars from
  drifting apart. The Worker reads `holidays.json` and takes from it only
  keys matching `[a-z0-9-]{1,40}`.
* **One SVG per theme, not one with every theme.** An `<img>` SVG cannot
  learn the date, and 58 themes in one file would make every view download
  all of them. The heroes add about 5.7 MB to `main` and the clocks about
  4.5 MB.
* **Fonts embedded, subsetted per SVG.** An SVG shown through an `<img>`
  tag cannot load external resources, so each panel carries only the glyphs
  it draws, as base64 WOFF2. Panels render in the site's typefaces
  anywhere. The sources are pinned by SHA-256.
