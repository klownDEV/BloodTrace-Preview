<a href="https://klowndev.github.io/BloodTrace-Preview/"><img src="docs/replay.png" width="100%" alt="BloodTrace highlights event 07, where a Codex command failed. Open the interactive timeline."></a>

<h1 align="center">BloodTrace</h1>
<p align="center"><strong>A local flight recorder for AI coding agents, built with Blood.</strong><br>
Find the failed command, see what changed next and check how the run ended.</p>

<p align="center">
  <strong><a href="https://klowndev.github.io/BloodTrace-Preview/">Try the interactive demo →</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.8">Get for Mac ↗</a><br>
  <sub>Six examples in your browser &nbsp; · &nbsp; Technical Mac pre-release for Apple silicon, not notarized</sub>
</p>

**New in build 810** &nbsp; [Native Run Diff](#compare-and-analyze-runs) · [Blood 0.0.28 benchmarks](#performance-notes) · [Archive metadata](#archive-and-restore-metadata)

## Follow one failed command

Your agent says it finished. Should you merge the change? Start at the red pulse in this synthetic Codex CLI run.

[**#07 · Exit 1**](https://klowndev.github.io/BloodTrace-Preview/#event-7) &nbsp;→&nbsp; [**#09 · Files changed**](https://klowndev.github.io/BloodTrace-Preview/#event-9) &nbsp;→&nbsp; [**#11 · Exit 0**](https://klowndev.github.io/BloodTrace-Preview/#event-11)

A later command succeeded. Was it the same command? Agent recordings omit command text. The timeline gives you a precise place to check before you trust the result.

## Can a child fail when the parent succeeds?

[**See the failed child →**](https://klowndev.github.io/BloodTrace-Preview/#process-2) In this synthetic run, child **#02** exits 1 and **#03** exits 0. The parent returns the final step’s status, so it also exits 0. Select any time bar to see its interval and result.

A shell tool’s reported success alone cannot tell you this. **Subprocesses** is an optional local runner. It measures the direct steps you give it. It cannot see inside an ordinary agent shell call, a script or a pipeline.

## Try it on your Mac

**[BloodTrace](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.8)** runs on Apple silicon and targets macOS 15 or later. This pre-release is `0.8.0-preview.8`, build `810`. No Blood toolchain or agent account is needed for the offline example.

> [!WARNING]
> This technical pre-release has an ad hoc signature and no Apple notarization. A local Gatekeeper assessment of this exact build rejected it. Ordinary trusted installation of a downloaded copy has not been verified. If macOS blocks the app, use the [browser demo](https://klowndev.github.io/BloodTrace-Preview/) and keep your security settings in place. [Apple’s guidance](https://support.apple.com/en-us/102445).

1. Read the [release notes](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.8) and download [BloodTrace-0.8.0-preview.8-macos-arm64.zip](https://github.com/klownDEV/BloodTrace-Preview/releases/download/v0.8.0-preview.8/BloodTrace-0.8.0-preview.8-macos-arm64.zip) from **Assets**. Verify the archive with its matching [SHA-256 file](https://github.com/klownDEV/BloodTrace-Preview/releases/download/v0.8.0-preview.8/BloodTrace-0.8.0-preview.8-macos-arm64.zip.sha256).
2. Unzip it and move **BloodTrace.app** to **Applications** or **~/Applications**. Keep the app’s name.
3. Open BloodTrace. It starts at event 7 of the offline example. Use **←** and **→** to step, **F** to jump to the first failure or **R** to replay.

**Upgrading from [0.8.0-preview.7](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.7)?** Quit BloodTrace, keep a backup copy of the previous app and replace it in the same folder with the same name. The existing Terminal shortcut and timelines stay in place; optional private argument files and archives are not migrated or rewritten. Open **BloodTrace → About BloodTrace** to confirm version `0.8.0-preview.8` and build `810`. To roll back, quit and restore the previous app at the same path. Previous downloads remain available in [Releases](https://github.com/klownDEV/BloodTrace-Preview/releases).

## Compare and analyze runs

Choose **Compare runs** in the Mac app. Try the synthetic example first. For your own data, enter the paths to two sealed local metadata exports and choose **Compare files**; nothing is read until you explicitly compare. The screen shows matching prefix/suffix, the first structural divergence, unmatched events, failure fingerprints, recurrence candidates and observed timing differences. Raw commands and argument sidecars are not read, and a later successful-looking event does not prove a repair. The desktop comparison accepts two validated files of up to 32 MiB each.

![BloodTrace native Run Diff showing two local synthetic runs with a change in failure counts](docs/run-comparison.png)

The **Roadmap demo** still demonstrates Run Diff, Failure & health, and Archive & index with synthetic fixtures only. Install the optional Terminal shortcut from **Record a run**, then try these local commands in a new private scratch directory. The desktop comparison accepts up to 32 MiB per file; use the `roadmap` commands for larger sealed metadata exports within their limits:

```sh
scratch=$(mktemp -d)
cd "$scratch"
~/.local/bin/bloodtrace record demo --out a.ndjson
~/.local/bin/bloodtrace record demo --out b.ndjson
~/.local/bin/bloodtrace view --compare a.ndjson b.ndjson
~/.local/bin/bloodtrace view --check-compare a.ndjson b.ndjson
~/.local/bin/bloodtrace roadmap diff a.ndjson b.ndjson
~/.local/bin/bloodtrace roadmap health a.ndjson
~/.local/bin/bloodtrace roadmap index a.ndjson failure
```

The two synthetic recordings illustrate comparison; they are not an example of a fixed bug. Replace them with your own **sealed metadata exports** only when you want to analyze those files locally. Raw provider logs, process traces and incomplete or invalid exports are rejected.

- **Run Diff:** compare typed metadata in event order, show matching prefix/suffix, divergence and unmatched events. Command identity is unknown without command text; a later exit 0 does not prove a repair. This is structural comparison, not semantic equivalence or causal analysis.
- **Failure fingerprints and Session Health:** group failed operations by recorded source, kind, phase and exit code (when present). Recurrent or alternating failure shapes are candidates for investigation, not proof of a recurring bug or loop. Known failed-operation durations can overlap and are not an estimate of wasted time. Up to 4,096 distinct groups are tracked; the report shows the top 32 and discloses omitted events.
- **Categorical index:** select `failure`, `complete`, `invalid`, `command` or `tool`. The compact projection keeps only source, kind, phase and signal; it is not a full-text search of prompts or commands. Input limits include 512 MiB, 1,000,000 events per file and 4,096 bytes per LF-terminated line.

## Archive and restore metadata

BTA1 archives use lossless block compression and a persistent categorical index. The engine validates the complete metadata stream and rechecks the index before restoring or listing results. These commands create new files only; they never replace the destination or remove the source.

```sh
~/.local/bin/bloodtrace archive pack a.ndjson a.bta
~/.local/bin/bloodtrace archive index a.bta failure
~/.local/bin/bloodtrace archive unpack a.bta restored.ndjson
cmp a.ndjson restored.ndjson
```

Archive and analysis actions are local and do not send data. BTA1 stores the full sealed canonical metadata, not a raw trace or optional argument file. **Compression is not encryption or authentication.** Metadata can still be sensitive; keep both the original and new file private. The checks detect malformed input and corruption, but do not prove authenticity. Archive files remain until you choose to remove them.

## Performance notes

**Blood 0.0.28 versus 0.0.19.** On an Apple M4 Mac mini (16 GiB), the upgraded native build was compared with the equivalent previous development build of the same operations (not public build 807) on the same sealed synthetic inputs, with 9 alternating old/new pairs per operation at 1,000, 30,000 and 100,000 events (270 timed invocations). Both binaries made identical metadata and report output; archive restoration was independently checked against the exact original bytes. Timings include process startup and warm-cache input validation.

| Operation, 100,000 events per run | Blood 0.0.19 | Blood 0.0.28 | Median latency change |
| --- | ---: | ---: | ---: |
| Compare two runs | 80.35 ms | 65.14 ms | 18.9% lower |
| Session health | 43.32 ms | 36.18 ms | 16.5% lower |
| Categorical index | 43.29 ms | 36.26 ms | 16.2% lower |
| Archive pack | 52.57 ms | 45.79 ms | 12.9% lower |
| Archive unpack | 55.25 ms | 50.30 ms | 9.0% lower |

All 45 paired trials at 100,000 events were faster on the upgraded build. At 30,000 events the medians improved by 5.6–15.8%. Small 1,000-event tests showed no consistent improvement; process startup is a material part of these operations. In a separate five-pair resource pass at 100,000 events, peak resident memory fell about 1–1.5% for most operations and 6.5% for packing. Measurements were made in a coordinated quiet window on a normal Mac with background services still active. These are fixture-specific results, not a general language benchmark or a promise for every machine or recording.

The earlier streaming/index work also remains: a 100,000-event synthetic fixture on Blood 0.0.19 used about 65% less peak memory for streaming health and 60% less for streaming indexing versus the earlier retained-row implementation. A prepared-index rank lookup test was about 75× faster than a scalar scan of that sparse fixture; it excluded loading and index construction, and smaller early-match cases could be slower. One lossless archive with its index was 97% smaller than the original metadata in that fixture. Archive size varies with input; first-open indexing still revalidates the full archive.

## Try subprocesses locally

Choose **Record a run**, then **Install shortcut** if needed. Select **Subprocesses → Copy command**. Inspect and run this example in Terminal. It starts two real local programs without an agent or account.

```sh
~/.local/bin/bloodtrace record run --subprocesses --open -- /usr/bin/false --next /usr/bin/true
```

The timeline selects the failed child. Close the window and run `~/.local/bin/bloodtrace review --last --failures` to see the failure in Terminal.

- **Off by default.** Each run requires `--subprocesses`. Regular agent recordings stay separate. A shell tool you control can invoke this runner explicitly.
- **Direct children only.** Use up to 16 sequential steps, each with an absolute executable path. A normal nonzero exit allows the next step. The default total budget is 30 seconds. Set `--timeout-ms 5000` before `--` for five seconds. An unconfirmed result stays unknown.
- **Use trusted programs.** They run with your permissions in the current folder, with a minimal environment and discarded input and output. They can change files and contact the network. Keep secrets out of arguments and shell history.

## Choose what to keep

In **Record a run → Subprocesses**, choose one option for the next command. Use **Counts only** if you need to check whether a step received an extra argument. These settings apply only to direct steps the runner observed starting. A missing exit stays unknown.

| Mode | Saved separately on this Mac |
| --- | --- |
| **Off** · default | Nothing. The timeline still shows the outcome and duration. |
| **Counts only** · `--arg-counts` | Number of entries per step, including the program. |
| **Raw…** · `--save-argv` | Exact program path and arguments in plaintext after you type `SAVE` in Terminal. |

> [!WARNING]
> Arguments can contain API keys, tokens, private paths or prompts. There is no automatic redaction. Avoid passing secrets even with recording off. Shell history, process listings and terminal scrollback can expose them.

The timeline and browser demo never show argument values. **Arguments** in the Mac app shows counts and storage status. Revealing raw values requires a separate interactive `SHOW` confirmation. Both optional modes require default storage. They cannot be combined with `--out`. Leaving setup resets the selection. A copied command keeps its flags.

<details>
<summary>Inspect or delete a run’s private file</summary>

Use **Arguments → Delete arguments… → Delete for this run** to remove all argument data for the selected run. The timeline stays intact. The equivalent Terminal commands below refer to the latest recording. You can substitute its generated filename for `--last`.

```sh
~/.local/bin/bloodtrace arguments --last
~/.local/bin/bloodtrace arguments --last --delete
```

For an explicitly recorded raw run, `arguments --last --reveal` requires a private interactive terminal. Counts and raw values are retained in `~/.local/state/bloodtrace-private/` until deleted. Deleting the timeline alone leaves that file behind. Keep this folder private. Backups and terminal history have their own retention.

</details>

## Share a summary

```sh
~/.local/bin/bloodtrace review --last --share
```

This prints a short summary locally. You choose whether to share it. No upload or clipboard access occurs. It omits paths, argument values, timestamps and individual event details. For the [failed child example](https://klowndev.github.io/BloodTrace-Preview/#process-2), the summary reads

```text
BloodTrace / local runner
Parent exit 0 | Observed children 2 | Failures 1 | Unknown exits 0 | Unavailable 0
Direct children only · Deeper activity unknown
```

Agent summaries include event counts and completion status. Review even a short summary before sharing.

## Check for updates

Choose **BloodTrace → Check for Updates… → Check Now** or run `~/.local/bin/bloodtrace check-updates`. Opening the panel is local. Checking requests the 30 most recent public release entries from GitHub without account credentials or recordings. GitHub receives normal connection information, including your IP address. This pre-release checks for newer numbered pre-releases and stable versions; it never offers its own version or an older release.

A newer version gives you a link to the release page. Downloads and installation are manual. There is no background polling. If the check fails, you can still [browse releases](https://github.com/klownDEV/BloodTrace-Preview/releases).

## Record an agent run

Choose **Record a run → Install shortcut → Offline demo → Copy command**. Run the command in Terminal to save the example and open its timeline.

```sh
~/.local/bin/bloodtrace record demo --open
```

Ready for your own project? Choose **Codex CLI**, **Claude Code**, **Gemini CLI** or **OpenCode** and run the suggested command from the project folder. Use a configured CLI and a project you can share with that provider. Each command starts a new session. The agent can access your project and environment, use its network connection and incur charges. Keep secrets out of the prompt, which can appear in process arguments and shell history.

```sh
~/.local/bin/bloodtrace doctor
~/.local/bin/bloodtrace record codex "Explain this project" --open
~/.local/bin/bloodtrace review --last --failures
```

The shortcut links to the app without changing your shell settings. **Open latest** loads your newest recording from the default folder. For runs over 1,500 events or 512 KiB, use Terminal review. It can summarize recordings up to 512 MiB and list the first eight failures.

<details>
<summary>What is saved? How do I remove BloodTrace?</summary>

The recorder saves event types, results, reported timings and counts under `~/.local/state/bloodtrace/`. Agent timelines omit prompt text, replies, command text and file paths. Process recordings contain row numbers, parent links, elapsed intervals, observed states, exit codes where known and coverage. The process timeline omits system process IDs, arguments, working directory, environment and program output. Optional argument files live separately and can contain sensitive values. Metadata can still be sensitive. The agent’s own history and network policies apply separately.

To uninstall, quit BloodTrace and move the app to the Trash. If you installed the shortcut, remove `~/.local/bin/bloodtrace` only after confirming that it links to this app. Recordings, derived archives and any separate argument files remain until you choose to remove them.

</details>

## Explore four more agent runs

| Agent | Open the event | What to look for |
| :--- | :--- | :--- |
| Gemini CLI | [Tool error](https://klowndev.github.io/BloodTrace-Preview/#tool-3) | A tool failed even though the turn reported success. |
| Claude Code | [API retry](https://klowndev.github.io/BloodTrace-Preview/#retry-3) | The request ran again within the same session. |
| OpenCode | [Output limit](https://klowndev.github.io/BloodTrace-Preview/#limit-5) | A tool succeeded, then a length limit cut the answer short. |
| Codex CLI | [Interrupted turn](https://klowndev.github.io/BloodTrace-Preview/#stop-4) | A command started and its outcome is still unknown. |

The browser demo has 32 synthetic agent events and three synthetic process rows checked against the Mac app. Select a row and share its URL. The page has no file upload, model connection or tracking scripts.

## Help shape the next build

[Give feedback](https://github.com/klownDEV/BloodTrace-Preview/issues/new?template=feedback.yml) on the demo or the Mac installation. **Issues are public.** Use only the synthetic examples. Leave out screenshots, logs, recordings, personal details and anything from your own projects.

This repository contains the public demo, documentation and feedback form. GitHub’s automatic source archives contain those public files. The Mac app is distributed as a compiled binary and its source stays private.
