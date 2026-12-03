# Changelog

## [2.7.3](https://github.com/tammersaleh/calendar-sync/compare/v2.7.2...v2.7.3) (2026-11-05)


### Bug Fixes

* **release:** migrate cask post-install hook to install_steps ([b3e599b](https://github.com/tammersaleh/calendar-sync/commit/b3e599bd18c1b1ee9d34268c38dcd180a0fb3cc6))

## [2.7.2](https://github.com/tammersaleh/calendar-sync/compare/v2.7.1...v2.7.2) (2026-10-09)


### Bug Fixes

* resolve same-tuple mirror collisions instead of dropping one (B40) ([5f6b1dd](https://github.com/tammersaleh/calendar-sync/commit/5f6b1dd4704611d36acb13285f6790b5b4a3b491))

## [2.7.1](https://github.com/tammersaleh/calendar-sync/compare/v2.7.0...v2.7.1) (2026-08-13)


### Bug Fixes

* never reverse-propagate a recurring parent's series anchor (B38) ([6ddba55](https://github.com/tammersaleh/calendar-sync/commit/6ddba55ea275cae33d869deff4a8c785423e5ed8))

## [2.7.0](https://github.com/tammersaleh/calendar-sync/compare/v2.6.3...v2.7.0) (2026-08-10)


### Features

* add per-feed force_all_day_busy to mark imported all-day events Busy ([f594098](https://github.com/tammersaleh/calendar-sync/commit/f594098ad2560527c64ed59f899f47b9a3ed7d74))

## [2.6.3](https://github.com/tammersaleh/calendar-sync/compare/v2.6.2...v2.6.3) (2026-07-27)


### Bug Fixes

* send normalized enums in reverse patches, not raw (B37) ([4cc9da5](https://github.com/tammersaleh/calendar-sync/commit/4cc9da563f38a3fe46eead5b2264283ab5616764))

## [2.6.2](https://github.com/tammersaleh/calendar-sync/compare/v2.6.1...v2.6.2) (2026-07-27)


### Bug Fixes

* apply settings.log_level and log_format to the logger (B30) ([dc25d82](https://github.com/tammersaleh/calendar-sync/commit/dc25d8293c7bc90b3a0075450ab5664d15cc174d))
* fail closed when gws truncates a paginated list (B28) ([b2f8a9a](https://github.com/tammersaleh/calendar-sync/commit/b2f8a9a5b774c02283d49bf721123a103f9273a7))
* never reseed or blank a valid target syncToken (B28) ([361afa4](https://github.com/tammersaleh/calendar-sync/commit/361afa4dbedcf0ed3379d91ffdbac2b7de436543))
* propagate mirror-side recurring edits instead of reverting them (B29) ([c67d027](https://github.com/tammersaleh/calendar-sync/commit/c67d02779b336891e32becb061f436ba3f79bd6a))

## [2.6.1](https://github.com/tammersaleh/calendar-sync/compare/v2.6.0...v2.6.1) (2026-07-09)


### Bug Fixes

* import feeds on the tick path only, not FullSync (B26) ([bbb8fcd](https://github.com/tammersaleh/calendar-sync/commit/bbb8fcd545d2a73bd5170c35d9d32c74e7ae9b52))

## [2.6.0](https://github.com/tammersaleh/calendar-sync/compare/v2.5.2...v2.6.0) (2026-07-09)


### Features

* import iCal feeds into a calendar via [[feeds]] ([161f742](https://github.com/tammersaleh/calendar-sync/commit/161f742cd7c1f8fcbd075c519ff5db13b79bdaaa))

## [2.5.2](https://github.com/tammersaleh/calendar-sync/compare/v2.5.1...v2.5.2) (2026-06-15)


### Bug Fixes

* run gws in a writable scratch dir so daemon deletes don't fail ([d542bc8](https://github.com/tammersaleh/calendar-sync/commit/d542bc88bdb2a49cc8428c10d1e587604b505686))

## [2.5.1](https://github.com/tammersaleh/calendar-sync/compare/v2.5.0...v2.5.1) (2026-06-09)


### Bug Fixes

* locate recurring mirror instances by id, not originalStart filter ([5b77076](https://github.com/tammersaleh/calendar-sync/commit/5b770763e65d8ae91972d828580cf75bf2d00dfd))

## [2.5.0](https://github.com/tammersaleh/calendar-sync/compare/v2.4.0...v2.5.0) (2026-05-07)


### Features

* B17 Phase 2 propagate mirror-only recurring instance overrides ([8e05592](https://github.com/tammersaleh/calendar-sync/commit/8e05592512ad3e40ee7206b0e63b3cd208ba97de))

## [2.4.0](https://github.com/tammersaleh/calendar-sync/compare/v2.3.0...v2.4.0) (2026-05-05)


### Features

* B17 target-syncToken for sub-tick target-edit propagation ([1213ec5](https://github.com/tammersaleh/calendar-sync/commit/1213ec52563dcdc14265f1a0a98dc1f11650bc4a))


### Bug Fixes

* don't advance target syncToken when inventory is missing ([ad6dfda](https://github.com/tammersaleh/calendar-sync/commit/ad6dfda352b479ff9e21bcfbd697d77941f554d9))
* don't shadow recurring parent in inventory on inherited target-delta ([fe7e37d](https://github.com/tammersaleh/calendar-sync/commit/fe7e37dcec8e7a9660043d5c0517371d4c8338a3))
* emit skip(source_orphan) for non-recurring target-delta 404 ([f44b5f0](https://github.com/tammersaleh/calendar-sync/commit/f44b5f0f2398faf6dcd1357dfc6fdb1d9057656f))
* tolerate transient read errors in target-delta classify ([dd05b71](https://github.com/tammersaleh/calendar-sync/commit/dd05b71cba8f22560fe3972789afddf5173adf04))
* trigger fast-track FullSync on target-token 410 GONE ([bf78fcc](https://github.com/tammersaleh/calendar-sync/commit/bf78fcc96c1dee2d4f77b640fe90b1e5c0b1a739))

## [2.3.0](https://github.com/tammersaleh/calendar-sync/compare/v2.2.0...v2.3.0) (2026-05-05)


### Features

* PatchEvent type for explicit-clear merge patches ([58cf918](https://github.com/tammersaleh/calendar-sync/commit/58cf9186c6c851ea23fec834a5cc1ef139d09c33))


### Bug Fixes

* --timeout bounds the full command, not just the run loop ([de9d585](https://github.com/tammersaleh/calendar-sync/commit/de9d585b36d558f636f6d468f32b68b147685af6))
* address final-review findings on correctness pass ([1da8227](https://github.com/tammersaleh/calendar-sync/commit/1da8227e19d0c41749132366574daa26e741badc))
* clear stale syncToken on FullSync when Google omits nextSyncToken ([40127c3](https://github.com/tammersaleh/calendar-sync/commit/40127c3b0c0cf1fcc9c2699183f9f93c42a1c8e1))
* degrade empty-fields propagate to stale_bookkeeping ([a788716](https://github.com/tammersaleh/calendar-sync/commit/a7887169c1987f366d38be06e2f2c79baae7991d))
* degrade empty-fields propagate to stale_bookkeeping in recurring handler ([50b2072](https://github.com/tammersaleh/calendar-sync/commit/50b2072f0dc6fd479e74932b754295f26f013894))
* install plist handles relative paths and XML metacharacters ([e287f97](https://github.com/tammersaleh/calendar-sync/commit/e287f9779fbb56180997f563677c9d74b0e422cd))
* respect [[pairs]].time_zone for all-day mirrored events ([569a0a8](https://github.com/tammersaleh/calendar-sync/commit/569a0a80d679eb3afcdfa08441b0e40ee4d38206))
* retry rate-limited and backend gws calls per SPEC ([0a96539](https://github.com/tammersaleh/calendar-sync/commit/0a96539b4ad083a47a6e1a818fce6982643a0695))

## [2.2.0](https://github.com/tammersaleh/calendar-sync/compare/v2.1.9...v2.2.0) (2026-05-05)


### Features

* add CalendarRef type for string-or-table source/target ([cf31634](https://github.com/tammersaleh/calendar-sync/commit/cf31634ca9087762ab5d3775c1d5a17eb63d1fe4))
* bounce launchd agent on brew upgrade via cask postflight ([24c88b6](https://github.com/tammersaleh/calendar-sync/commit/24c88b6dc4835f4f323533a41fe2fc08e66c2d69))
* match calendar refs against summaryOverride and dataOwner ([5ba12ec](https://github.com/tammersaleh/calendar-sync/commit/5ba12ec64dc60566cc26996fe048e842a2b04afb))
* resolve summary-form calendar refs via CalendarListList ([9f43556](https://github.com/tammersaleh/calendar-sync/commit/9f43556ff4fef990146664ff178da6e0d5d6bbd8))
* validate CalendarRef summary/account union rules ([6f3e0f2](https://github.com/tammersaleh/calendar-sync/commit/6f3e0f231ce5859ff77839fc71591de0ffb64a7d))


### Bug Fixes

* address F2 review findings ([8d278ff](https://github.com/tammersaleh/calendar-sync/commit/8d278fff7bff91c39a3b2d4b29b12f227c3622cb))
* clear stale union state in CalendarRef unmarshalers ([277b169](https://github.com/tammersaleh/calendar-sync/commit/277b1695d4cb74c239a5fc8691afe55a2fe1d6fd))
* honor account on single-summary-match for CalendarRef ([b5b27d3](https://github.com/tammersaleh/calendar-sync/commit/b5b27d3bf6e207edbc23012e19f5712929339e3d))
* type-assert inline-table fields in CalendarRef.UnmarshalTOML ([00c7c09](https://github.com/tammersaleh/calendar-sync/commit/00c7c09293f1f2557e72c23da5b2f0d3f0617371))

## [2.1.9](https://github.com/tammersaleh/calendar-sync/compare/v2.1.8...v2.1.9) (2026-05-04)


### Bug Fixes

* preserve post-write mirror parent across recurring-handler errors ([3bf1a45](https://github.com/tammersaleh/calendar-sync/commit/3bf1a45404db1364dfe8c8d11fa5016bc1e95b22))

## [2.1.8](https://github.com/tammersaleh/calendar-sync/compare/v2.1.7...v2.1.8) (2026-05-04)


### Bug Fixes

* detect source-mirror divergence with clean stored bookkeeping ([6d60f58](https://github.com/tammersaleh/calendar-sync/commit/6d60f5806e8f9cbe0b6c1b4ad53b47a8b6cb4da4))

## [2.1.7](https://github.com/tammersaleh/calendar-sync/compare/v2.1.6...v2.1.7) (2026-05-04)


### Bug Fixes

* revive cancelled mirror when source is syncable ([5f235cc](https://github.com/tammersaleh/calendar-sync/commit/5f235cc0161f13c0e626625393c88deb82dc3e40))

## [2.1.6](https://github.com/tammersaleh/calendar-sync/compare/v2.1.5...v2.1.6) (2026-05-04)


### Bug Fixes

* carry on through 410/404 in classify deleteOrSkip path ([f45f97d](https://github.com/tammersaleh/calendar-sync/commit/f45f97d78e050ddec9778a8afe14a6c2e0945ba1))

## [2.1.5](https://github.com/tammersaleh/calendar-sync/compare/v2.1.4...v2.1.5) (2026-05-04)


### Bug Fixes

* tolerate transient per-event read errors in classify loop ([e0d459a](https://github.com/tammersaleh/calendar-sync/commit/e0d459a11ed5449b39296c4c9d5a7a369d49f39a))

## [2.1.4](https://github.com/tammersaleh/calendar-sync/compare/v2.1.3...v2.1.4) (2026-05-03)


### Bug Fixes

* skip inherited recurring-instance mirrors in BuildInventory ([7651500](https://github.com/tammersaleh/calendar-sync/commit/7651500777afff85a1bc8681fd3cf30084977f2d))

## [2.1.3](https://github.com/tammersaleh/calendar-sync/compare/v2.1.2...v2.1.3) (2026-05-03)


### Bug Fixes

* route inherited recurring-instance mirrors through bootstrap source-wins ([ce40e88](https://github.com/tammersaleh/calendar-sync/commit/ce40e88765f455b46c2e9d75213b5a56e16363c6))

## [2.1.2](https://github.com/tammersaleh/calendar-sync/compare/v2.1.1...v2.1.2) (2026-05-03)


### Bug Fixes

* normalize transparency/visibility in ManagedFieldsFromEvent for stable checksums ([73f5586](https://github.com/tammersaleh/calendar-sync/commit/73f55866d8ffded130cc4134df6534adbb70f306))
* route any drift during migration to source-wins, not propagate ([2e0c8cc](https://github.com/tammersaleh/calendar-sync/commit/2e0c8ccd8d2d5aa0d7ab388059f932afe795026a))
* use DriftedFieldNames-based comparison for migration drift recompute ([38edf23](https://github.com/tammersaleh/calendar-sync/commit/38edf2381255b97a6a3417762d247599b0bd5914))

## [2.1.1](https://github.com/tammersaleh/calendar-sync/compare/v2.1.0...v2.1.1) (2026-05-03)


### Bug Fixes

* detect recurrence drift on parent mirrors ([268e6dd](https://github.com/tammersaleh/calendar-sync/commit/268e6ddeab62c328f85b0685b5135e8046ae558a))
* normalize default transparency/visibility in drift comparison ([b920403](https://github.com/tammersaleh/calendar-sync/commit/b920403a49cfd22b0c7ebaa7817fa123823e8fee))

## [2.1.0](https://github.com/tammersaleh/calendar-sync/compare/v2.0.0...v2.1.0) (2026-05-02)


### Features

* include location in managed fields (v3 schema) ([c216f90](https://github.com/tammersaleh/calendar-sync/commit/c216f90bbde0275ceca5aca804975ddb4e8c335e))

## [2.0.0](https://github.com/tammersaleh/calendar-sync/compare/v1.1.3...v2.0.0) (2026-05-02)


### ⚠ BREAKING CHANGES

* configs containing `direction = "..."` on any [[pairs]] entry now fail validation. Remove the field for the new default (source-to-target); for prior bidirectional pairs, declare a second [[pairs]] entry with source and target swapped.

### Features

* add per-pair horizon override ([c763943](https://github.com/tammersaleh/calendar-sync/commit/c763943e69ab94e33bc4f0e6ade9bd7d22241a49))
* add per-pair propagate_target_edits override ([0311444](https://github.com/tammersaleh/calendar-sync/commit/031144404fd03c8cd928970e15a7669f70335f24))
* drop direction field from pair config ([68b0b22](https://github.com/tammersaleh/calendar-sync/commit/68b0b22ca00190ea6c9a6a1d38cda0f235f7a01e))


### Bug Fixes

* starter config no longer includes removed direction field ([e90c26a](https://github.com/tammersaleh/calendar-sync/commit/e90c26a73aae60939bf802bb63a359d77a91e3ef))

## [1.1.3](https://github.com/tammersaleh/calendar-sync/compare/v1.1.2...v1.1.3) (2026-05-02)


### Bug Fixes

* orphan walker swallows ErrAPIGone like ErrAPINotFound (B14) ([8b53734](https://github.com/tammersaleh/calendar-sync/commit/8b537347bbb12c82c25ec666096bb97651777969))

## [1.1.2](https://github.com/tammersaleh/calendar-sync/compare/v1.1.1...v1.1.2) (2026-05-02)


### Bug Fixes

* parse gws API error envelope from stdout, not stderr (B13) ([a46b9d4](https://github.com/tammersaleh/calendar-sync/commit/a46b9d4cda07bc67ad009dc29ac1c2f4225580b7))

## [1.1.1](https://github.com/tammersaleh/calendar-sync/compare/v1.1.0...v1.1.1) (2026-05-02)


### Bug Fixes

* skip status=cancelled tombstones in BuildInventory (B11) ([1994799](https://github.com/tammersaleh/calendar-sync/commit/19947997c20e6e6533631befb009de6f02bb39f3))

## [1.1.0](https://github.com/tammersaleh/calendar-sync/compare/v1.0.0...v1.1.0) (2026-05-02)


### Features

* add --prune-horizon flag to mirror prune ([12b07b7](https://github.com/tammersaleh/calendar-sync/commit/12b07b7ba609624c4bdfa0e98e1db1201ac125f6))
* WatchPaths config-reload via launchd plist ([2ce8732](https://github.com/tammersaleh/calendar-sync/commit/2ce8732cd867cd292aa288777cb9c42ee2f47807))


### Bug Fixes

* dedupe source-tuples in runClassifyLoop (B2 cause B) ([865d614](https://github.com/tammersaleh/calendar-sync/commit/865d61487d56e734a3d1a61a29ffa1c4cbba7cff))
* dryRunAPI EventsPatch merges into cached Insert resource (B2 cause A) ([8b0b0e6](https://github.com/tammersaleh/calendar-sync/commit/8b0b0e60235cdfa397b0622cdfc4975e3dd6cec4))
* short-circuit kong --help / --version before subcommand dispatch ([dd03188](https://github.com/tammersaleh/calendar-sync/commit/dd03188415e0eebd7446e05e7e06ef62852737a4))
* skip status=cancelled events in mirror prune candidate list ([92b52e4](https://github.com/tammersaleh/calendar-sync/commit/92b52e4a62382e69581f707148b3e477f15c4ae2))
* surface joinError cause in partial_failure stderr envelope ([abd26c6](https://github.com/tammersaleh/calendar-sync/commit/abd26c69572209c024e86cd9bfbf58b061237702))
* surface underlying error in partial_failure stderr envelope ([1634967](https://github.com/tammersaleh/calendar-sync/commit/1634967d5dcf4bd81eade1b0576d871296894fce))
* wire [settings].dry_run to dryRunAPI wrapper in run / watch ([19a5db0](https://github.com/tammersaleh/calendar-sync/commit/19a5db0ebbc2e0f2f6297241406bea3ca1e0c706))

## 1.0.0 (2026-05-01)


### Features

* gate two-way sync behind propagate_target_edits setting ([e8e6f33](https://github.com/tammersaleh/calendar-sync/commit/e8e6f33ec95886705c9319440a5976750cfdeda4))
* ship cmd/ kong CLI with full subcommand surface ([79e5392](https://github.com/tammersaleh/calendar-sync/commit/79e5392d0e13f2259e8c5864d413e55a2395e2ed))


### Bug Fixes

* **ci:** tolerate missing go.sum in tidy check ([7f49f1d](https://github.com/tammersaleh/calendar-sync/commit/7f49f1d8b1033cbe4452530f6b3efdf4525a8d62))

## Changelog
