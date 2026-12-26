<a href="https://klowndev.github.io/BloodTrace-Preview/"><img src="docs/replay.png" width="100%" alt="BloodTrace highlights event 07, where a Codex command failed. Open the interactive timeline."></a>

<h1 align="center">BloodTrace</h1>
<p align="center"><strong>A local flight recorder for AI coding agents, built with Blood.</strong><br>
Find the failed command, see what changed next and check how the run ended.</p>

<p align="center">
  <strong><a href="https://klowndev.github.io/BloodTrace-Preview/">Try the interactive demo →</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.5">Get the Mac preview ↗</a><br>
  <sub>Six examples in your browser &nbsp; · &nbsp; Mac build for Apple silicon, not notarized</sub>
</p>

## Follow one failed command

Your agent says it finished. Should you merge the change? Start at the red pulse in this synthetic Codex CLI run.

[**#07 · Exit 1**](https://klowndev.github.io/BloodTrace-Preview/#event-7) &nbsp;→&nbsp; [**#09 · Files changed**](https://klowndev.github.io/BloodTrace-Preview/#event-9) &nbsp;→&nbsp; [**#11 · Exit 0**](https://klowndev.github.io/BloodTrace-Preview/#event-11)

A later command succeeded. Was it the same command? BloodTrace leaves command text out of the recording, so the timeline gives you a precise place to check before you trust the result.

## Can a child fail when the parent succeeds?

[**See the failed child →**](https://klowndev.github.io/BloodTrace-Preview/#process-2) In this synthetic run, child **#02** exits 1 and **#03** exits 0. The parent returns the final step’s status, so it also exits 0. Select any time bar to see its interval and result.

A shell tool’s reported success alone cannot tell you this. **Subprocesses** is an optional local runner. It measures the direct steps you give it. It cannot see inside an ordinary agent shell call, a script or a pipeline.

## Try it on your Mac

**[Developer Preview 5](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.5)** runs on Apple silicon and targets macOS 15 or later. No Blood toolchain or agent account is needed for the offline example.

> [!WARNING]
> This test build has an ad hoc signature and no Apple notarization. Gatekeeper rejected it in testing. If macOS blocks the app, use the [browser demo](https://klowndev.github.io/BloodTrace-Preview/) and keep your security settings in place. [Apple’s guidance](https://support.apple.com/en-us/102445).

1. Read the [release notes](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.5) and download `BloodTrace-0.8.0-preview.5-macos-arm64.zip` from **Assets**.
2. Unzip it and move **BloodTrace.app** to **Applications** or **~/Applications**. Keep the app’s name.
3. Open BloodTrace. It starts at event 7 of the offline example. Use **←** and **→** to step, **F** to jump to the first failure or **R** to replay.

Updating from Preview 4? Quit the old app and replace it in the same folder. **BloodTrace → About BloodTrace** shows the installed version, build and links to the [release notes](https://github.com/klownDEV/BloodTrace-Preview/releases/tag/v0.8.0-preview.5) and documentation.

## Try subprocesses locally

Choose **Record a run**, then **Install shortcut** if needed. Select **Subprocesses → Copy command**. Inspect and run this example in Terminal. It starts two real local programs without an agent or account.

```sh
~/.local/bin/bloodtrace record run --subprocesses --open -- /usr/bin/false --next /usr/bin/true
```

The timeline selects the failed child. Close the window and run `~/.local/bin/bloodtrace review --last --failures` to see the failure in Terminal.

- **Off by default.** Each run requires `--subprocesses`. Regular agent recordings stay separate. A shell tool you control can invoke this runner explicitly.
- **Direct children only.** Use up to 16 sequential steps, each with an absolute executable path. A normal nonzero exit allows the next step. The default total budget is 30 seconds. Set `--timeout-ms 5000` before `--` for five seconds. An unconfirmed result stays unknown.
- **Use trusted programs.** They run with your permissions in the current folder, with a minimal environment and discarded input and output. They can change files and contact the network. Keep secrets out of arguments and shell history.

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

The recorder saves event types, results, reported timings and counts under `~/.local/state/bloodtrace/`. It omits prompt text, replies, command text and file paths from recordings. Process recordings contain row numbers, parent links, elapsed intervals, observed states, exit codes where known and coverage. They omit system process IDs, arguments, working directory, environment and program output. Metadata can still be sensitive. The agent’s own history and network policies apply separately.

To uninstall, quit BloodTrace and move the app to the Trash. If you installed the shortcut, remove `~/.local/bin/bloodtrace` only after confirming that it links to this app. Your recordings remain in the default folder until you choose to remove them.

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
