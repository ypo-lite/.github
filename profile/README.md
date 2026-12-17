<p align="center">
  <img src="https://raw.githubusercontent.com/ypo-lite/ypo-lite/main/docs/ypo-lite_logo.png" alt="Ypo-Lite logo" width="180">
</p>

<h1 align="center">Ypo-Lite</h1>

<p align="center">
  <strong>Small, fast and flexible tools. Open source, with no telemetry.</strong>
</p>

---

Ypo-Lite is a home for tools and applications that do their job well without weighing on your machine. We believe a utility that runs all day should cost very little, start quickly, adapt to the way you work and keep your data to yourself.

The project started as the Rust rewrite of the [GUIPro](http://glatigny.github.io/guipro/) utilities. It keeps what made them useful, leaves the legacy behind, and is open to new tools that follow the same principles.

## Our principles

| Principle | What it means |
| --- | --- |
| 🪶 **Small memory footprint** | Memory is a feature. We avoid heavy runtimes and unnecessary background services, and we think twice before adding a dependency. |
| ⚡ **Performance** | A tool should react immediately and stay out of the way when you don't need it. |
| 🔧 **High flexibility** | Your workflow comes first. Behavior is configurable, so the tool adapts to you. |
| 🎯 **One app, one goal** | Each application focuses on a single job. Pick the ones you need and ignore the rest. |
| 🔒 **No telemetry** | No usage tracking, no analytics. What you do with our tools is your business. |
| 📖 **Fully open source** | All the code is public: read it, audit it, build it, change it. |
| 🤝 **Community oriented** | Bug reports, ideas, documentation and code are all welcome. |

When these goals pull in different directions, we favor staying light and focused. A feature that costs a lot for a small gain probably doesn't belong.

## Tools

The current tools are native Windows tray applications, written in Rust.

| Tool | What it does |
| --- | --- |
| **[Y-Snap](https://github.com/ypo-lite/ypo-lite/blob/main/y-snap/README.md)** | Manage windows with hotkeys, mouse gestures and an overlay |
| **[Y-Pop](https://github.com/ypo-lite/ypo-lite/blob/main/y-pop/README.md)** | Launch programs from a tray menu, or find them by typing a few letters |
| **[Y-Coustic](https://github.com/ypo-lite/ypo-lite/blob/main/y-coustic/README.md)** | Control the volume of your system, microphone and applications |

Each one has an optional settings app. These use WinUI 3 and need more memory than the tools themselves, which run fine without them.

➡️ **[Download the latest release](https://github.com/ypo-lite/ypo-lite/releases/latest)** or browse the **[main repository](https://github.com/ypo-lite/ypo-lite)**.

## What's next

Ypo-Lite is not limited to the GUIPro rewrite. Ideas we are developing/exploring:

- **Y-Plore**: a file explorer with low memory use.
- **Y-Dit**: an advanced text editor with small footprint.
- **Y-Code**: a light IDE (fusion between Y-Plore and Y-Dit).
- **Y-Term**: a terminal-like companion for working on code, with Git commands, diffs and builds close at hand.

These are directions, not promises: their scope may change, and there is no release date. Other tools may join them, as long as they follow the principles above.

## Get involved

- 🐛 **Found a bug?** Open an issue in the repository of the tool.
- 💡 **Have an idea?** Tell us what you are trying to do, not only which feature you would like.
- 📝 **Want to help?** Documentation fixes are as welcome as code.
- 🔧 **Ready to contribute code?** Read the project's [contributing guide](https://github.com/ypo-lite/ypo-lite/blob/main/CONTRIBUTING.md), and open an issue before starting anything large.
- 🛡️ **Found a security problem?** Please [report it privately](https://github.com/ypo-lite/ypo-lite/security/advisories/new), not in a public issue.

---

<p align="center"><em>Do one thing, do it well, and stay light.</em></p>
