---
title: "Chaos Overlords: New Chrome"
meta_title: "Chaos Overlords: New Chrome - the 1996 strategy game on Windows, Linux and macOS"
description: "A rewrite of the 1996 turn-based gang-war strategy game that follows the original rule for rule, on Windows, Linux and macOS."
status: "complete"
stacks: ["csharp-monogame", "lockstep-server"]
weight: 1
date: 2026-09-13T00:00:00Z
platforms: ["Windows", "Linux", "macOS"]
repo: "https://github.com/kibertoad/chaos-overlords-new-chrome"
store: "https://www.gog.com/en/game/chaos_overlords"
original:
  title: "Chaos Overlords"
  year: 1996
  developer: "Stick Man Games"
  publisher: "New World Computing"
draft: false
---

*Chaos Overlords* is a turn-based gang war. You hire gangs, send them out into a cyberpunk city, and try to end up owning more of it than the other five overlords before the payroll bankrupts you. It came out in 1996, and the people who played it have been reinstalling it every few years since.

New Chrome is a rewrite of the game. It loads the art, audio and data tables from your copy of the original and runs them on its own engine, so it plays natively on Windows, Linux and macOS.

## What works

You can play a full match in any of the ten original scenarios, against computer players, hot-seat, or online. Hiring, movement, combat, sector control, influence, research, bribes and upkeep follow the original rules as they were recovered from the manual and the executable. Turns resolve deterministically, so a replay plays back the same game move for move. Online matches go through a separate coordination service.

## How close it is

What the original does is written up in the repository's [spec](https://github.com/kibertoad/chaos-overlords-new-chrome/tree/main/spec), which follows the [documentation standard](/documentation-standard/), and the [parity matrix](https://github.com/kibertoad/chaos-overlords-new-chrome/blob/main/PARITY.md) says how much of each spec entry the rebuild does. In November 2026 it covered 225 rules, formats and screens. The code does all of 222. Of those, 208 have been checked by an automated test against evidence from the original, and 14 differ on purpose, each for a reason recorded in the repository's [deviation log](https://github.com/kibertoad/chaos-overlords-new-chrome/tree/main/deviations).

The other three are music rules: starting a program, pausing it while the window is in the background, and applying the volume levels. They work in play. What is left is behaviour around window events that no test has reached yet, and a player cannot hear the difference.

Every improvement planned for the game is in, and the current release is 0.11.0. It is still maintained, and reported problems get fixed.

## Getting it running

1. Own the original. The [GOG release](https://www.gog.com/en/game/chaos_overlords) is the easiest source.
2. Download the installer from [GitHub Releases](https://github.com/kibertoad/chaos-overlords-new-chrome/releases).
3. If setup does not find your install folder, point it there. It checks the original files and imports them locally. The original executable is never run.

The Windows builds are code-signed. The Linux packages are not signed yet, and will get a detached GPG signature. The macOS packages are not signed or notarized yet, so macOS will warn you before opening them.
