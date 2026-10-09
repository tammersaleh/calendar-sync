# next.md

Handoff for the next session. Read this first, then `SPEC.md`, then `CLAUDE.md`.

## Where the project stands

### Shipped and verified: B40 duplicate-mirror collision handling (v2.7.2)

Two live mirror parents on Work carried the same `calendar-sync:source`
(Google cloned the 🧘/🏃 mirror server-side, extended properties included).
`BuildInventory` last-writer-won on list order and the loser became an
invisible zombie, so rescheduling an occurrence moved one copy and not the
other. Fix: `Inventory.index` resolves same-tuple collisions (newest
`Updated`, then deterministic ID, then lexical ID), parents before instances
with instances under losing parents demoted, losers recorded and warned once
per tuple, and `OrphanWalker.deleteDuplicates` removes them as step 0 of the
FullSync walk (reason `duplicate_mirror`). Reviewed by the feature-dev
code-reviewer (two passes) and Codex (two passes); Codex's hierarchy finding
(parent and instance collisions picking winners from opposite series) is
folded in. See `doc/bugs.md` B40, `doc/plans/B40-duplicate-mirrors.md`, the
CLAUDE.md note, and SPEC "Mirror inventory rebuild" / full re-sync step 5.

Released as v2.7.2, cask upgraded, daemon kickstarted. Post-restart
FullSync logged `sync.BuildInventory complete` with `duplicate_tuples:0`
(me@ 724 mirrors, work@example 307). The live duplicate had already
been deleted by hand before the fix, so the production run exercised the
no-collision path only; the deletion path is pinned by tests, not yet
observed live.


### Shipped and verified: B38 recurring-parent anchor guard (v2.7.1)

A source recurring PARENT reaching `reconcileNormal` -> `doPropagate` could
reverse-`events.patch` its `start`/`end`/`recurrence` to the source parent,
moving the whole series (live user damage: a weekly series jumped 15 min off
a single-occurrence interaction). Fix refuses anchor `{start,end,recurrence}`
reverse-propagation whenever either side is recurring (source authoritative
for series timing, fail-closed allowlist); safe fields still propagate;
anchor-only drift delegates to `doRevert` preserving conflict metadata.
`doPropagate` is the sole source-write chokepoint (FullSync, tick
source-delta, target-delta all funnel through it); instance path untouched
(latent instance-recurrence concern tracked as B39). Reviewed by the
feature-dev code-reviewer (two passes, clean) and Codex; both findings folded
in. See the CLAUDE.md architecture note, `doc/bugs.md` B38/B39, and the SPEC
"Recurring-parent anchor exception" section.

Released as v2.7.1, installed via `~/packages/go calendar-sync`, daemon
restarted with `launchctl kickstart`. Verified: `calendar-sync version` ->
2.7.1, and the post-restart FullSync logged `sync.BuildInventory complete`
(me@ 457 mirrors, work@example 234) - healthy.

### Previously shipped and verified in production

v2.6.2 (B28/B29/B30) and v2.6.3 (B37) are released, installed, and running.
Daemon on v2.6.3. Nothing outstanding to push.

**Two-way sync for recurring occurrences is verified working end to end.**
Moved an occurrence on the mirror side whose source had no exception; the
daemon emitted `propagate(mirror_only_override) fields=[end,start]`, created
the source override, and upgraded the mirror to per-instance metadata.
Reverted it and watched the mirror follow the source back. Both directions
confirmed against live calendars, not just tests.

Also observed working in production: the target-cancellation quarantine
(fired on two cancelled occurrences, did not resurrect them, consumed the
events so they stopped repeating once the token advanced), and the pinned-
token failure mode (a hard error pinned the cursor and retried, then
recovered cleanly once the underlying problem was fixed - no data loss).

### What the stack fixes (B28 / B29 / B30)

Started from a user report - a recurring event edited on the mirror side
never propagated back. It turned out B17's entire target-delta phase had
been dead for months.

