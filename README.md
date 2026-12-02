# devicecheck

**Check a web page on an iPhone, an iPad and an Android phone from one command, without owning any of them.**

devicecheck opens your URLs on cloud iOS Simulators and Android emulators from [run.cloud](https://run.cloud), takes screenshots, reads each device's accessibility tree, and writes a side-by-side report. It tells you which tap targets are too small, which links have no label for screen readers, and where the devices disagree. A hard spend cap is built in, so a test run cannot surprise you.

![devicecheck on Hacker News: iPhone, Android and iPad side by side](docs/demo.png)

*Real run (2026-12-01) on https://news.ycombinator.com/. Screenshots are from cloud simulators and emulators, not physical phones.*

## What you get

| | |
|---|---|
| **Multi-device capture** | iPhone and iPad (iOS Simulator), Android (emulator) in one run |
| **Tap-target audit** | Flags targets under 44pt (iOS) or 48dp (Android), and crowded small targets |
| **Accessibility checks** | Unlabeled links and controls, content that differs across devices |
| **Reports** | `report.html` (side by side), `report.md`, `results.json` |
| **First-run screens handled** | Dismisses Chrome and Safari welcome/tip overlays so your page is what you see |
| **Spend guard** | Per-session hard timeout, worst-case cost check before anything starts, dry run by default |
| **CI mode** | `--fail-on warn\|error` sets the exit code |
| **Latency bench** | `devicecheck bench` measures session create, screenshot and tree times |

## Quick start

```bash
git clone https://github.com/aeerisoma-cmyk/devicecheck.git
cd devicecheck
npm i @run-cloud/sdk                 # only needed for live runs
export RUN_CLOUD_API_KEY=...         # from the run.cloud dashboard. Never commit it.

node src/cli.js https://example.com                    # dry run: prints the worst-case cost, creates nothing
node src/cli.js https://example.com --yes --max-spend 0.20 --hard-timeout 3m
```

Use a config file for several URLs (see [`devicecheck.config.example.json`](devicecheck.config.example.json)):

```bash
cp devicecheck.config.example.json devicecheck.config.json
node src/cli.js --config devicecheck.config.json --yes
```

Open `devicecheck-out/report.html`.

## Example findings

From the [real audit](examples/live-audit/report.md) of 8 public pages on 3 devices:

- Hacker News: 100% of interactive elements are under the minimum tap size on iOS and Android, and some links have no accessible name on iOS and iPad.
- example.com on iPad: a small "Reload Page" control shows up in the tree. That is Safari chrome, not the page.

Measured latency ([bench](examples/live-audit/bench.md), example.com, 3 runs): iOS whole run median 5.1 s, Android 3.9 s.

## Cost control

run.cloud bills iOS and Android sessions per active minute ([pricing](https://run.cloud/pricing)). devicecheck:

- gives every session a `hardTimeout` and a 60 s inactivity timeout,
- computes worst case as sessions x ceil(timeout in minutes) x rate and refuses to start above `--max-spend`,
- runs sessions one after another,
- deletes each session in a `finally` block and prints a loud error if a release fails,
- does nothing billable without `--yes`.

The run.cloud docs describe `hardTimeout` as the maximum requested session lifetime. This tool trusts that, so check your dashboard after a run. In the author's runs, all live testing together cost about 0.35 USD of the 5 USD free tier.

## Reviewers

- `offline` (default): pixel heuristics only (blank or loading screens, near-empty pages, very dark screens). **This is not AI**, and reports say so.
- `llm`: sends screenshots to any OpenAI-compatible vision endpoint you configure (`DEVICECHECK_LLM_KEY`, `DEVICECHECK_LLM_MODEL`, optional `DEVICECHECK_LLM_BASE_URL`). Its unit tests use a mocked `fetch`. It has never been run against a live model.

## CLI

```
devicecheck [run] [url ...] [options]     audit pages on cloud iOS/iPad/Android
devicecheck bench [options]                measure session latency
  --config FILE             JSON config
  --platforms ios,ipad,android
  --hard-timeout 5m         per-session max lifetime (caps billing)
  --max-spend 0.20          refuse to run if worst case exceeds this (USD)
  --reviewer offline|llm
  --fail-on none|warn|error exit 3 if findings reach this level (for CI)
  --out DIR                 default devicecheck-out
  --runs N                  bench only, runs per device (default 3)
  --embed                   put screenshots inside report.html
  --yes                     create billable sessions
```

## Layout

```
src/
  cli.js        command line entry
  runner.js     session lifecycle, retries, cleanup
  budget.js     worst-case cost and timeout math
  checks.js     tap targets, crowding, accessible names, overflow
  compare.js    cross-device differences
  dismiss.js    first-run screen dismissal
  reviewers.js  offline and LLM reviewers
  report.js, html.js, png.js, analyze.js, bench.js, config.js
test/           31 tests, run.cloud replaced by a test double
examples/       a real audit run (report, bench, results)
```

## Tests

```bash
npm test      # Node 20+, no dependencies
```

## Known limits

- Simulators and emulators, not physical devices.
- The offline reviewer false-flags plain text pages as "blank" (example.com on iOS).
- The Android density (2.625, for the 48dp rule) is an assumption.
- Horizontal overflow on code blocks is probably a scrollable box. Unverified.
- run.cloud returned real errors during testing (`503` no capacity, one transient `401`). The runner retries create and delete and does not hide the failures.
- The audit workflow in `.github/workflows/audit.example.yml` was not run in GitHub Actions.

## License

MIT
