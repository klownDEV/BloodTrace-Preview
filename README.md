<a href="https://klowndev.github.io/BloodTrace-Preview/"><img src="docs/replay.png" width="100%" alt="BloodTrace Developer Preview. A Codex command failed at event 07. Open the interactive timeline."></a>

<h1 align="center">BloodTrace</h1>
<p align="center"><strong>A local flight recorder for AI coding agents.</strong><br>
See which command failed, what changed next and how the run ended.</p>

<p align="center">
  <strong><a href="https://klowndev.github.io/BloodTrace-Preview/">Open the interactive demo →</a></strong>
  &nbsp; · &nbsp; Five synthetic runs &nbsp; · &nbsp; No install or sign-in
</p>

## Follow one failed command

A coding agent can finish a turn with a failed command buried halfway through it. In this Codex CLI example, select a pulse to inspect the event. The spacing shows order. Each link opens that exact moment.

[**#07 · Exit 1**](https://klowndev.github.io/BloodTrace-Preview/#event-7) &nbsp;→&nbsp; [**#09 · Files changed**](https://klowndev.github.io/BloodTrace-Preview/#event-9) &nbsp;→&nbsp; [**#11 · Exit 0**](https://klowndev.github.io/BloodTrace-Preview/#event-11)

The later command succeeded. Was it the same command? The recording omits command text, so that question stays open. You know where to check before trusting the result.

## Explore four more runs

| Agent | Open the event | What to look for |
| :--- | :--- | :--- |
| Gemini CLI | [Tool error](https://klowndev.github.io/BloodTrace-Preview/#tool-3) | A tool failed even though the turn reported success. |
| Claude Code | [API retry](https://klowndev.github.io/BloodTrace-Preview/#retry-3) | The request ran again within the same session. |
| OpenCode | [Output limit](https://klowndev.github.io/BloodTrace-Preview/#limit-5) | A tool succeeded, then a length limit cut the answer short. |
| Codex CLI | [Interrupted turn](https://klowndev.github.io/BloodTrace-Preview/#stop-4) | A command started and its outcome is still unknown. |

## What the preview includes

**The browser demo** lets you explore 32 events checked against BloodTrace. Use the arrows to step through a run or copy the address of a selected event. This static page has no file upload, model connection or tracking scripts.

**The private Mac app** records new agent runs locally. Its timeline keeps event types, results, reported timings and counts. Prompts, replies, commands and file paths stay out of the recording. Even metadata can be sensitive. The recorder and viewer are built with Blood. The app and its source stay private during this preview.

## Help shape the next build

[Give feedback on the demo](https://github.com/klownDEV/BloodTrace-Preview/issues/new?template=feedback.yml). Could you find the failed command and the next successful result? **Issues are public.** Use only the synthetic examples. Leave out screenshots, logs, recordings, personal details and anything from your own projects.
