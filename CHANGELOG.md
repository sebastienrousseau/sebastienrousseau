# Changelog

All notable changes to this project are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.0.19] - Unreleased

### Fixed

- Pictures no longer go missing from the profile. `README.md` loads every
  panel from `cloudcdn.pro/live/`, which reads `main` and `profile-data`
  and keeps the last good copy. GitHub's raw file server answered some
  requests with 503, and each one left a broken image.

### Added

- The hero's clock alone: `make` writes `assets/clock-<mode>.svg` and
  `assets/clock-<key>-<mode>.svg` for every holiday, beside the heroes.
  `panels.clock()` draws the hero's glow, emblem, lattice and clock with
  the same code as `panels.hero()`, without the text or the panel, and
  crops the canvas to its right half (640 by 600). The website's hero
  embeds it through the clock Worker, so the site and the profile show
  one clock in one design, holidays included. The clocks keep the
  Worker's `/*clock*/` contract, and the test that pins it now covers
  them. They add about 4.5 MB to `main`.
- `profile.json` gains `numbers.display`: the four figures as the
  numbers panel prints them (`3.7M`, `26.7K`), so the website can show
  exactly the profile's numbers. The panel and `display` take their
  strings from one function, `live.display()`, so they cannot disagree.
  `schema` stays `1`.

### Changed

- The manual is built with ssg 0.0.77, the latest release, up from
  0.0.76 (`.github/ssg-version`). The Pages workflow fails while the pin
  trails the latest ssg, and it failed on `main` once 0.0.77 shipped.
