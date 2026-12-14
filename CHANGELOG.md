# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries from 4.1.0 onward are generated from commit subjects by `npm run changelog:draft`.
4.0.0 and 3.0.0 predate that and stay as written.

## [6.2.6] - 2026-12-14

### Chores

- Bump setup-node and login-action
- Package updates

## [6.2.5] - 2026-12-07

### Chores

- Package updates
- Data update (Remove marquee locations & ind_id/tha_th lang)
- Package updates

## [6.2.4] - 2026-11-24

### Chores

- Package updates & glob override for audit fix
- bump docker/login-action

## [6.2.3] - 2026-10-30

### Fixed

- Run MongoDB 9.0 in CI and tests

## [6.2.2] - 2026-10-30

### Fixed

- Biome config updated for new version

### Chores

- Remove package override

## [6.2.1] - 2026-10-30

### Chores

- Package update
- Data update
- Data update

## [6.2.0] - 2026-10-19

### Added

- A few bug fixes & limit cooldowns between 1 & 2880
- Clean up the stat block some to better fit mobile

### Fixed

- Correct copied or wrong option descriptions and typos, and set minimums on poll vote and arenarank hops
- Treat a missing payout offset as unknown instead of UTC+0, and stop saving the guess
- Await the roster reply and fall back to the channel stat results
- Make copy's permission and empty-source checks work, keep time_until in UTC, and accept any usable flag
- Detect zetas and omicrons from the game's tier flags, and store omicronMode
- Reject triggering an unknown event, and use guildUnitStats' zetas

### Refactoring

- Split run() into twlist and settings handlers, and share the autocomplete unit list
- Split processShardPatron into collect, build, send and commit steps
- Split run() into lookup and display steps, and share one reply embed
- Split run() into per-subcommand handlers and lift its nested helpers
- Split run() into fetch, stat and roster steps
- Clean up wording for command opts
- Split run() into per-subcommand handlers and lift its nested helpers
- Split processAWChanges into per-setting handlers

## [6.1.2] - 2026-10-15

### CI

- Pin actions to SHAs, publish GitHub releases, and harden checkout and install

## [6.1.1] - 2026-10-12

### Fixed

- Seed data without the app logger so an empty mount can be filled
- Classify subjects with leading whitespace, and list 5.0.0's breaking change

## [6.1.0] - 2026-10-12

### Fixed

- Render the footer option in the description so timestamps display

### Refactoring

- Log the data seed through the app logger

### Chores

- Package update + npm audit fix

## [6.0.0] - 2026-10-05

### Breaking changes

- Store only updatedAt and expire cached game data with TTL indexes

### Fixed

- Save only changed fields so concurrent writers stop rolling each other back
- Flag datacrons from sets rotated out of the game data as expired

### Refactoring

- Store only updatedAt and expire cached game data with TTL indexes

### CI

- Add job timeouts and weekly Dependabot updates for GitHub Actions

### Chores

- Change the timeout to stop breaking sometimes

## [5.1.1] - 2026-10-05

### Chores

- Package update + partial npm audit fix
- Data update

## [5.1.0] - 2026-10-05

### Fixed

- Refresh the zeta/omicron list with the data files, and index it by skill id
- Serialize same-guild events, bound sends, scope user writes to owned fields
- Check msg watchers every minute, send once per reset, stop rolling back arena markers
- Skip msg-type fetches until reset, stop rolling back arena markers

### Performance

- Store and compare only the tracked roster fields in rawPlayers
- Give each worker only its own members, and compare rosters on tracked fields
- Send alert DMs without a per-watcher user fetch on every tick
- Fetch at supporter priority so ticket checks don't queue behind guildsUpdate

## [5.0.1] - 2026-09-27

### Added

- Auto-remove old raw entries from the db too

### Fixed

- Possible race issue with guild configs

## [5.0.0] - 2026-09-27

### Breaking changes

- Remove welcome and leave messages

### Fixed

- Buncha little cleanups and small fixes
- Old records not expiring, and remove unused fields

### Refactoring

- Move patreon guild config cleanup from event to schedule

### Chores

- Package updates

## [4.8.0] - 2026-09-23

### Fixed

- More work towards reliable arena alerts
- scale the queue estimate by in-flight, not the limit
- Add rolling window and wait counts to /status
- stop backing off on latency, report the estimate instead

### Refactoring

- export queueEstimate as a gauge, drop the degraded alarm

### Chores

- Reduce log spam / duplication from shard refreshes

## [4.7.0] - 2026-09-14

### Added

