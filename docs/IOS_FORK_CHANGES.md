# iOS development changes

This branch contains iOS sync and live-stream fixes, bounded local diagnostics, and upstream changes. New feature work is iOS-focused; upstream Android updates are retained,
but feature parity for the fork additions is not claimed. Generated artifacts, device captures, deployment records, and signing overrides stay local.

## Sync and diagnostics

History and live traffic use separate frame reassembly state. Response handlers require the expected
packet type and integrity verdict. Restored subscriptions are coalesced; history starts after the
required notifications are active. Stream-mode changes are deferred during history transfer and
applied in HR-before-raw order afterward. A completed transfer uses its own saved history frontier
to decide whether immediate continuation is needed.

The iOS WHOOP 4 watchdog starts a new observation window after delayed keep-alive callbacks.
Silence while the process was suspended does not by itself justify reconnecting. Existing polling
and notifications supply liveness evidence; no additional recovery timer is introduced.

`NOOP_SYNC_DIAGNOSTICS` enables a temporary local event journal with a persisted expiration and two
bounded files. Events cover lifecycle and connection changes, transfer summaries, first-live-sample
latency, Health pass outcomes, and analytics costs. The recorder adds no wake timer or network
transfer. Extra signal-strength reads stop when the capture expires. Compile out the flag for a
normal build. Device journals and their contents are not public test fixtures.

## Metric context and activity guidance

Metric details include research references, source limitations and trend-only labels where absolute
values are not supported. Comparisons use matched sources and adequate completed-day coverage.
Activity guidance covers steps, reported exercise minutes, logged strength days and sleep consistency.
Optional on-device Apple Intelligence selects from approved explanations on supported iOS versions.
See `METRIC_CONTEXT_PLAN.md`, `METRIC_EVIDENCE.md` and `METRIC_CONTEXT_TESTING.md` for scope and checks.

Apple background policies retain active recording, adapt automatic work in Low Power Mode and
reconcile Health writes over a rolling fourteen-day window. Upstream's disk-backed strap-log archive
replaces the older batched UserDefaults tail; lifecycle flushing of that removed tail is unnecessary.

## Upstream attribution

| Source | Adaptation |
| --- | --- |
| [Live export diagnostics](https://github.com/ryanbr/noop/pull/2367), @ayiskakov | Include dynamic database diagnostics in saved Live logs. |
| [Metrics caption](https://github.com/ryanbr/noop/pull/2377), @andremiliano | Hide the history-window caption when detailed charts are disabled. |
| [Imported skin temperature](https://github.com/ryanbr/noop/pull/2285), @Iskrata | Store and export absolute temperature; repair affected imports while preserving unrelated fields. |
| [Health write deferral](https://github.com/ryanbr/noop/pull/2298), @Iskrata | Adapt the protected-data unlock gate while retaining existing HR reconciliation. Broader fingerprint caching is not included. |

The upstream refresh also includes open-night Health write-back deferral, the Today weight tile's
Health/profile source, alarm readout corrections, display/import fixes, and background scoring
retry/pacing changes. Additional community Apple/iOS fixes and features integrated on this branch
credit their upstream authors:

- **Store, backup, and analytics:** `johannesdwicahyo` (SQLite backup-API archive and WAL-safe restore snapshot, source-identity and archived-row day-owner fixes, strap re-add reconnect), `msff` (rowid-frontier analysis fingerprint and per-day witness memoization), `andremiliano` (off-actor WhoopStore reads, per-sport Apple Health workout types, live Heart Rate card arming, Trends Report sheet sizing, sleep stages-vs-typical split), `BraedenBDev` (positional stream cursor decoding, weight/height day-cache signature, process-CPU background rescore pacing, compiled-once log redaction regexes, background timestamp-heal guard, drain-ended refresh gating and active-offload rescore hold), `kavemang` (gravity witness seek, immediate workout edit refresh, early-bedtime canonical sleep selector, single past wake-date sleep recalculation, typed sleep mark Apple Shortcuts, connection diagnostics and strap clock fault classification), `goodgord` (sleep `mergePeriods` gap guard, Coach swipe/keyboard and bubble redraw fixes), `Ayu5hsingh` (WHOOP 4.0 learned skin-temperature anchor on Full-Day timeline), `ssthormess` (selected-night sleep efficiency), `matthiasthomas` (Rest insights ranking, Explore sleep efficiency, 2W/3W Trends range bounds, sync progress share/frontier/ETA).
- **BLE, UI performance, Coach, and iOS features:** `newideas99` (Devices screen log-scan avoidance and stalled scan handoff), `DX23876` (bond-loop standing connect parking, Today workout auto-detect and journal card load triggers), `charliecai01` (keeping strap switcher visible during dropout), `UtkuDenizAltiok` (one-pass resting HR binning, wind-down nudge and sleep-need alignment, Charge skin-temperature unit and deduplication, Trends range-average card, hidden Coach tab swipe guard, daily SDNN quality gates, deleted sleep window list, opt-in 3-hour sync reminder, Night detail sleep-debt source note, incomplete standard HR BLE field rejection), `AlexSchmidt1999` (off-main-actor day-cycle HR processing, displayed-state shell updates, Trends calendar reuse, stable HR annotations, vectorized line charts, atomic Today load, non-shifting sync banner, lazy dashboard sections, Apple AI request and model fixes, app-language Coach replies and briefs, recoverable training pauses and offline workout saves, iPhone training favorites and interactive Live Activity/widget controls), `obinfalah1` (Apple on-device Foundation Models Coach provider), `manuelrdz16` (OpenRouter Coach provider), `ahmadssadiq` (incoming-call strap buzz with double-tap silence), `Dave` (Home Assistant state export), `Jordan2139` (Quick Log Home and Lock Screen widget shortcuts).

Original upstream attribution is retained. Cross-platform repository-baseline
checks can report divergence because this branch does not update the independent Android code.

## Building and checking

`project.yml` is the generated project's source of truth. Personal identifiers belong only in the
ignored `Config/BundleIdSecrets.xcconfig`; see the example configuration for optional overrides.
Do not publish signed packages or provisioning material as part of a source change.

Generate the project with `xcodegen generate`. Build the `NOOPiOS` scheme for an iOS device destination.
Mac app tests must use `NOOP_TEST_HOST`, which avoids starting production services and Bluetooth;
that flag must not be present in an iPhone build. Pure protocol tests use synthetic inputs for new
regressions. Compilation and unit tests do not establish battery savings or long-term BLE reliability.