`gws --page-all` defaults to `--page-limit 10`. The wrapper never passed the
flag, so any list over 2500 events came back as a partial prefix reported as
success, with an empty `nextSyncToken`. The target-token seed lists the whole
calendar unbounded; both targets need 14 and 41 pages. Both stored `""`, and
the phase skipped them every tick. Two-way sync was off, silently, and
`settings.log_level` never reaching the logger (B30) is why nobody saw it.

Underneath that, B29: Google answers `events.get` on a virtual recurring
occurrence with **200**, not 404, so even with the token fixed the daemon
would have reverted the user's edit instead of propagating it. The fix is a
per-source recurring-exception catalog - membership in a complete unexpanded
`events.list` is the only sound discriminator. `etag`, `sequence`,
`start != originalStartTime`, `SourceChanged` and managed-field comparison
were each tried against live calendars and each fails; the rejections are
written up in `doc/bugs.md` B29 so nobody re-derives them.

Designed with Codex, which rejected a first smaller cut and supplied two
guards: FullSync must never reseed a valid target token, and target
cancellations must be quarantined. Code review clean, no data-loss findings.

Then **B37**, found only by driving the real scenario against real calendars
after v2.6.2 installed: both reverse-patch builders read transparency and
visibility raw while the drift comparison read them normalized, so the patch
sent `"transparency": ""` and Google returned 400 on every tick. Latent since
v2.5.0, unreachable until the phase woke up. Shipped as v2.6.3 with a
property-style test that holds the write layer and the comparison layer to
each other generically, so a third normalized field cannot repeat it.

The lesson worth keeping: a clean code review and 1133 passing tests both
missed B37. The fake-gws harness cannot reject an invalid enum the way the
real API does. For anything that newly reaches a live write path, drive the
actual scenario against real calendars before calling it done.

Open follow-ups from this work: **B31** (no FullSync recovery for inherited
target exceptions - the reason B36 matters), **B32** (reverse cancellation,
currently quarantined), **B33** (`EventsInstances` split), **B34**, **B35**,
**B36**.

Repo change made along the way: `allow_auto_merge` was disabled on the GitHub
repo, which is why the v2.6.2 release PR did not self-merge and the release
workflow failed on `enablePullRequestAutoMerge`. Enabled it; v2.6.3 then cut
with no intervention.

The user's original event is fixed and verified on both calendars.

### Prior history


calendar-sync is feature-complete on the planned scope. Recent work history:

000. **iCal feed importer (`[[feeds]]`)** - SHIPPED as **v2.6.0** (merged to main, released, installed; daemon running it). Six layers (`internal/ical` parser, `internal/feed` fetcher, `internal/feedimport` importer + Runner, `[[feeds]]` config, daemon/cmd wiring, docs), each red-green with before+after code review plus a final full-diff review. Design in `doc/plans/ical-importer.md`.

    **Why it exists:** the travel events on the calendars came from BookingTool's OAuth Google-Calendar integration, which is DISCONNECTED (16 stale `bookingtool*` events on Work, frozen at a pre-rebooking itinerary, mirrored to Personal). BookingTool's OAuth calendar write appears org-disabled (only the read-only feed link shows in settings). The importer polls the TripIt iCal feed and writes into Personal; the `personal-to-work` pair mirrors onward to Work.

    **Live config:** a `[[feeds]]` entry (`name = "tripit"`, inline `url`, `target = me@tammersaleh.com`) is in `~/.config/calendar-sync/config.toml` (local, untracked - the URL is a bearer secret and fine there). Verified: the feed imports 26 events to Personal (stable, `unchanged` on re-poll, no churn), and the rebooked Jul-13 flights (AS3050 STS→LAX, AS233 LAX→EWR) mirrored to Work.

    **BookingTool cleanup DONE:** deleted the 6 upcoming (Jul 13-17) stale `bookingtool*` events on `work@example.com` - the ones the TripIt feed now supersedes; the daemon auto-pruned their Personal mirrors. Both calendars now show only the rebooked flights, no duplicates. KEPT the 10 past `bookingtool*` events (Feb-Jun): those trips have aged out of the TripIt feed, so the bookingtool copy is the only remaining record (same reasoning as the 40 kept TripIt events in the Reclaim cleanup below). They're the only `bookingtool*`-tagged events left on the work calendar.

    **B26 FIXED** (ships as the next patch, v2.6.1): the feed importer now runs on the per-tick path only, never on the startup/periodic FullSync, so their syncToken reset can't leap past a just-written feed event. `daemon.runFullSync` dropped its `runFeeds` call; `runTick` keeps it. See `doc/bugs.md` B26 and `TestDaemon_FeedsRunOnTickNotFullSync`. **Residual B27 (Open):** a fast-track FullSync (410-triggered, same tick as a Changed import) can still race - rare, self-heals; fix options in `doc/bugs.md` B27.

