# AGENTS.md — Streamfin for Roku

Rules for AI coding/review agents (incl. Greptile) working in this repo.
Review for bugs, regressions, and security first; style second. When a rule
here conflicts with upstream Moonfin behaviour, this file wins — the fork's
customs are deliberate.

## What this is

- Streamfin: a Roku Jellyfin client (BrighterScript/SceneGraph), a personal
  fork of Moonfin for Roku (Moonfin-Client/Roku), renamed Streamfin at the
  upstream maintainer's request. Also talks to Emby/Plex/Silo and syncs via
  the Moonfin plugin/Moonbase.
- Default branch `streamarr-fork` carries all fork work. `master` tracks
  upstream and carries no fork changes. Never commit fork work to `master`.
- Fork layout (see `UPSTREAM_SYNC.md` for the full map): fork logic lives in
  fork-owned files (`source/streamarr/*`, `components/streamarr/hooks/*`,
  `components/indie/*`, `source/utils/streamarr.bs`, `indiearr.bs`,
  `virtualWatched.bs`); upstream files carry only thin hooks, each marked
  with a `streamarr-fork` comment. Keep new fork logic in fork-owned files
  and hooks one line where possible — that is what makes upstream merges
  survivable. List hooks: `git grep -n "streamarr-fork" -- ':!source/streamarr' ':!components/streamarr'`.

## Fork customs — NEVER regress

Flag any diff (especially an upstream merge) that breaks these:

1. **Surprise Me stays removed/hard-hidden.** The shuffle/Surprise Me entry
   is hard-hidden in the top bar (`components/JFOverhang.bs`), sidebar
   (`components/Sidebar.bs`), home-row layout, and Kids details, regardless
   of settings or profile. Upstream re-adding or un-hiding it in any nav
   surface is a regression, even if a setting controls it. (The unrelated
   `seasonal.surprise` seasonal-effect setting is fine.)
2. **Streamfin branding/IDs/storage.** Channel title, package name, artwork,
   settings titles, and user-visible strings say Streamfin, not Moonfin
   (attribution/license/upstream links excepted). Do not rename registry
   sections/keys, setting names, or storage identifiers back to upstream
   values — renames orphan saved accounts, tokens, and settings on installed
   TVs. Deliberate legacy names that stay: `jellyseerr_*` registry /
   `jellyseerr.*` settings (migration), `moonfin.*` internal keys.
3. **Season click = oldest unwatched; menu on hold only.** Clicking a
   season/series opens its rail on the oldest aired unwatched episode
   (`oldestUnwatchedSeason` in the detail screens). The season options menu
   (mark watched/unwatched etc.) opens only on hold OK / Menu key, via the
   `holdMenuChanged`/`holdMenuSelectSeason` interface — every detail screen
   importing `seerrDetailHost.bs` must declare those. A plain click must
   never open the menu, and focus must land on that oldest-unwatched episode.
4. **Streamarr/Indiearr hooks stay wired.** Streamarr backend calls
   (`components/streamarr/StreamarrTask.*`), Indiearr/YouTube catalogue
   (`components/indie/*`, indie titles open on the stock detail screen),
   virtual-watched marks for seasons the library doesn't hold, Seerr detail
   host hooks, and the Streamarr/Indiearr address settings in
   `settings/settings.json` must survive merges. A merge that silently drops
   a `streamarr-fork` hook is a bug even if it compiles.
5. **Kids Mode blocks stay closed.** Kids Mode has its own home/details/
   player; `kidsMode.Blocked(...)` in SceneManager refuses non-kids screens
   and sends them back Home, exit is PIN-gated, and there is no Surprise Me
   or settings/search escape from kids screens. Flag any new screen, deep
   link, or nav path reachable in Kids Mode that isn't kids-safe.

## Privacy & security (public repo)

- Never commit or print private data: LAN/public IPs, hostnames, server
  URLs, usernames, library contents, screenshots with real data, or device
  serials. Use placeholders (`<Roku IP>`, `example.com`) in docs/tests.
- The Roku Developer Mode password is a secret: never commit, print, log,
  or paste it anywhere, including PR descriptions and test output.
- Tokens/passwords/PINs (Jellyfin/Emby/Plex/Silo/Seerr, saved accounts in the
  registry) must never be logged, put in URLs that get logged, or sent to
  any host other than the server they belong to. Diagnostics go through
  `source/utils/logRedaction.bs` — new log lines with URLs/hosts/credentials
  must be redacted the same way; flag unredacted ones.
- No new telemetry, analytics, or third-party calls without explicit owner
  approval. Settings sync must not leak one server's credentials to another.

