# BloodTrace

Find the first failed tool call in a coding agent’s run, even when the CLI exits successfully.

BloodTrace records a new run as a local timeline. Step through failures, compare later events and reopen an interruption. The recording leaves out prompts, replies, commands, file paths and identifiers. Timings and counts can still be sensitive.

## Try Developer Preview 3

1. Open **Releases** and choose **v0.8.0-preview.3**. Download the named **macos-arm64.zip** asset. The automatic source archives contain only this feedback repository.
2. Unzip it and open **Demo.html** in a browser. Use the built-in synthetic example. Find the first failure and the next successful command. This requires no account or model.
3. On an Apple Silicon Mac with macOS 15 or later, open Terminal in the extracted folder. If allowed by macOS, run `./bloodtrace record demo --open`. No installation is required.

This build is ad hoc signed and has no Apple notarization. If macOS blocks launch, keep protections enabled. Use the browser demo and report the block. The archive README covers optional installation, agent setup and limits.

## Give feedback

Use **Issues → New issue → Preview feedback**. Report the first point where you got stuck, or how long the task took. Use fictional project data. Omit all traces, logs, screenshots, account details and private paths. For a privacy incident, stop testing and contact the organizer privately.

This invitation-only repository distributes test builds and collects feedback. It does not contain the implementation.