00. **B25 - daemon `events.delete` always failed on read-only cwd** (merged + pushed to main, commit `ad15273`, ships as the next patch release). Surfaced while clearing ~660 stale Reclaim leftovers off the work calendar (see "Reclaim cleanup" below). The daemon's launchd cwd is `/` (read-only on macOS); gws writes a stray `download.html` there on every 204 (`events.delete`), so each prune logged HTTP 500 + 5 retries (the API delete still landed). Fix wired the already-existing `gws.WithWorkDir` into the production constructor `cmd/gws.go:gwsClient()` via `gwsScratchDir()` (cache→temp→inherit). See `doc/bugs.md` B25 and the CLAUDE.md gotcha.

    **Reclaim cleanup (one-time op, not code):** deleted 443 work-calendar Reclaim leftover events (621 incl. recurring instances), each verified via its `reclaim.personalSync.eventId` backlink to still have a live original on the source calendar. The daemon then auto-pruned ~138 spurious personal-side mirrors (138→0). **40 past TripIt events were intentionally KEPT** on the work calendar - their originals had aged out of the read-only TripIt feed, so the Reclaim copy is the only remaining calendar record; all are in the past. If the user later wants them gone, they're the only `reclaim.*`-tagged events left on `work@example.com`.

0. **B24 - moved recurring instances were permanently unsyncable** (branch `fix/locate-moved-exception`, NOT yet merged/pushed at end of session). The recurring handler located mirror instances with Google's `events.instances?originalStart=...` filter, which silently fails to return an instance once it's been moved off its native slot - so any recurring instance ever moved (e.g. the `Lunch & Reading` overrides) froze against future source edits with `skip(instance_unmaterializable)`. Now locates by constructing the deterministic instance ID and `events.get`. See `doc/bugs.md` B24 + `doc/plans/moved-exception-locate-fix.md`. A `fix:` commit is stacked on the branch; pushing to main auto-ships a release, so it's left for the user to merge. Follow-up: the pre-existing `patchMirrorWithChecksum` B19 gap noted in B24.
1. **E2E test infrastructure** (`internal/e2e/`, build tag `e2e`, run with `mise run test:e2e`). 14 scenarios against real Google Calendar, ~200s wall-clock. Auto-creates and tears down its own fixture calendars by name (`calendar-sync-e2e-source` / `calendar-sync-e2e-target`); anyone with `gws auth` can clone and run. See `doc/e2e-design.md`.
2. **F1 + F2** (calendar refs by display summary + single-command brew upgrade). Shipped in v2.3.0.
3. **Codex correctness pass** (v2.3.0): 7 findings addressed across 1 `feat:` (PatchEvent type) + 9 `fix:` commits.
4. **B17 target-syncToken** (v2.4.0): target-side edits propagate within ~one tick (~60s) instead of waiting for the 24h FullSync. Per-target syncToken stream, target-delta phase before source-delta on every Tick.
5. **B17 Phase 2** (v2.5.0): mirror-only recurring instance overrides now propagate. When a user edits a single occurrence of a recurring mirror with no source counterpart, the daemon creates the source-side override via `events.patch` and updates the mirror's checksum, all within a tick. Closes the last known limitation in two-way sync. New helper `mirror.BuildSourceOverridePatchBody` is structurally guarded against the B16-class trap (the helper signature can't carry recurrence; pinned by helper-level + integration-level tests).

## Versions

