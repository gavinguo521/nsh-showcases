# QU Studio

QU Studio is a native desktop workspace for macOS, Windows and Linux that turns the coding agents you already installed and signed in to into a coordinated team. Instead of juggling terminals and chat tabs, you talk to one personal assistant, Q. Q breaks your request into tasks on a shared board, assigns them to agent sessions on your computers, keeps watch, checks the results, and calls you only when a decision or sign-off is yours.

![The QU Studio task board with active Claude Code and Codex sessions, multi-project navigation and live quota indicators](preview0.png)

## You only do three things

Tell Q what you want in plain words, make the calls that belong to you, and sign off on finished work. Q and the system handle the rest: splitting work into tasks and versions, picking a computer with room and quota left, chasing stalled runs, retrying when quota resets, and merging accepted branches.

![Q summarizing release readiness with an interactive live card directly inside the conversation](preview1.png)

## Your own agents, your own accounts

QU Studio runs the coding agent CLIs you already use—including Claude Code, Codex, and any agent in the ACP registry—with your own subscriptions or API keys. It does not bundle models or sign in on your behalf. Every session remains visible in the sidebar, so you can open it, inspect live code diffs, check the integrated terminal or browser pane, or step in at any moment.

![An active Claude Code session in dark mode alongside the side-by-side code diff pane](preview2.png)

## Prototypes as the acceptance standard

For interface changes, QU Studio draws and finalizes a prototype first. When an agent submits the implementation, Q runs objective checks—tests, builds, and visual comparisons—before presenting the prototype and build side by side for one-glance acceptance.

## Built for real projects and multiple computers

- **Many computers, one team:** Link a laptop and an always-on desktop over end-to-end encrypted connections. New tasks route automatically to whichever machine has available slots and remaining quota.
- **Safe to hand off:** Uncommitted changes are never touched without asking, deletions move to the system trash, and irreversible actions such as pushing, releasing, or posting externally wait for your explicit approval.
- **Stay in the loop anywhere:** Pair companion iOS and Android apps, or talk to Q through Slack, Telegram, Feishu (Lark), or WeChat to check progress and approve decisions away from your desk.
- **Standing Staff & Duty mode:** Schedule recurring agents for routine triage or nightly checks with daily usage caps, and let Q handle routine approvals while you are away and leave a single duty report when you return.

## Built with Native Shell

QU Studio's desktop client is built with Native Shell across macOS (AppKit), Windows (Win32), and Linux (GTK), over a single Rust background daemon that keeps every agent session running even when the window is closed. Replacing Chromium with native views and system webviews cut startup time by more than half, reduced idle memory use, and shrank the installer by nearly 50%. The app supports light and dark themes and nine languages, with custom Rust extensions for an integrated browser, terminal emulator, interactive live UI cards, and remote desktop streaming.

[QU Studio website](https://qu.studio)
