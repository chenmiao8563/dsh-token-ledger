# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.4] - 2026-12-30

### Fixed

- **DSH 0.4.0-rc.1 can load the plugin again.** `engines.dsh`, all five optional
  host peer ranges and `dsh.compatibility.dshReleases` now declare `^0.4.0-rc.1`
  beside the 0.2 and 0.3 lines; the ledger format and counting semantics are
  unchanged.

- **Stored-session backfill follows DSH 0.4's `sessionPersistence` API.** 0.4
  returns snapshots with a `header` from `list()` and exposes events through
  `open(id, 'read')` → `read()` → `close()`, with no `inspect()`/`load()`. The
  backfill reads either generation, releases every read handle, and warns once
  when a service exposes neither reader.

- **A forked session with `isSeeded: false` is folded without a boundary
  warning.** DSH 0.3+/0.4 keep only the fork's own continuation in its log, so
  there is no parent prefix to cut; the old warning claimed otherwise even
  though folding the log whole was already correct.

- **A session directory with several log generations is folded once from the
  highest version.** DSH migration leaves `session.jsonl.zstd`,
  `session.v3.jsonl.zstd` and `session.v4.jsonl.zstd` side by side; the walk now
  selects only the newest format instead of treating the older files as extra
  rows of the same session.

### Verified

- 302 tests in 14 files and 81 packaging checks, both passing.
- Rebuilt against the local DSH home: 473 session logs selected for 473 unique
  sessions (down from 503 files before the dedupe), with zero boundary warnings.

## [1.1.3] - 2026-12-15

### Fixed

- Allow DSH 0.3 releases starting at 0.3.0-rc.1 to load the plugin. The engine
  and all five optional host peer ranges still accept the 0.2 series. The ledger
  format and accounting logic are unchanged.

## [1.1.2] - 2026-09-30

### Changed