- Adjust swapiserve limits some more, adding the limits in .env
- learn a ceiling from recentPeaks instead of sawtoothing
- Log additional changes & add bounds env vars

## [4.6.0] - 2026-09-11

### Added

- Generate the changelog based on commits
- Add more logging support throughout services & bot

### Fixed

- parse env booleans instead of coercing them
- Log every missed guild fetch member

### Refactoring

- Rename .env.example to example.env

## [4.5.0] - 2026-09-07

### Added

- Massive comment overhaul, with some fixes

### Fixed

- Datacron command breaking on long msg
- Update biome to include ./test/ but ignore any types

### Chores

- Clean up some logging when unable to get response
- Data update

## [4.4.0] - 2026-09-03

### Added

- localize unit pickers to the user's swgohLanguage

## [4.3.0] - 2026-09-01

### Added

- Update packages, shrink build & replace async package locally

## [4.2.1] - 2026-08-28

### Refactoring

- Move guildConf defaults to a schema file

### Chores

- Don't crash if shard status port already taken

## [4.2.0] - 2026-08-26

### Added

- Add health endpoint into the shardManager

### Chores

- Add restore script & update backup script
- Update the mongo backup & remove unused config key

## [4.1.0] - 2026-08-24

### Added

- Move counter updaters into dataUpdater, and cleaned up extra files

### Documentation

- Add 4.1.0 changelog

## [4.0.0] - 2026-08-21

Roughly seven months and 382 commits since the 3.0.0 baseline, so this is a curated summary rather
than a complete list.

### Breaking changes

Read these before upgrading; each needs an action.

- **Configuration moved to environment variables.** `config.js` is gone. Copy `example.env` to
  `.env` and fill it in; the Zod schema in `config/config.ts` fails at startup, naming the missing
  variable. (That file shipped as `.env.example` in 4.0.0 and was renamed later.)
- **The `users` collection changed shape, and ally codes are numbers rather than strings.** Existing
  databases must be migrated before starting 4.0.0. Run all three, in this order, since each reads
  the shape the previous one produces:
  ```bash
  node --env-file=.env scripts/allycodeToAllyCode.ts       # field rename: allycode -> allyCode
  node --env-file=.env scripts/migrateAllyCodeToNumber.ts  # "123456789" -> 123456789
  node --env-file=.env scripts/migrateArenaPlayers.ts      # accounts -> flat number array
  ```
  The last one also introduces `primaryAllyCode` and moves embedded arena player data out to a
  dedicated `arenaPlayers` collection. Back the database up first; `scripts/MONGO_BACKUP_SCRIPT.sh`
  is there for it.
- **`eventServe` speaks plain HTTP instead of socket.io.** The dependency is removed outright, so
  any external client of that service must be updated; the bot's own client was.
- **`/need` takes one `faction` option instead of two `faction_group_N` options.** The single option
  is autocompleted and covers all 53 generated faction categories rather than a capped list. Saved
  invocations of the old form will not carry over.
- **`/userconf` lost its duplicate `arenaalert` subcommand**, and `/arenawatch`'s options were
  reworked. Configure arena alerts through the remaining path.
- Any deployment upgrading from 3.x must run `npm run deploy` once, since several command
  signatures changed.

### Added

- **swapiServe**: a local queueing reverse proxy that every comlink request now passes through, from
  the bot shards, `dataUpdater`, and its mod workers. Five priority tiers each hold a reserved share
  of capacity, so the once-a-minute arena payout tick cannot be starved or head-of-line blocked by
  bulk work. An AIMD governor adapts the concurrency limit and rate per backend rather than relying
  on fixed pool sizes, and a `/status` endpoint exposes the metrics. Previously `modules/swapi.ts`
  opened four independent pools with nothing tracking the total across processes, so the upstream
  rate limit was regularly overshot.
- **Live refresh of `data/*.json`**: `modules/dataRefresh.ts` polls file mtimes every 15 minutes and
  reloads in place once the newest write has settled for 2 minutes, so a nightly `dataUpdater` run
  reaches the running bot without a restart. Previously `/mods` served mod recommendations frozen at
  process start, because `characters.json` is rewritten every cycle while `data/constants/units.ts`
  loaded it once at boot.
- **Container deployment**: one image (`ghcr.io/jmiln/swgohbot`) running the bot, `eventServe`, and
  `swapiServe` as three independently managed containers, published to GHCR by CI on tag push.
  Includes `Dockerfile`, `docker-compose.yml`, and a CI workflow that lints, type checks, tests, and
  smoke-tests the built image before anything is published.