- v2.0.0: per-pair config scoping, `direction` field removed (BREAKING)
- v2.1.0: location managed-field (v3 schema)
- v2.1.x series: B15/B16/B18/B19/B20/B22/B23 fixes
- v2.2.0: F1 (calendar refs by summary) + F2 (brew postflight)
- v2.3.0: Codex correctness pass
- v2.4.0: B17 Phase 1 target-syncToken. Shipped 2026-05-05.
- **v2.5.0**: B17 Phase 2 mirror-only override propagation. Shipped 2026-05-07.

## Daemon state

Daemon as of end of session: running v2.5.0, pid 64943, started 2026-05-07T21:58:27Z. Two pairs: `work-personal` (work@example.com → me@tammersaleh.com) and `personal-to-work` (reverse). Just bounced via the F2 postflight; FullSync still warming up at end-of-session, so the IPC `mirrors` count was still 0 in the snapshot — expected, populates within minutes of the first FullSync completing per the integration test pinned in `TestDaemon_StartupFullSyncPopulatesSnapshot`.

## v2.4.0 startup IPC observation (still open, but lower priority)

After the v2.4.0 upgrade earlier this week, the daemon ran cleanly per stderr but `calendar-sync status` reported empty `last_full_sync_at`/`last_tick_at`/`mirrors` for ~23 minutes before populating. The follow-up daemon-level integration test (`TestDaemon_StartupFullSyncPopulatesSnapshot`, commit `6fcb0cd`) drives a real `Daemon.Run` end-to-end and the snapshot fields populate correctly — so the in-process path is sound. The production observation was likely environmental (slow real-clock gws calls, a launchd startup race, or similar).

If the empty-window pattern recurs after the v2.5.0 bounce or any future upgrade, that's the signal to dig deeper. Otherwise, treat as a one-off.

## What's left

### 1. Watch v2.5.0 for a quiet week

After a quiet week of v2.4.0 + v2.5.0 in production with no target-edit-related anomalies, `backlog/B17-target-syncToken.md` is safe to delete. Earliest delete-by date (counting from v2.5.0): 2026-05-14.

Active monitoring:
- `propagate(mirror_only_override)` outcomes — confirms Phase 2 working in production. Most users won't see any until they actually drag a recurring instance on the mirror; the existing 5/20 Lunch & Reading instance is presumably stable now.
- `target_sync_token` related warnings — none expected.
- Any patch on the source side that produces a recurrence-bearing body for a per-instance ID — would be the canary for a B16-class regression in the new helper. The `BuildSourceOverridePatchBody` signature makes this structurally impossible, but worth watching if the daemon does anything weird around recurring instances.

### 2. Upstream blocker for retry-after honoring

`internal/gws/retry.go` has a comment pointing at `googleworkspace/cli#777`. The gws CLI doesn't expose `Retry-After` in its error envelope, so calendar-sync's retry layer can't honor it. Two-line change in retry.go once the upstream lands.

### 3. Backlog files

`backlog/B17-target-syncToken.md` is now stale (B17 Phase 1 + Phase 2 both shipped). Per the design doc's last section: safe to delete after a quiet week. `backlog/` is otherwise empty.

## This session's commits (across two days)

```
7d7ac7f docs: drop Phase 1 references from target_delta.go comments
6fd6ca1 test: assert inventory write in B17 Phase 2 happy path
84c7aff docs: SPEC and bugs.md updates for B17 Phase 2
0e38824 feat: B17 Phase 2 propagate mirror-only recurring instance overrides
1a2a21b docs: next.md - integration test gap closed; remove dry-run.err artifact
6fcb0cd test: pin daemon-IPC integration after startup FullSync
8140518 docs: update next.md handoff after v2.4.0 ship
3c42af8 test: cover empty-nextToken branch in runTargetDeltaPhase
404daf0 chore(main): release 2.4.0 (#19)
e258a63 chore: pass release PR JSON via env to bash auto-merge step
```

The workflow fix (`e258a63`) was needed because release-please's auto-merge step embedded the PR JSON inside a bash single-quoted string, and v2.4.0's changelog had "don't" in two commit messages. The apostrophe broke the surrounding quotes, then markdown-link parens broke the parser. Fixed by passing the JSON via env var. PR #19 had to be manually merged for v2.4.0 to ship; PR #20 (v2.5.0) auto-merged cleanly, confirming the fix.