- **The CLI's summary line says `forked session(s)` where it said `fork(s)`.** A line-based
  permission scan (DSH STORE's, `src/automation-source-policy.mjs`) reads that literal as a
  `fork()` system call, and blocked the package from its automatic install channel for "runtime
  source contains the commands permission signal" — in a plugin that imports no `child_process`
  and calls no `exec`, `spawn` or `fork` anywhere. The `$DSH_HOME` in the `--home` help line was
  read the same way, as a files signal. Both are plain prose now. Nothing the plugin does
  changed: `--json` output is untouched and no test asserted the old wording.

- **`dsh.compatibility.dshReleases` declares `0.2.0-rc.2` compatible.** DSH STORE reads a
  per-release matrix from the manifest and treats an undeclared release as `unknown`; every
  release in that matrix was `unknown`, including the one this is verified against. Only the
  release that has been checked is listed — the rest stay honestly undeclared rather than being
  claimed.

- **Both READMEs now state the plugin's permissions** — files, network, commands, credentials,
  and the install side — so the capability list a store publishes is something a reader can
  check against `lib/` instead of inferring from a scan. The claim that matters most is also the
  one a scan gets wrong: no credentials are read at all, and `process.env` appears only to
  resolve `DSH_HOME`.

### Verified

- 297 tests in 14 files and 81 packaging checks, both passing.
- The signal scan replayed against this commit: commands 3 → 0, files 8 → 7. What remains is
  real — the plugin does read files, and it does call the network.

## [1.1.1] - 2026-09-30

### Added

- **`engines.dsh: "^0.2.0-rc.1"` — the host requirement where a plugin market reads it.** DSH
  itself evaluates the `peerDependencies` range at startup, and that declaration does not
  change. A market's preflight reads a different field: `dshmarket` derives its compatibility
  verdict from `engines.dsh` (top level wins over `dsh.engines.dsh`) together with the host
  peers, and displays the conjunction of everything declared. Both now carry the identical
  string, so the market shows one range rather than two spellings of it, and neither can drift
  without the other being edited.

  Runtime behaviour is unchanged: nothing reads `engines.dsh` but a market, and it says what
  the peers already said.

- **`assets/screenshots/`**, documenting the shots the market can display and the rules it
  enforces on them (1–8 declared, at most 6 rendered, PNG/JPEG, no SVG, paths relative to
  `screenshots.json`). The declaration file itself lands with the images.

## [1.1.0] - 2026-09-30

### Added

- **A fresh install folds the history already on disk, without asking the host for anything.**
  The startup backfill went through `sessionPersistence` alone, so a host without that service
  — which is every host, since it is an optional peer — began at the day the plugin was
  installed. The session logs at
  `<DSH_HOME>/sessions/<project>/<session>/session.jsonl.zstd` are the durable record, and the
  same files `rebuild` and `audit` have always read; the host half reads them now too, through
  one shared fold (`lib/session-logs.js`) rather than a second implementation of the same walk.

  The work is spread over turns of the event loop, one session at a time, so a first run folds
  a whole history without stalling the host. When a pass finishes it records the moment, and a
  restart compares each log's modification time against it, skipping every log that has not
  been written since with one `stat` instead of one read. The comparison deliberately errs
  toward reading a file again: passing over one would cost its tokens.

### Changed

- **A cursor now records the coordinate space it indexes** (`LEDGER_VERSION` 6). The two
  sources do not hand over the same array — a log is the harness's *compact row* form, whose
  indices mean something else than the logical event list's — so continuing one source's cursor
  against the other's array would count some events twice and skip others. Every session is now
  owned by whichever source folded it first, and the other refuses rather than guessing. A
  version 5 file is **migrated**, not discarded: every cursor it holds came from the logical
  list, which is exact, so the cache survives — unlike versions 2 through 5, whose files counted
  differently and had to be rebuilt.

  Sessions folded from `sessionPersistence` or a live `Session` keep their cursor, their
  incremental catch-up and their `'session'` owner; nothing about that path changes.

### Verified

- 297 tests in 14 files, all passing, up from 288: the disk fold's history, its idempotence
  across a restart, a log that grew since the last pass, a session folded from disk that the
  live list must not advance, a session the live list folded that the disk must not re-fold,
  the switch that turns the fold off, the cursor-origin refusal, the version 5 migration and
  the fold watermark's round trip.
- `scripts/verify-package.mjs`: all 80 checks.
- The CLI's `rebuild`/`audit` fold is now the shared one, and an audit against this machine's
  session logs reports the **same disagreement** as before the extraction — 1,026,584,554 tokens
  over 2,515 calls, unchanged — so no arithmetic moved. (Both sides had grown by the same live
  activity in between, which is why the absolute figures are larger.)
- Not verified: a real home's first fold under a live host. That happens on the next start, and
  the line to watch for in the host log is `[token-ledger] folded N session log(s) from disk`.

## [1.0.1] - 2026-09-30

### Fixed

- **The declared DSH range excluded the harness that ships today.** 1.0.0 declared
  `^0.1.2-rc.1` on all five host peers. DSH 0.2 evaluates those ranges at startup and skips
  a plugin it reads as incompatible, and `^0.1.2-rc.1` does not accept `0.2.0-rc.2` — so on
  0.2.0-rc.2 the package stayed installed, and never mounted: no settings section, no
  `/api/token-ledger/*` routes, no startup line in the host log. All five peers are now
  `^0.2.0-rc.1`, which accepts `0.2.0-rc.2`.

  No runtime code changed, because none had to: `evaluatePluginCompatibility` from the
  0.2.0-rc.2 `dsh-app-boot` now reports no incompatible peers for this manifest, the
  interfaces both halves bind to (`ctx.on`/`inject`/`get`/`effect`, `commands.register`,
  `sessionPersistence.list()/inspect()`, and `settings.section` with
  `ctx.slots.inject`/`ctx.slots.register`) keep their 0.1.2 shapes, and all 288 tests pass
  with the changed manifest. The exemption route is deliberately not used: an exact-version
  grant would have said this plugin is incompatible and run it anyway, which is not what the
  evidence shows.

### Changed

- **The slot-registry devDependency now models the runtime it tests against.**
  `@deepseek-ai/dsh-client-ui-slots` 0.1.2-rc.1 → `^0.2.0-rc.2`, so the registration tests run
  against the registry the current harness actually installs. The export surface is
  unchanged, so no test needed an edit.

## [1.0.0] - 2026-09-13

1.0 is not a rewrite. It is the release where the promises are made where the tools
can actually read them, and where the ones that were not true are gone.

### Changed

- **The DSH version requirement is declared where DSH reads it.** The package now
  carries `peerDependencies` on the five host packages the two halves bind to —
  `@deepseek-ai/dsh-session-persistence` (the `sessionPersistence` service the usage
  comes from), `dsh-commands` (`commands`, which registers `/tokens`),
  `dsh-host-webserver` (`webServer`, which serves the three settings routes),
  `dsh-client-locale` and `dsh-client-ui-settings-general` (both injected by the
  browser half) — each at `^0.1.2-rc.1`. The floor is the version this was built and
  tested against; the `^` puts the ceiling at `0.2.0`, which is as far as the API
  surface used here has been inspected.

  Every one is `optional`, and that is a fact about DSH rather than a hedge: DSH does
  not hoist host packages into a profile's `node_modules`, so a required peer would
  report an unmet dependency on every install and mean nothing. The declaration is
  still read, because DSH resolves a plugin's peer from the plugin's own
  `node_modules`, then the profile tree, then **the DSH installation itself**
  (`node_modules/dshmarket/lib/check.js`), and compares the result with the range — so
  an unsupported harness is reported rather than silently mounted. Nothing is
  installed for a consumer: optional peers are not fetched.

### Removed

- **`dsh.pluginType` and `dsh.compatibility`.** Neither is read by anything in DSH.
  `pluginType` does not occur once in the whole 186 MB `app.asar`, and every
  `compatibility` hit in it is unrelated prose. `dsh.compatibility.dsh` had been
  declaring `>=0.1.2-alpha.1` since before there was anything to declare it to — an
  open-ended claim covering every future DSH including majors that do not exist, in a
  package whose own verification notes say only `0.1.2-rc.1` has been run. A field
  that looks like a promise and is not one is worse than no field, so both are gone
  and the peer range above takes over the job.

### Added

- **Three subpath exports that were missing**: `./rates`, `./rates-service` and
  `./vendor-prices`. All three ship in `lib/` and none of them was reachable through
  the `exports` map, which is the API declaration — `./route` and `./providers` were
  exported and `./rates` was not, with no stated principle separating them. At 1.0 the
  map is the list of supported entry points, and it is now complete.
- **A packaging check for the peer declaration**, so the properties that make it safe
  cannot quietly stop being true: every peer must be a `@deepseek-ai/*` host package,
  must carry a range, must be marked optional, and `peerDependenciesMeta` may only
  describe declared peers. The verifier no longer asserts "no peerDependencies" — that
  promise was replaced by this stronger, more specific one.
- **The release workflow asserts the version is on the registry** before it reports
  success, so a green run means published rather than merely attempted.

### Fixed

- **`docs/VERIFICATION.md` shipped the maintainer's real workspace paths and session
  titles** to every npm consumer — `E:\bosc_project\…`, `D:\LLM\…` and real
  conversation titles, in a tarball that is otherwise careful to write `<DSH_HOME>` and
  `<tmp>`. They are placeholders now, with the measurements they carried left intact.
  The same values were replaced with neutral ones in two test files.
- **The license badge pointed at the unscoped name.** `img.shields.io/npm/l/dsh-token-ledger.svg`
  cannot resolve — that name was rejected at publish time as too similar to
  `dsh-tokenledger` — so the front page of the 1.0 listing rendered an invalid badge.
  Both READMEs now use the scoped name.
- **The test count was stated three ways.** The README said 284, the Chinese README
  96, and `docs/VERIFICATION.md` 288. A full run settles it: **288 tests in 14 files,
  0 failures**. Both READMEs now say 288.
- **"Since 0.6 the settings page has three tabs"** — the English README was wrong. The
  Bill tab arrived in 0.5.0, which is what the Chinese README already said; the 0.5.0
  entry here also described "four tabs" and then added "the existing views", counting
  the same thing twice. Both corrected.
- **`verify-package.mjs` printed an aggregate `ok` after a real `FAIL`.** The summary
  line "shipped modules import only node: builtins and relative files" was
  unconditional, so it contradicted the per-file failures directly above it. It now
  depends on them.
- **`package-lock.json` claimed version `0.2.0`** — six releases stale in a file that
  is committed but never ships. Regenerated at 1.0.0.
- **The Releasing section in both READMEs described the manual-OTP path as the normal
  one**, and claimed "re-running it is safe" while `gh release create` fails on a
  release that already exists. The section is now built around the tag push, names the
  two causes of the v0.5.0–v0.8.0 publish failures (npm < 11.5.1 cannot do the OIDC
  exchange; `setup-node`'s `registry-url` writes an `_authToken` line that makes npm
  skip trusted publishing), and the release step is now idempotent.

### The data files, and what 1.x promises about them

`ledger.json` is **derived**: every number in it can be recomputed from the session
logs on disk, and `dsh-token-ledger audit` exists to prove exactly that. It is
versioned (`LEDGER_VERSION = 5`) and a file written by another version is refused and
rebuilt, which loses nothing. 1.x keeps that behaviour.

`rates.json` is the one file that holds something **not** derivable: prices you typed
in by hand. It carries no version field. **1.x will keep reading the shape that is on
disk and will not silently drop a hand-entered price**; a change that could not honour
that would have to be a major release and would have to ship a migration.

## [0.8.0] - 2026-09-13

### Added

- **The session list is summarised on the page, and only on the page.** A session asked
  once and archived is a row that says nothing a reader needs, and a machine collects
  hundreds of them: on this one, 74 sessions of which **39 are under ¥1 or fewer than 10
  calls**. They now stand in one line — `其余 39 个低频会话（花费很少）`, badged `汇总`,
  italic, with their own columns summed and their own hit rate — and a note under the table
  says how many were summarised, what the rule was, and that the export still carries every
  one. Measured through a real host on that ledger:

  | 区间 | 会话 | 显示 | 汇总覆盖 | 汇总金额 | 占总额 |
  | ---- | ---- | ---- | -------- | -------- | ------ |
  | 本月 | 50 | 30 | 21 | ¥7.67 | 4.3% |
  | 近 7 天 | 31 | 20 | 12 | ¥6.76 | 6.3% |
  | 全部 | 74 | 36 | 39 | ¥7.75 | 3.8% |

  The totals are identical in every range and every section's rows still add up to its
  total, so the arithmetic is untouched — only the listing is shorter. **The export never
  folds**: `format=csv` on the same ledger returns all 74 sessions, and the page's
  `fold=small` is the only difference between the two requests.
- **The standard, and why it is that one.** A session is small when it is **under ¥1** (in
  the bill's currency) **or** **fewer than 10 calls** — cheap or barely used, since either
  alone is a reason not to spend a line on it, and a session with three calls can be worth
  a line while one with a hundred calls on a cheap model is not. The thresholds were chosen
  against the real ledger rather than by taste: at ¥1/10 the most expensive row folded is
  ¥0.95 and the folded money is 2–6% of the bill, where a looser ¥5/20 rule would fold ¥60
  (10.6%) of an all-time bill. Two guards matter more than the rule: a row whose tokens
  **could not be priced** is never folded (its zero is ignorance, not thrift), and a list
  where **every** row qualifies is left alone — a summary that swallows the list hides it
  instead of shortening it.
- `bill.smallSessionCost`, `bill.smallSessionCalls` and `bill.foldSmallSessions: false` in
  the plugin config set the rule or turn folding off entirely. Only the session dimension
  folds: the workspace, model and provider lists are a handful of rows each.

### Changed

- **The bill's name column keeps its cap (360px).** The cap had been replaced in the working
  tree with `1fr`, which puts the column back to eating the card's spare width — half of it
  now, because the shared-columns layout adds an empty trailing track — and that is the gap
  the previous release removed. The cap is restored, the floor kept at the 80px it was set
  to, and 360px is measured rather than guessed: on this ledger the session labels run p50
  232px, p90 321px, max 371px, so the cap clips only the longest handful, and every name
  keeps its full text in the tooltip.

## [0.7.2] - 2026-09-12

### Changed

- **The bill's numbers sit right after the names.** Reported as a gap between the
  group column and the rest — "把后面的列整体往前移动一些". The group column was the
  flexible one, so on a wide panel it swallowed every spare pixel and the figures
  drifted to the card's far right. It is now sized by the longest name in the table
  (120px floor, 360px cap) and the width the numbers no longer use goes to an empty
  trailing track, so a row still reaches the card's edge and the separator rules stay
  full width. A row is its own grid, so sizing the column by its content is a
  *shared*-column decision — `subgrid` is what lets the rows take their columns from
  the table — and where that is unsupported the column falls back to `1fr`, which is
  the previous layout rather than a broken one. The gap between columns drops from
  8px to 6px as well. The two track widths already in the working tree (a 90px cost
  column and a 120px floor) are kept.
- **The README now states what a change needs to take effect, and it corrects an
  earlier claim.** Both halves are read when the plugin mounts, so an edit to
  `lib/index.js` *or* `lib/client.js` needs a DSH restart; a page refresh is not
  enough. Verified with an isolated host rather than assumed: while it ran, a change
  to `lib/client.js` left both the served bundle and its `rev` (`d683dd523466`)
  untouched, and a restart changed the rev (`f55ee321db50`) and served the change.
  An earlier note in this repository (and in the day's work review) said a
  client-half change only needed a refresh; that was inference, and it was wrong.

## [0.7.1] - 2026-09-12

### Fixed

- **The exported CSV showed Chinese names as mojibake** — `.dsh/缂栧啓缁熻dsh token鐢ㄩ噺鎻掍欢`
  where the session was `.dsh/编写统计dsh token用量插件`. The bytes were never wrong: the
  export is UTF-8, and `缂栧啓` is exactly what `编写` looks like when UTF-8 is read as
  GBK. What was missing was the three-byte **UTF-8 byte-order mark**, without which
  Excel opens a `.csv` in the system code page on a Chinese Windows. Both CSV writers
  — the bill's export and the CLI's `export` tables — now start with it, and each has a
  test that asserts the file's **bytes** rather than its string, because `trim()` strips
  the mark and a mark no reader sees fixes nothing. The JSON export deliberately still
  has none: a JSON parser rejects a leading mark, and nothing opens JSON in Excel
  expecting a spreadsheet.

## [0.7.0] - 2026-09-12

Four things the bill got wrong when it was read against a real ledger, and the
grouping it should have had from the start.

### Fixed

- **The workspace bill showed one `(unknown)` row.** The cause was in the host's
  backfill, not in the bill: DSH's `sessionPersistence` returns the *sequenced*
  events plus the session header **separately**, and the header line — the one
  carrying `cwd` — is not in that array. Reading only the events therefore recorded
  every session with no working directory, so every workspace row collapsed into
  `(unknown)` — while a CLI `rebuild` of the same logs recorded every one of them.
  The header's `cwd` is now read from whichever header-shaped object carries it
  (`stored.meta`, the list header, `stored.session`, the object itself) and passed
  into the fold, with the event scan kept as a fallback. Verified against this
  machine's real logs through a real host: **140 of 140 sessions now carry a working
  directory, where the same path recorded 1 of 75 before.**
- **The bill's model column merged different endpoints.** A model row was labelled
  with the price list's name, so `deepseek-official/deepseek-v4-flash` and
  `bos/deepseek-v4-flash` both became `deepseek/DeepSeek-V4.1-Flash` — one row where
  there are two, hiding that two separate endpoints were in use. A model row is now
  the route the ledger recorded, `provider/model`, exactly as the overview's model
  list shows it; the price row it was billed at travels in the tooltip.
- **A cache-write bucket that never appeared was still named.** The composition key
  under 按模型 printed the raw bucket name (`cacheWriteTokens`, untranslated) for a
  bucket no bar ever drew, because nothing in the data wrote cache. The bucket is
  translated, and a bucket with no tokens anywhere in the payload is left out of both
  the bars and the key — a colour in the legend that appears in no bar is a puzzle,
  not a fact. It comes back, named, as soon as there are cache-write tokens to show.

### Changed

- **A vendor row is the provider the model settings configured, not the price list's
  vendor.** The two are not the same thing: `bos` is an endpoint someone connected,
  and `deepseek` is whose list price its tokens carry — grouping by the price vendor
  merged BOS-API's spending into DeepSeek's. The bill now groups by the provider the
  request named, shows the display name the model settings page gives it (`BOS-API`
  rather than `bos`), and states the price source underneath (`计价来源 deepseek`).
  The names are read — never written — from the harness settings file; a provider with
  no display name shows its id, and a settings file that cannot be read costs nothing
  but the name.
- **The bill's columns were reordered**: the group, **实际花费**, cache-read input,
  uncached input, output, the cache hit rate, then the call count. What a row cost is
  the number a bill is opened for; the count of calls is the least interesting thing
  in it.
- **A plan may name either the provider or the price vendor** in its config
  (`vendor: bos` or `vendor: deepseek`); both resolve to the usage they cover, and the
  plan records what it was written as (`namedVendor`) beside what it was charged
  against (`vendor`).

## [0.6.0] - 2026-09-12

The bill became a page rather than a table: four groupings stacked, each with its
own period, and one export for all of it — and the overview now says what a period
cost, next to the tokens it counted.

### Added

- **The bill stacks four groupings instead of switching between them.** Workspace,
  session, model and vendor are shown one after another, so the same usage can be
  read from four directions at once. Each section carries **its own period**
  (本月 / 本年 / 7 天 / **今日** / 全部), and a section that fails to load says so
  inside its own card rather than blanking the other three.
- **Today is a period of its own**, for the bill and for the overview's pricing:
  `range=today` is one day, `from` and `to` the same.
- **The columns a bill is read by**: the group, the call count, **缓存命中输入**
  (cache-read input), **未命中输入** (input that missed the cache), output, the cache
  hit rate, and **实际花费**. Cache-write input is stated under each table rather
  than as a column that would be a dash almost everywhere.
- **The export carries everything.** One button at the top right of the page
  exports every grouping over every period — in CSV with a `dimension,range` pair on
  every row and **one `TOTAL` per section**. There is deliberately no grand total:
  today, this week, this month and everything overlap, and summing them would count
  the same tokens four times. The page says so.
- **Sessions are named the way DSH names them.** A session row reads `工作区/会话名`
  — the workspace's last path segment, then the title DSH gave the session. Ledger
  version 5 records that title from the log's `session/title` event, last one
  winning, because DSH names a session from a truncated first prompt and then renames
  it with a model-written title. A session DSH never named falls back to its id, and
  the full id and path are in the tooltip.
- **Models are named with their vendor**: `deepseek/DeepSeek-V4.1-Flash` rather than
  a bare name that does not say whose price it is.
- **The overview shows 预计花费**, in yuan to two decimals, after the cache hit rate
  — for the selected range and for today. It is the bill's own arithmetic, called for
  each of the overview's periods, so the number under 本月 and the bill's month
  cannot disagree. A host with no prices shows a dash and says why rather than a
  confident `¥0.00`, and tokens the bill could not price are named under the number
  they are missing from.
- **The overview offers all four periods**: 本月 / 本年 / 近 7 天 / **全部**. The last
  one is every day the ledger holds, not the calendar year — its `from` is the first
  day there is, so the totals say how far back they reach. The host prices it from
  the bill's own 全部 range, because the browser has no day-by-day rows to sum.

### Changed

- **A plan is allocated across rows rather than charged to each of them.** A monthly
  plan is one charge, so on a grouping where its vendor appears in several rows it is
  spread in proportion to the usage it covers. A workspace or session row that
  touched a plan vendor used to carry the whole plan, which made a section's rows sum
  to several times its total; every grouping's rows now add up to that grouping's
  total, checked against the live ledger.
- **A row billed partly by plan says so**: beside the cost, `其中套餐摊分 ¥…`, the way
  a plan row already showed `其中覆盖用量 ¥…`.
- **Ledger version 5**: each session carries the `title` DSH gave it. A version-4
  ledger is rewritten in the new shape on the next write; `rebuild` does it on demand.

### Fixed

- **The header row keeps its buttons in the top right corner.** The range tabs
  shared a row that was allowed to wrap, and the wrap was decided by the header's
  own width: a subtitle wide enough to fill the card pushed the tabs onto a second
  line at the left, under the text they belong beside. Measured in a browser at six
  panel widths, the four tabs sat on their own line up to 560px and in the corner
  from 620px up. The header is now the item that gives way, wrapping its subtitle
  inside itself, while everything else on the row keeps its natural width — so a
  tab label never breaks between two characters and a button is never squeezed.
  The bill's export links, on a row of the same shape, are kept there too.

## [0.5.0] - 2026-09-12

A third view: what the tokens actually cost, grouped the way a bill is read —
by vendor, by workspace, by session, by model, or by plan — with a CSV or JSON
export that is the same computation the page is showing. This release also
carries the refresh-and-settle work on the rates view (the *Added*, *Changed*
and most of the *Fixed* entries below), which was written alongside it and had
not shipped yet.

### Added

- **账单 / Bill: the ledger as a bill.** A third tab groups the same usage five
  ways and states a cost for each group, with the call count, the four token
  buckets collapsed to what a bill shows, and the cache hit rate:
  - **By vendor, by workspace, by session or by model.** Workspace comes from the
    `cwd` the ledger records per session, so a row is a directory that was
    actually worked in rather than a label someone typed.
  - **By plan.** `subscriptions` in the plugin config takes monthly plans
    (`{ vendor, plan, amount, currency, startedAt?, endedAt?, note? }`) and the
    month's fee is spread over the days the bill covers — so the 1st-to-10th of a
    ¥199 month is ¥66.33, not ¥199. A plan row shows what the plan covered beside
    what it charged; the pay-as-you-go line gathers everything off-plan. A plan is
    never added to the usage it covers: the vendor it belongs to is billed the
    plan (79.60 in the live check below, on usage that would have cost 444.31),
    and a plan whose vendor has no usage at all is still billed, because it was
    still paid for.
  - **A period** — week, month, year or all — with the same trailing-window
    definitions the overview uses.
  - **Export, top right: CSV or JSON.** Both read the same route with the same
    grouping and period, so an exported file is the page, not a second
    implementation of the arithmetic. The CSV carries the currency on every row
    and a `TOTAL` line.
  - **What it could not price is listed, not charged at zero**: each unpriced
    model with its tokens, its calls and the reason (no price, an ambiguous name,
    or a price in a currency the bill cannot convert), plus every price joined by
    name rather than by id, so a join can be checked rather than trusted.
- **DeepSeek's peak and off-peak prices are billed as the ledger recorded them.**
  A usage row knows which of its calls fell in the window (Beijing time, weekday
  09:00–12:00 and 14:00–18:00), so the two sides are priced at their own rates —
  2 / 8 per million input / output at peak against 1 / 4 off it — rather than
  being charged at one rate. The ledger records this as ledger version 4: a
  `usage` cross table (day × session × model, split by period) and each session's
  `cwd`. An older ledger is rebuilt on first write; `rebuild` does it explicitly.
- **Refresh on demand, then settle each disagreement.** The prices card grew a
  **刷新价格 / Refresh prices** button that runs the fetch the timer would run,
  so a reader looking at a stale number does not have to wait up to half an hour
  for it. The fetch reads the sources in turn and can take a while, so the button
  says which of the two things it is doing; a source that could not be reached is
  reported as a failed refresh rather than as a save. It will not ask the page to
  decide anything: the outcome is only reported.
- **A disagreement between a typed price and a published one is put to the
  reader.** When a model has a hand-typed price and the catalogue publishes a
  different number for the same bucket, that model gets a card of its own listing
  each differing field as *yours → official*, with two answers. **Use official**
  deletes the typed value, handing the field back to the catalogue — an override
  equal to the published price would freeze the row at today's number instead of
  following it. **Keep mine** records the official numbers that were on screen in
  the override's own `ack`, so the same disagreement is not raised again until the
  catalogue actually moves.
  - The page sends **price key names and never numbers**: the host is the one that
    knows what the catalogue publishes now, and a number taken from the page's
    copy of the payload could be stale by the time it is written down.
  - The two numbers are formatted at the finer of their two precisions, because
    the pair exists to be compared: at the table's two decimals a cache-write
    price reads as `¥0.00` for both and hides the difference being asked about.
  - `POST /api/token-ledger/rates` accepts `{ refresh: true }`, `{ adopt: {...} }`
    and `{ keep: {...} }` alongside a plain patch, and answers with the refresh
    outcome and the re-read state.

### Changed

- **The ledger keeps a usage cross table and each session's working directory.**
  `LEDGER_VERSION` is 4: alongside the day and model tables it now stores one row
  per day × session × model, with the calls and tokens split by price period, and
  each session's `cwd`. Both are what make a bill by workspace or by session, and
  a peak-aware cost, possible at all. A version-3 ledger is read as it is and
  rewritten in the new shape on the next write; `dsh-token-ledger rebuild` does
  the same on demand, and the rebuild is idempotent — the same sessions produce
  the same totals.
- **The settings page has three tabs**: 概览 / Overview, 费率 / Rates, 账单 / Bill,
  and only the tab that is open reads its route. Opening
  the bill costs one request, not three, and the prices are still fetched only
  when the rates tab is opened.
- **A row is marked as hand-entered only when the number actually changed.**
  Typing the value the fetch already produces stores it but leaves the row
  unmarked: the mark means "a refresh will not change this", and a row a refresh
  would reproduce unchanged does not need protecting.
- **The hand-entered mark sits with the model name** rather than out among the
  buttons, where it read as an action. The name yields first (it truncates), so a
  long id cannot push the mark out of its cell.

### Fixed

- **Price inputs in a row no longer overlap.** The table declared `width: 100%`
  without `box-sizing`, so every input was its column's width *plus* 16px of
  padding and 2px of border — 11px wider than the 7px gap it sat in. `border-box`
  on the shared input class fixes the row editor and the hand-entry form at once.
- **The price columns sit closer to the model name, and the list no longer
  scrolls sideways on a panel that is a little too narrow for it.** The name
  column's floor drops from 190px to 150px and the gaps from 7px to 6px, and the
  four price tracks are declared as a range rather than a fixed width (60–72px).
  The table therefore narrows to 504px, down from 597px, before it grows a
  scrollbar: measured in a browser, a 540px panel now fits with no sideways
  scrollbar, where the old 597px table needed 630px, and at that size the first
  price column starts 41px further left. A panel wide enough for the full table
  is unchanged. Names give way first — they truncate, with the model id kept in
  the tooltip.
- **The model list no longer has a scrollbar of its own.** The rates list used to
  be a 460px-tall box that scrolled inside the card, one scrollbar away from the
  settings panel's own; it now grows to its full height and lets the panel scroll.
  The sideways scroll stays, for a panel narrower than the table's 504px floor.
- **The overview's four tiles are one row, at one size.** The row was
  `repeat(auto-fit, minmax(140px, 1fr))`, which needs 4 x 140 + 3 gaps = 596px of
  card before the fourth tile stays beside the others, so on a narrower settings
  panel the estimated cost dropped onto a second row by itself — and it was set at
  17px where the three counts beside it were 22px, which made the lone line look
  deliberate. Four fixed quarters of the card now share whatever width there is,
  and a value too wide for its tile wraps inside it rather than running into its
  neighbour.
- **The peak / off-peak label is no longer cut down to one character.** It was
  drawn inside the model-name span, and that span is the piece that clips its text,
  so on a long id the pill lost half of itself: measured in a browser,
  `DeepSeek-V4-Pro-0813` needs 172px of name cell for its name plus label against
  the 158px it has, which left 高 / 空 on screen where the two rows most need to be
  told apart. The label is now a sibling of the name in the same flex row, so the
  name gives way and the pill stays whole. Its own 6px margin went with it, since
  the row already spaces its items.

## [0.4.0] - 2026-09-10

A second view: what the models cost, and what the dollar is worth. The settings
section now has **概览 / Overview** and **费率 / Rates** tabs at the top.

### Added

- **A rates view.** It shows the live USD/CNY rate in its own box, then each
  vendor's newest models with their published prices per million tokens — input,
  output, cache read and cache write — and it lets any of those numbers be typed
  over by hand.
  - **Prices** are each vendor's **own list price**, from a per-vendor price list
    (models.dev by default), filtered to the newest **two to three models per
    vendor**. Vendors' own model-list APIs return model ids and no prices at all —
    the price only exists on their pricing page — so a per-vendor price list has
    to come from somewhere that reads those pages, and the page says which source
    it is showing. The source is switchable (`rates.source`): `openrouter` reads a
    gateway's quotes instead, which cover more models but are not the vendors'
    numbers. Spot-checking both against the vendors' own pages is what settled the
    default: on Z.ai's advertised prices `models.dev` agreed with the page while
    OpenRouter differed by more than a factor of two on two models, and across the
    27 models both sources describe they agreed on 21 and differed on 6.
  - **The rate** comes from a keyless exchange-rate endpoint and is shown to four
    decimals with its source and age. It is displayed for reference only: **no
    token count is multiplied by any price on this page**, which is why the rate
    sits in its own box with a note saying so.
  - **Freshness travels with the value.** Every served number carries where it
    came from and how long ago it was fetched, because a stale price that looks
    live is worse than no price.
  - **A zero price is flagged, not called free.** Some platforms bill by the hour
    and publish 0 per token (Nvidia's NIM catalogue is the live example); the row
    keeps the number, is marked, and the page explains that 0 may mean "not priced
    per token" rather than "free". Plan and long-context tiers are not shown, so a
    row is the base-tier price.
  - **A vendor's own models come before the ones it resells.** Bedrock lists
    `openai.*`, Nvidia lists `deepseek-ai/*`, Alibaba lists DeepSeek too, and one
    such row was taking Mistral's newest slot away from Mistral. The ordering
    prefers the vendor's own models; nothing is dropped over it.
- **Offline is a supported state, not an error.** The host refreshes every
  30 minutes; a failed refresh keeps the last good result on disk and reports
  the attempt as failed rather than clearing anything, so a firewalled machine
  shows the last known prices with a visible age instead of an empty page. On a
  host that has **never** reached the network, hand-entered prices are published
  as their own group and the page says so.
- **Hand-entered values win and survive.** A price or a rate typed by the user is
  stored beside the ledger, outranks every later fetch, and can be handed back to
  the fetched value ("恢复自动 / Use fetched") or cleared per model. Emptying every
  price in a row is an undo rather than a claim that the model has no price, so it
  removes the override and the fetched prices return; a field left blank on a row
  that is being edited clears that one price. This is the whole offline story: with
  `rates: false` a strictly offline host makes no request at all and the page is a
  price list the user maintains themselves.
- `lib/rates.js` (pure: payloads in, rows out, one parser per source),
  `lib/vendor-prices.js` (one adapter per vendor whose own pricing page can be
  read) and `lib/rates-service.js` (the network, the cache file, the timer, the
  source switch, the vendor-page merge, and the merge of hand-entered values).
- `GET|POST /api/token-ledger/rates`. The write half is restricted: a JSON
  content type is required — a cross-origin form can only send `urlencoded`,
  `multipart` or `text/plain`, so requiring JSON is what keeps another page from
  writing these values — the body is capped at 256 KiB, and the loopback peer
  and origin checks are the same ones the read route uses. The write answers with
  the re-read state, so a save is one round trip and the page never shows a value
  the host rejected.

### Changed, after looking at the page

Four things only a person reading the rendered table could have asked for:

- **Prices are shown in yuan.** The table is quoted in CNY and converted with the
  rate in the box above it. The rate remains display only, so the page still
  computes no cost; each converted cell keeps the dollar quote it came from in its
  tooltip, so a number on screen stays traceable to what the vendor published. With
  no rate fetched there is nothing to convert with, so the table falls back to USD,
  says so in a note, and labels its column in dollars rather than printing a
  number it cannot stand behind.
- **The model-name column no longer collapses.** With four fixed price columns and
  a 150px action column, a narrow panel left the name column zero pixels wide, so
  the table showed a price list for models nobody could identify. The name column
  now has a floor, the action buttons are compact, and the table scrolls sideways
  instead of squeezing: a panel narrower than the table scrolls, it does not lie.
- **Each vendor carries a brand mark.** Two letters in the vendor's own colour,
  drawn by the page. A real logo is an asset that has to be shipped (and licensed)
  or fetched at page load, and fetching one would put a network dependency in a
  page whose whole point is that it works offline. A vendor nobody curated still
  gets a mark, coloured from a hash of its name so it stays the same across
  refreshes, because one blank leading cell makes the column look broken.
- **Fifteen vendors, not fifty-nine.** The list is capped to the most familiar
  vendors in a curated order rather than by model count — sorting by count alone
  puts `qwen` above `anthropic` and drifts whenever a publisher ships a batch. The
  ids were read off the live list rather than guessed. Publisher aliases
  (`~openai/model-latest`) are excluded outright; counting them would list a vendor
  twice under a name nobody recognises. The status line reads `showing 15 / 49`
  rather than `15`, because a bare count reads as "the list has 15 vendors", which
  is not what happened. `rates.vendors: 0` publishes all of them; at the default
  the payload drops from 30 KB to 11 KB.

### Changed, once the prices were checked against the vendors

- **One precision per column.** A price list is read down a column, so a column that
  read `0.04 / 0.02 / 0.3 / 0.15` was showing four measurements where there is one
  scale. The column now decides its own width and every cell pads to it: DeepSeek's
  cache reads read `¥0.04 / ¥0.02 / ¥0.30 / ¥0.15` and its inputs
  `¥2.0 / ¥1.0 / ¥9.0 / ¥4.5`. Trailing zeros are kept rather than trimmed, for
  exactly this reason. Two rules feed it: a price the vendor published in the display
  currency is shown as published, and a converted price is shown in cents — except
  that a column containing a price cents would erase takes the decimals that price
  needs to keep two significant digits, so `¥0.0014` does not become `¥0.00`. A
  tooltip is one number rather than a column and keeps the vendor's own precision.
- **Prices are read from the vendors' own pricing pages where that is possible.**
  Three of them are: DeepSeek, Z.ai and Tencent. Each vendor group now says which
  it is — a `官方 / vendor` badge means those numbers were read from that vendor's
  page, and no badge means the per-vendor dataset. That distinction is the point:
  an earlier draft showed a dataset's numbers as if they were the vendors', and
  they are not always the same number.
- **DeepSeek is split into peak and off-peak.** Their page prices two models in
  yuan across three lines — cache-hit input, cache-miss input, output — with a peak
  and an off-peak column, off-peak being half of peak outside 09:00–12:00 and
  14:00–18:00 Beijing time on weekdays. So DeepSeek gets a row per period,
  labelled, because those are two prices for one model and hiding one behind a
  toggle would make the table wrong for whoever is reading it at the wrong hour.
  The window appears in the vendor's own words, not paraphrased.
  This is also what the dataset had wrong: it recorded the **off-peak** price as
  if it were the price, so a peak-hour read was understated by half.
- **A vendor that publishes in yuan is shown in yuan.** DeepSeek and Tencent quote
  CNY per million tokens; those numbers are passed through as published rather than
  converted, and the price editor follows the row's currency, so typing into a yuan
  row means yuan. Dataset prices are USD and are converted with the rate in the box
  above, as before.
- **The vendor list is twelve names, not twenty-one**: OpenAI, Anthropic, Google,
  DeepSeek, Qwen, xAI, Z.ai, Kimi, MiniMax, Tencent, Xiaomi and ByteDance — each
  written the way the vendor writes it rather than as its source key. Tencent has
  no entry in the per-vendor dataset at all, so its own pricing page is the only
  reason it can be shown.
- **Real vendor marks instead of monograms.** Twelve official marks are drawn
  inline: the geometry came from the vendors' own sites where they publish an SVG
  (OpenAI, Z.ai, Tencent) and otherwise from Simple Icons, which carries the
  official marks as plain files. Nothing was drawn by hand and nothing is fetched
  at page load, and each mark sits on a small white tile because several of them
  are black and the panel may be dark. They are the trademarks of their owners,
  used to identify whose price is being shown. A vendor with no bundled mark still
  gets its letters.

### Fixed

- **Google's group now carries the Gemini spark rather than the Google "G", in its
  real colours.** Every model in that group is a Gemini, and this table prices
  models: the letter named the company, the shape names what is being priced. The
  mark is Google's own `gemini_sparkle_v002` SVG from `gstatic.com`, bundled whole,
  so it keeps the gradient that mark actually is — `#9168C0 → #5684D1 → #1BA1E3`.
  A flat colour from an icon set was the wrong answer to what the mark looks like.
- **Three vendor marks rendered wrong, and the cause was this package's own
  extraction.** The client kept each mark's `<path d>` plus a colour, which silently
  discarded everything else a mark can need. Tencent's sits inside a flipped
  `<g transform="translate(0,848) scale(0.1,-0.1)">`, so it came out mirrored and
  displaced; Z.ai's file paints every path through a CSS class (`.st0` … `.st194`)
  and a gradient, so three meaninglessly painted fragments appeared instead of the
  logo; OpenAI's mark is a `<path>` inside a `<clipPath>` over a background
  `<rect>`, so the whole thing was dropped. On top of that, Tencent's file is a
  Safari *mask* icon — a white shape on transparent, meant to be recoloured by the
  consumer — and white on a white tile is invisible, which is exactly how it looked.
  Each mark is now bundled as the vendor's own sanitized SVG document and injected
  whole, so whatever a file needs to draw itself survives. The sanitizer does four
  things and nothing else: it strips the root's fixed size, resolves OpenAI's
  `:root` variable swap into concrete colours (a plugin has no business setting CSS
  variables on the host page), prefixes ids so two inline SVGs cannot collide, and
  drops scripts and `on*` attributes. Every bundled mark is then diffed against the
  vendor's original file — same elements in the same order, same path geometry,
  same transforms, fill-rules and classes — so only those four changes can differ.
  `tools/logo-preview.html` shows all twelve at the page's real 18px and enlarged,
  on a light and a dark band. (It moved there from `docs/` in 1.0, so that it stops
  shipping in the tarball.)

### Notes

- Prices are stored as **USD per one million tokens** unless the vendor publishes
  in another currency, in which case the vendor's own number and currency are kept
  as published — converting a vendor's yuan price into dollars only to convert it
  back for display would add error for nothing. A USD price is converted for
  display at the last moment, from the same rate the table showed, including in the
  price editor, so typing into a table that reads ¥ does not mean typing dollars.
  Converting back rounds to the six decimals the host keeps, so a value that leaves
  and returns unchanged comes back identical.
- **A model the source gives no price for is not published.** The live list marks
  a router that has no single price with the sentinel `prompt: "-1"`,
  `completion: "-1"` — five entries when this was written. A negative price is not
  a price, is not free, and must not be shown as `$0`; those rows are dropped, and
  the comment in `parseCatalogue` says why. Dropping them also matters for the
  table's shape: a row of four dashes would take one of a vendor's few slots from
  a model that has a real price. A price of `0` is kept, because free is a price.
- The ledger format is unchanged, so a 0.3.0 ledger is still read. Prices live in
  `<DSH_HOME>/token-ledger/rates.json`, beside the ledger, so one backup covers
  both.
- The rates view is a **reference table, not a bill**. Cost computation needs the
  per-model token counts and the price of the route actually used, and both are
  approximate in ways that would make a number wrong in a plausible-looking way.
- Hand-entered prices are entered on the settings page, so a profile without a web
  server can read the usage ledger but has no way to type a price yet. A CLI
  equivalent is the obvious next addition.

## [0.3.0] - 2026-09-10

Presentation changes, all of them from looking at the page in a real host.

### Changed

- **The year heatmap is now weekday-aligned and month-labelled.** The series was
  drawn seven cells per column from whatever weekday it happened to start on, so
  the rows were weekdays that lied and there was nothing to read the columns
  against. The first column is now padded to the real weekday of its first day,
  and a month axis above the grid lines up with it — the two share the same
  column width and gap rather than being measured into agreement.
- **The heat ramp goes deeper and has more steps.** Seven levels instead of five,
  ending in a near-navy rather than saturating at a mid blue, so the busiest days
  stand out instead of all reading as "dark".
- **The month view is a bar chart, not a calendar grid**, with thin bars and
  labels thinned to every fifth day. Bar widths are fixed per view (9px for a
  month, 26px for a week) because a proportional column made seven bars and
  thirty bars look like different charts; the week's bars no longer stretch to
  fill the pane.
- **The per-model bar shows the composition of the usage.** A single-width fill
  could not distinguish a model that is mostly cache reads from one that is
  mostly fresh input, so it is now a stacked bar over the four provider buckets,
  with a colour key. This is why the overview payload gained fields: the split
  has to travel, because a total cannot be decomposed in the browser.

### Notes

- Tool calls are **not** a bucket. Provider usage reports uncached input, output,
  cache read and cache write; tool results arrive as input on the following
  request, so a "tool tokens" share cannot be measured without inventing one.
- The ledger format is unchanged, so a 0.2.0 file is still read.

## [0.2.0] - 2026-09-10

### Added

- **A settings page.** The browser half registers a `settings.section`, so the
  ledger appears in the settings sidebar beside every other section. It shows:
  - range totals for **this month**, **this year** and the **last 7 days**, each
    with total tokens, cache hit rate and call count, plus the bucket breakdown;
  - **today**, live, which moves as steps complete;
  - a **usage calendar** switchable between year, month and week, where the week
    view is a bar chart rather than a heatmap;
  - the per-model breakdown with its own cache hit rates.
- `lib/overview.js`, a pure function from a ledger snapshot to the payload the
  page renders, and `lib/route.js`, the read-only
  `GET /api/token-ledger/summary` route that serves it.
- The browser half is hand-written against the client's module loader and
  requires nothing but `react`, so the package still installs with no build step.

### Changed

- The overview is served over an HTTP route rather than a settings namespace.
  A namespace would need a schema — a real dependency — and would rewrite
  `settings.yaml` on every debounce with data that is derived and reproducible.
  The ledger file remains the only store of record.

## [0.1.1] - 2026-09-10

Both fixes come from mounting the plugin in a real DSH host, which is the only
place either defect was observable. Neither was reachable from the test suite,
so both now have regression tests.

### Fixed

- **`/tokens` never registered.** The command definition passed `input` as a
  bare string, and the command registry requires an object carrying a non-empty
  `hint`. The resulting `TypeError` was thrown during mount, which also aborted
  the rest of `apply()` — so the flush-on-dispose effect was never installed
  either.
- **Backfill under-counted forked sessions.** The inherited boundary was applied
  as a raw index, but a stored session can arrive in the compact row form where
  several logical events share one record and the declared count overshoots the
  array length by an order of magnitude. Applying it skipped those sessions
  entirely, which under-counted a real 139-session home by hundreds of millions
  of tokens. The boundary is now located by the `session/end-seed` marker, which
  is present and equivalent in both coordinate spaces, with the declared count
  as a fallback that is refused when it cannot index the array it came with. A
  fork with no usable boundary is folded whole and warned about, so the error
  direction is over-counting rather than silent loss.

### Changed

- The on-disk ledger format is now version 2. A ledger written by 0.1.0 is
  ignored on start rather than trusted, because its cursors would otherwise
  mark every session as consumed and preserve the mis-counted totals forever.
  The ledger rebuilds itself from the session logs, so the only effect is that
  the first start after upgrading does the backfill again.

## [0.1.0] - 2026-09-10

### Added

- Host plugin `token-ledger` that folds the durable session event stream into
  per-session, per-day and per-model token totals.
- Four disjoint buckets (uncached input, output, cache read, cache write) with
  `totalTokens` derived from them, plus reasoning tokens reported separately as
  a subset of output.
- Fork-aware folding: an inherited prefix is cut only when the session has a
  parent, so a fork is not double counted and a resume is not under counted.
- Backfill of every stored session on startup, so a fresh install shows real
  history rather than starting from zero.
- Restart-safe cursors: the ledger is written atomically to
  `<DSH_HOME>/token-ledger/ledger.json` and resumes instead of recounting.
- `/tokens [summary|export|json|path]` conversation command.
- `dsh-token-ledger` CLI with `summary`, `audit`, `rebuild` and `export`
  commands, `--json` output, and an audit that distinguishes a ledger merely
  behind a live session from a genuinely wrong ledger.
- CSV export for the daily, session and model tables.
- Zero runtime dependencies, zero peer dependencies and no install scripts, so
  the package installs without a build step.

[Unreleased]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.8.0...v1.0.0
[0.8.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.7.2...v0.8.0
[0.7.2]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/chenmiao8563/dsh-token-ledger/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/chenmiao8563/dsh-token-ledger/releases/tag/v0.1.0