- **Datacron support**: `/datacron` and `/mydatacrons`, backed by a hybrid store that keeps set
  structure in `data/datacrons.json` and localized text in MongoDB.
- **PvP counters**: `/counter`, with its own ingestion pipeline.
- **New commands**: `/strike`, `/arenahist` (a patreon rank-history chart), and `/info cmdstats`,
  backed by new command-usage tracking. The command count is now 49.
- **Arena payout history**, kept per player, which is what `/arenahist` reads. `/myarena` now shows
  time until payout, and `/showconf` renders as a formatted embed.
- **Generated faction names**: `factionNames.json` replaces the hand-maintained `factionMap.ts`,
  covering 53 categories across 14 languages instead of 38 English-only pairs.
- **Autocomplete** on ally codes, event names, faction names and several other options.
- **Operational scripts**: `scripts/verifyIndexes.ts` (`npm run indexes`),
  `scripts/MONGO_BACKUP_SCRIPT.sh`, and the two ally-code migrations above. Husky pre-commit hooks
  run lint, type check and tests.
- `GET /health` on `eventServe`, for the container healthcheck.
- `SWAPI_SERVE_HOST` and `SWAPI_SERVE_CONTROL_SECRET`. The first sets the bind address, which
  containers must widen from loopback; the second guards the `/backend/<url>/drain|enable|set-limit`
  control routes, whose only protection until now was that loopback bind.

### Changed

- TypeScript now runs with `strict: true`, completing the migration begun in 3.0.0.
- `config/config.ts` no longer treats a missing `.env` file as fatal. Container runtimes supply
  configuration as environment variables without creating a file, and the Zod schema still fails
  loudly, by name, when a required variable is absent either way.
- The three API map files (`modMap`, `unitMap`, `skillMap`) are refreshed on the shared
  `dataRefresh` cadence rather than on a private 6-minute interval inside `modules/swapi.ts`.
- Arena rank fetching is one batched `arenaTick` cycle instead of the separate `getRanks` and
  `shardRanks` paths, with real dirty-tracking so unchanged players are not rewritten.
- `dataUpdater`'s database cleanup is opt-in behind `--cleanup`, so a manual run can no longer
  delete data by accident; the scheduled crontab line passes it explicitly. Phase flags
  (`--force-gamedata`, `--skip-mods`) make partial runs practical.
- The external campaign and store files are fetched from `Kidori78/swgoh-json-files` on every run,
  with `data/swgoh-json-files/` kept as an offline fallback cache. It was a git submodule pinned at
  2024-03-07, so the first run after the switch corrected `charLocations.json`.
- Ability costs are generated into MongoDB from `gameData.recipe` rather than read from a static
  file. This fixed a double-count and a factor-of-ten typo: of 1939 abilities, 583 were corrected
  downward and 350 ship abilities gained a cost they never had.

### Removed

- `socket.io`, along with the `eventServe` transport that used it.
- The `Bot` god-object. Mongo, the cache, languages, `swgohAPI`, `patreonFuncs`, the slash-command
  list and the handlers were each decoupled from it first, and it is now unused.
- The `data/swgoh-json-files` git submodule, replaced by the runtime fetch above.
- Seven dead or superseded data files: `catMap.json`, `timezones.json` (superseded by `Intl`),
  `missions.json`, `resources.json`, `emoteIDs.ts` (a duplicate of `emoteStrings.ts`),
  `abilityCosts.json`, and `factionMap.ts`. The removed v2 `resources` and `missions` commands took
  their `COMMAND_RESOURCES_*` strings in all three languages with them.
- `fetchWithRetry`, `createRetryBudget` and `isNonRetryableFetchError` from `modules/swapi.ts`, plus
  the mod worker's separate retry loop, which would have stacked multiplicatively. Retry is
  `swapiServe`'s job now.

### Fixed

- `swapiServe` never started under pm2 while reporting `online`, because the entry-point guard
  tested `process.argv[1]`, which pm2 replaces with its own wrapper path. Every client silently fell
  back to direct comlink calls.
- `dataUpdater` stopped running nightly: `pm2` resolves only through an fnm per-shell path that
  cron's `PATH` cannot see, so the scheduled line had been failing silently. Cron now invokes `node`
  by absolute path.
- Arena payout warnings and results self-heal a dropped tick within their window, instead of being
  lost to an exact-minute check.

## [3.0.0] - 2026-01-14

### Changed

- Full migration from JavaScript to TypeScript, run natively via Node's type stripping with no build
  step, alongside an overhaul of the slash command structure.
