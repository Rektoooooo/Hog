# Hog

What's hogging your Mac? A nicer Activity Monitor for macOS 26 and later, on Apple silicon.

**[Download Hog](https://github.com/Rektoooooo/Hog/releases/latest/download/Hog.dmg)**, open the disk image and drag Hog to Applications. It is signed and notarized, and keeps itself up to date.

<p align="center">
  <img src="docs/panel.png" width="360" alt="Hog's menu bar panel: a verdict, four glowing rings, a live graph, the six heaviest apps, and tiles for network and disk">
</p>

**In the menu bar:** two small gauges for CPU and memory. Click for a one-line verdict, glowing rings for CPU, memory, GPU and heat, a live graph of the one you pick, the six heaviest apps, which you can quit from the list, and network and disk with their own small graphs. Everything glides to its next value.

<p align="center">
  <img src="docs/window.png" width="820" alt="Hog's window on the Overview page, with one large graph of CPU, memory and GPU">
</p>

**In the window**
- **Overview**: everything on one page.
- **Apps**: one row per app with its helpers counted in, or every process. Search by name, PID or port. Quit, force quit or pause. Details explain what a system process does.
- **Processor, Memory, Energy & Heat, Network, Disk**: live charts and who uses the most.
- **Ports**: what listens on which port, with a button to free it.
- **Leftovers**: dev servers, simulators and test browsers that kept running after their terminal or editor closed, and a button to quit them together. Hog asks first and shows the whole list.
- **Startup**: the apps and background helpers that start by themselves, and what each one costs on average.
- **History**: the last 24 hours, with the app behind each peak.

<p align="center">
  <img src="docs/leftovers.png" width="820" alt="Hog's Leftovers page: two dev servers and a headless browser are ticked to quit, a database, a simulator and a busy script are not">
</p>

Hog also notices when an app's memory keeps growing, says since when, and can restart the app.

Alerts are off until you turn them on in Settings: an app that keeps a core busy for 10 minutes, an app that keeps growing, heat, tight memory, and a nearly full disk.

The pictures show demo data.

## How it reads the numbers
Partly through interfaces Apple doesn't document (app totals, per-app network traffic, temperatures), so a macOS update can break a reading. Hog has no analytics. It asks GitHub once a day whether there is a new version, which you can turn off in Settings. When you choose to look up a process, it opens a web search in your browser. Hog connects to nothing else.

## What it can't see
macOS doesn't show apps the network traffic of its own services or some VPN extensions, nor ports opened by other users' processes. Processes owned by the system can be watched but not quit. macOS keeps its full list of startup items to itself, so Startup shows what Hog can find without an administrator password, and switching something off happens in System Settings.

## About this repository
It holds Hog's downloads, its updates and [its website](https://hog.sebthe.dev). The source code isn't public.