## Out of scope (per prior next.md history; nothing changed)

- B3 (gws timeouts at 365d horizon) - workaround is `--timeout=30m`; daemon doesn't hit this.
- B5 (gws stderr leak into error messages) - cosmetic.
- B8/B9 (launchd plist edge cases) - non-default paths only.

## Architecture / decisions worth knowing

These are recent additions that shape what's possible:

- **`gws.PatchEvent`** (`internal/gws/patch_event.go`, v2.3.0): explicit pointer-typed fields for merge patches. Use `gws.PatchStr("")` to clear a field; `nil` to leave it alone. The `mirror.BuildPatchPayload(*gws.Event) *gws.PatchEvent` converter bridges full-state desired payloads to the patch wire format with explicit-clear semantics. EventsInsert still takes `*gws.Event` (omit-empty is correct for inserts).

- **`gws.Client` retry layer** (`internal/gws/retry.go`, v2.3.0): every gws subprocess call goes through `executeTyped` which wraps `withRetry`. 5 attempts, exponential backoff (1s, 2s, 4s, 8s) with 25% jitter. Retries `CodeRateLimited` and `CodeBackendError` only.

- **`Reconciler.targetSyncTokens`** (B17, v2.4.0): per-target syncToken map alongside the existing per-source one. Seeded BEFORE inventory rebuild on FullSync (critical ordering). Target-delta phase runs BEFORE source-delta on every Tick (critical ordering). Both invariants pinned by tests.

- **`mirror.BuildSourceOverridePatchBody`** (B17 Phase 2, v2.5.0): produces the per-instance source-override patch body. Takes `*gws.Event`, not a `driftedFields []string` slice — recurrence is omitted by construction so a future change can't opt it in. This is the B16 guardrail; pinned by `TestBuildSourceOverridePatchBody_NeverIncludesRecurrence` (helper-level) + `TestTargetDeltaPhase_MirrorOnlyOverride_DoesNotIncludeRecurrenceInPatch` (integration-level, inspects the actual `gws.PatchEvent` reaching the stub).

- **`Reconciler.materializeSourceOverride`** (B17 Phase 2, v2.5.0): the new write path that creates source-side instance overrides. Reuses the Classifier-scoped `patchMirrorWithChecksum` helper rather than duplicating it. Flow: patch source instance → rewrite mirror via `BuildInstancePayload(post-patch source)` + checksum follow-up → `inv.Set` at the per-instance source tuple → emit `propagate(mirror_only_override)`. The inventory write IS load-bearing — without it, the next tick would re-enter Phase 2 and create duplicate source overrides every tick. Pinned by the inventory assertion in `TestTargetDeltaPhase_MirrorOnlyOverride_PromotesToPropagate`.

- **E2E harness conventions** (`internal/e2e/harness_test.go`): `Setup(t, SetupOptions{...})` returns a `*Harness` with calendars provisioned. `t.Cleanup` wipes events + tears down. `startWatch(t, h)` for daemon-mode scenarios; `h.Run(ctx, ...)` for one-shot. `OutcomeMatch` filtered by `SourceEvent` to ignore tombstone noise from prior tests.

- **`CalendarRef`** (`internal/config/types.go`, v2.2.0): `source` and `target` accept either a TOML string OR an inline table `{summary = "...", account = "..."}`. Match against `summaryOverride` (user-visible name) with fallback to raw `summary`. Account disambiguation prefers `dataOwner` equality, falls back to ID-substring.

- **Release workflow shell-safety**: `.github/workflows/release.yml` passes the release PR JSON via env var, not direct `${{ }}` interpolation. Required because changelog bodies include commit messages that may contain apostrophes (or other shell-special characters). v2.5.0's auto-merge of PR #20 confirmed the fix.

## When this file becomes useless

When v2.5.0 has run a quiet week, AND the gws Retry-After upstream issue is closed, AND the v2.4.0 IPC startup observation has not recurred after any subsequent daemon restart, delete this file. History lives in `doc/bugs.md`; design context in `SPEC.md` and `CLAUDE.md`; backlog architecture in `backlog/B17-target-syncToken.md` (until that's deleted too).