## BrightScript / Roku constraints reviewers should enforce

- Namespace shadowing: inside a namespace a bare identifier resolves to a
  namespace member before a local/parameter (case-insensitive) and compiles
  clean, then fails at runtime. Flag locals named after namespace members.
- Task threads have their own `GetGlobalAA()`; MAIN|TASK-only objects
  (`roUrlTransfer`, `roFileSystem`, …) can't be created on the render
  thread — create them in a task's init/run, never in a render observer.
- Focus: before `removeChild` on a focused overlay/dialog, `setFocus` the
  host/next target; screens that focus themselves clear `m.top.lastFocus`
  before closing. Focus bugs only show on hardware — flag, don't assume.
- `clippingRect = [0,0,0,0]` hides every child on device; use a large rect.
- `chainLookup`/`isChainValid` can't index arrays (`"MediaSources[0].Size"`
  silently defaults). Index arrays in code after an emptiness check.
- `FormatJson` lowercases unquoted AA keys on device: quote keys in literals
  sent to case-sensitive APIs, and add a source check in
  `test/server-compatibility.mjs` (the test runner preserves case).
- A seek lands on the keyframe before the target; skip logic must remember
  it already skipped. Video nodes can't be masked/rounded/faded/cropped.
- Layout targets FHD 1920×1080 (`ui_resolutions=fhd`). Package must stay
  under Roku's 4 MiB limit — flag new/large images and ask for the size
  delta. Don't hand-edit `locale/` (Weblate owns it; `en_US` excepted).
- Style: `bsfmt.json` (4-space indent, lowercase keywords, sorted imports).
  Say Seerr, not Jellyseerr, in new user-visible text.

## Verify (actual commands, from package.json / CI)

```sh
npm ci
npm run lint        # bsc compile check, no packaging — must be clean
npm test            # server-compatibility + details-extras-starter + media-bar-looks
node scripts/check-translation-placeholders.mjs
npm run build       # out/Streamfin_Roku_v<version>.zip
npx bsfmt --write <touched .bs files>  # NOT npm run format: it rewrites all of source/ + components/
```

- Compare test results against the same commands on `streamarr-fork` before
  your change; a change/merge must not add failures. Known pre-existing
  failure (per `UPSTREAM_SYNC.md`): `server-compatibility` "inks its picked
  chip" for two themes, from the fork's readable-ink rule.
- Compiler-clean is not proof: focus, animation, and playback behaviour
  need real Roku hardware. State in the PR what was tested on device vs.
  only compiled/tested locally; never claim hardware verification you
  didn't do. After editing, grep the new line in source, `build/staging/`,
  and the zip before testing (saves have been seen reverting).
- Version bumps: `build_version` in `manifest` and `version` in
  `package.json` move together, fork numbering stays above upstream's, and
  viewer-visible changes get a `source/static/whatsNew/<version>.md` note.

## Upstream merges & deployment

- Weekly upstream sync (Fridays ~2am): branch `sync/upstream-YYYY-MM-DD`
  from `origin/streamarr-fork`, `git merge upstream/master`. Always merge —
  never rebase `streamarr-fork` onto upstream, never squash the merge;
  upstream commits must stay ancestors. Resolve conflicts by taking
  upstream's file and re-adding each `streamarr-fork` hook (details in
  `UPSTREAM_SYNC.md`), then re-check every "never regress" custom above and
  run the full verify block. PR into `streamarr-fork`, merge commit only.
- Deploy to TVs only at night and only to TVs not in use; never interrupt a
  TV someone is watching. Power off any TV the deploy woke up. Smoke test
  after sideload: Home rows, a Seerr title's Play/Add to library, hold OK
  on a season, an Indiearr (YouTube) title, Kids Mode entry/exit.
- Upload/push permission is ambiguous: on 2026-12-19 the owner said ask
  before uploading; on 2026-12-23 he said keep everything clean and in
  GitHub. Until he clarifies, ask before a routine upload/push/deploy that
  isn't already explicitly authorized for that task. (This AGENTS.md doc PR
  was explicitly authorized 2026-12-25.)

## Review focus

Prioritize: (1) regressions of the fork customs above, (2) playback/focus/
seek correctness, (3) credential/token/host leakage and Kids Mode escapes,
(4) merge damage — dropped hooks, renamed storage keys, upstream defaults
overwriting fork defaults in `settings/settings.json`, `manifest`,
`package.json`. Don't nitpick formatting the formatter owns, and don't
suggest upstream behaviour that contradicts this file.