- GitHub Actions: DavidAnson/markdownlint-cli2-action 25.0.0 to 25.1.0,
  cargo-bins/cargo-binstall 1.27.0 to 1.28.0 and astral-sh/setup-uv
  10.3.3 to 10.4.0 (Dependabot #34, #35 and #36, folded into #37).
- fonttools, used by the build to subset the fonts, moves from 4.68.0
  to 4.69.1 (Dependabot #40). The regenerated assets are unchanged.

### Security

- The lock moves filelock, which pip-audit (the `audit` group) pulls in
  through cachecontrol, from 4.2.9 to 4.3.2, and `[tool.uv]` sets a
  4.3.0 floor so no affected version resolves again. `make audit`
  reported 30 advisories against 4.2.9 (CVE-2026-144334 among them).
  The profile build never loads filelock.

## [0.0.18] - 2026-11-24

### Changed

- The hero reads "Twenty years in banking", where it said "Nineteen", to
  agree with sebastienrousseau.com ("More than 20 years in payments,
  banking and digital technology"). `profile.toml` changes; `make`
  regenerates `README.md` and the 116 hero SVGs, whose embedded font
  subsets gain the new letters.
- Dependencies: ruff 0.17.4 to 0.17.6 and complexipy 8.3.0 to 9.0.0 in
  the lint group, and cargo-binstall 1.26.2 to 1.27.0 in the Pages
  workflow (Dependabot #30, #31 and #32; ruff goes one release past #31).
  `uv.lock` is regenerated; `make check` passes with complexipy 9.

## [0.0.17] - 2026-11-14

### Fixed

- The holiday calendar fills every year it can from opened sources: Holi,
  Raksha Bandhan, Navaratri and Diwali for 2028 to 2030 (timeanddate.com
  and dekhopanchang.com, past India's government lists), and Oktoberfest
  2026 (Munich's media calendar). Navaratri now runs from its first day
  to Dussehra and Diwali from Dhanteras to Bhai Dooj, where they covered
  only Dussehra and Diwali to Bhai Dooj. Where two sources differ by a
  day (Holi 2029 and 2030) the window covers both. Still unsourced:
  Vesak (the UN names no date per year) and Oktoberfest 2028 to 2030.

## [0.0.16] - 2026-11-14

### Added

- Holiday themes for the profile hero: on 57 holidays the hero takes the
  holiday's colours, its lattice points become a small motif, and an icon
  sits behind the clock. Layout, copy and the clock do not change. Each
  holiday is a table in `holidays.toml`; `make` renders a light and a dark
  hero for each, `assets/hero-<key>-<mode>.svg`.
- `assets/holidays.json`: the London calendar of holidays from 2026 to
  2030, which the clock Worker will read to choose the hero, alternating
  by the hour when holidays overlap. Moving dates are copied from
  published sources; years no source gives are left out and listed by
  `make`.
- 53 Noun Project icons, sanitised and pinned by hash in `art/icons/`, and
  `CREDITS.md`, which names every creator. The README gains one credit
  line.
- `make preview` (a gallery of every hero) and `make icon` (icon intake).
- The smoke check fails once fewer than 180 days of calendar are left.
- `docs/HOLIDAYS.md`, in the manual.

### Changed

- `panels.hero()` takes optional holiday keys (glyph, emblem or icon,
  second accent and glow); without them the everyday hero is unchanged.
- The test coverage floor rises from 88.8% to 92.1%.

## [0.0.15] - 2026-11-14

### Fixed

- Release notes take the layout of the dotfiles releases: each change's
  title in backticks and a blank line under every heading.
  `tools/release_notes.py` restyles GitHub's generated notes in
  `release.yml`, and the notes of v0.0.1 to v0.0.14 are restyled to
  match, with the pull request numbers dropped from their highlights.
- The 0.0.14 entry carries its release date, 2026-11-14, the day
  `v0.0.14` was tagged, in place of the day it was recorded.
- The v0.0.9 release lists between 0.0.8 and 0.0.10. GitHub orders
  releases by tag date, and the v0.0.9 tag was signed before v0.0.1 to
  v0.0.8 were; it is re-signed with a date after v0.0.8's, on the same
  commit with the same message, and its release keeps its notes and
  assets.

## [0.0.14] - 2026-11-14

### Changed

- The manual takes the format of doc.dotfiles.io/manual/: ssg with the
  Lucid theme, vendored from the dotfiles repository, with a grouped side
  navigation, breadcrumbs, an "On this page" list, a pager, a light and
  dark toggle and the same footer. Headings get anchors, and the build
  fails on a broken internal link or a dangling fragment.
- The manual is built with ssg 0.0.76, the latest release, up from
  0.0.72 (`.github/ssg-version`).
- `LICENSE` says what the licence does not cover: the profile's written
  copy, the name "Sebastien Rousseau" and the panels' visual identity.
- The test coverage floor rises from 86.9% to 88.8%, measured at this
  version.

## [0.0.13] - 2026-11-06

### Added

- Each project card shows its repository's GitHub stars and the all-time
  downloads of every package whose own metadata links to it, refreshed
  with the other live panels. A zero is left off.
- `profile.json` on `profile-data`: the profile's figures as data, for the
  site and for agents. The README links it; `docs/DATA.md` describes it.
- A manual at <https://sebastienrousseau.com/sebastienrousseau/>, built
  from the repository's documents with the latest ssg and deployed by
  GitHub Actions.
- The smoke check also runs every 30 minutes, and checks `profile.json`.
- A release workflow: on a signed `v*` tag it rebuilds, then drafts the
  release with every file and its checksum.
- `LICENSE` (Apache-2.0 OR MIT), `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`,
  issue forms and a pull request template.

### Changed

- CI enforces every complexity ceiling, tests on Linux and macOS with
  Python 3.12 to 3.14, holds test coverage at or above 86.9%, and lints the
  Markdown.
- The repository declares compliance tier L2.

## [0.0.12] - 2026-11-06

### Changed

- `audit` (pip-audit over `uv.lock`) is a required check on `main`
  alongside `check`, so a pull request that locks a dependency with a
  known vulnerability cannot merge. The docs say so.

## [0.0.11] - 2026-11-06

### Added

- A smoke check after every refresh: `make smoke` fetches each image the
  README shows and fails unless it is a well-formed SVG, and unless the
  clock Worker answered directly instead of redirecting to the stopped
  clock. A failure opens the refresh issue.
- Tests that every committed SVG parses, and that the hero keeps the
  selectors and marker the clock Worker relies on.
- `make audit`: pip-audit over every locked dependency, hashes required,
  in CI on every pull request and weekly.

### Fixed

- PyPI counts every package the `wwdseb` account owns, as PyPI lists
  them. Matching GitHub repos by language missed `audioanalyser`: 37
  packages and 409,872 all-time downloads, not 36 and 390,697.
- A package missing from one npm search keeps its history and its count.
  It leaves after three runs in a row without it, instead of at once,
  which forced a full re-fetch from npm's most rate-limited endpoint.
- `state.json` is written whole or not at all, so a run that dies
  mid-write cannot leave a file the next run fails to parse.

### Changed

- The refresh runs in two jobs. The one that runs the Python render and
  the registry calls has a read-only token; the one that commits runs no
  third-party code.
- Every Python library and tool (fontTools, brotli, pytest, ruff,
  complexipy, actionlint, pip-audit) is locked with hashes in `uv.lock`,
  and Dependabot now proposes updates for it.

## [0.0.10] - 2026-11-06

### Fixed

- An article whose title contains a double quote no longer breaks its
  panel. The title went into the SVG's `aria-label` attribute with only
  `&`, `<` and `>` escaped, so a `"` ended the attribute early and the
  SVG was malformed, showing as a broken image. Titles come from the
  live site, so this needed no change on the profile's side to happen.

## [0.0.9] - 2026-11-06

### Fixed

- The hero clock no longer freezes completely for readers with reduced
  motion. v0.0.3 stopped every moving part; now the hour and minute hands
  keep turning at their very slow normal pace, and only the seconds sweep
  and the badge digits pause, frozen at the time the image loaded.

## [0.0.8] - 2026-11-06

### Added

- `SECURITY.md` (private reporting through GitHub, scope, and the
  protections the project relies on), `DEVELOPMENT.md`,
  `docs/ARCHITECTURE.md`, `AGENTS.md`, `.editorconfig` and
  `.compliance.yml` (tier L1).

### Changed

- Merged branches delete themselves, and the twelve stale remote
  branches are gone. Only `main` and `profile-data` remain.

## [0.0.7] - 2026-11-06

### Fixed

- PyPI's all-time downloads no longer dip. ClickPy sometimes answers
  from a replica that lacks older rows: the same query seconds apart
  returned 106,555 downloads from 2023-11-08 and 169,994 from
  2023-03-11. Three refresh runs held the figure at about 295k against
  391k. The query now runs four times and keeps the fullest answer,
  since an all-time total only grows.

## [0.0.6] - 2026-11-06

### Changed

- A held value now logs everything the source returned (packages,
  all-time, recent), not only the field that tripped the band. PyPI's
  all-time figure was held on two runner runs at about 294k against 391k
  from a laptop, and the summary could not say which part moved.

## [0.0.5] - 2026-11-06

### Fixed

- `tools/commit.sh push` exited 1 after a successful commit: its cleanup
  trap read a function-local variable at shell exit, which `set -u`
  rejects. The refresh's first run published its state to `profile-data`
  and then failed on this. A test now runs the script against a stubbed
  `gh`, covering additions, deletions and the no-change path.

## [0.0.4] - 2026-11-06

### Fixed

- `refresh.yml` is valid YAML again. v0.0.3 shipped it with an unquoted
  colon and space in a `run:` line, so GitHub rejected the file and no
  refresh ran.

### Changed

- `make check` lints the workflow files with actionlint, so a file
  GitHub would reject fails the gate before it merges.

## [0.0.3] - 2026-11-06

### Fixed

- The refresh publishes again. It had failed every day since 2026-10-14:
  first on npm rate limits, then on the argument-length limit in
  `tools/commit.sh`, and since v0.0.2 on `main`'s branch protection.
  The numbers and article panels now live on a `profile-data` branch,
  which `refresh.yml` commits to every three hours; `main` changes only
  through release pull requests.
- One failing source no longer freezes the profile. Each source keeps its
  last good value, values outside plausibility bands are held, and a
  source stale for more than two days fails the run and opens an issue.
- The fonts are pinned by SHA-256. The site had shipped new font files,
  which silently changed every SVG on the next refresh.

### Changed

- npm all-time downloads come from a ledger of settled ranges, so a
  normal run makes one range request per package instead of one per 540
  days of history.
- crates.io and npm listings are paginated, so neither caps silently.
- Every request has a 30-second timeout and backs off on 429 and 5xx,
  honouring `Retry-After`, within a two-minute budget per URL. The
  GitHub token travels on stdin, not argv.
- `make check` is offline apart from the pinned fonts. It adds tests,
  shellcheck and a drift check that the committed README and assets
  match a fresh build. Tool and library versions are pinned.
- The numbers panel says when its figures were last updated.
- The hero clock stops for readers who prefer reduced motion.
- Renders delete SVGs that no panel draws any more.

## [0.0.2] - 2026-11-05

### Fixed

- `tools/commit.sh` passes file contents to `jq` through a file (#8).

### Changed

- Bump astral-sh/setup-uv to 10.3.3 (#8).

## [0.0.1] - 2026-11-04

### Changed

- Bump astral-sh/setup-uv from 10.3.0 to 10.3.2 (#6).
