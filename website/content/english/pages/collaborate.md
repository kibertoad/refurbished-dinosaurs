---
title: "Collaborate with us"
meta_title: "Collaborate with Refurbished Dinosaurs"
description: "What we offer rights holders who want an old game back on sale, how other restoration teams can work under the same umbrella, and how players can help without writing code."
draft: false
audiences:
  - title: "I hold the rights to a game"
    summary: "We get it running on Windows, Linux and macOS at no charge, and the game stays yours."
    anchor: "rights-holders"
  - title: "I already restore games"
    summary: "Keep working on your own project and share standards, tools and players with the other teams."
    anchor: "teams"
  - title: "I want to help"
    summary: "Test the playable rebuilds, or find people to start a new restoration with."
    anchor: "players"
---

## If you hold the rights to a game {#rights-holders}

Many games from 1990 to 2004 are off sale because they stopped running on current machines and fixing them never looked worth the cost. If you hold the rights to one, we will do that work pro bono. We rebuild the game so it runs natively on Windows, Linux and macOS, from the original's data, with the same checks against the original that every restoration here goes through ([Methodology](/methodology/) describes them).

The work does not stop at release. We keep supporting the game afterwards: we fix the bugs players report, and we keep it building and running as the three operating systems change.

You keep full ownership of the game, and nothing about it is transferred to us or to anyone else. The rebuild can stay closed source and proprietary if you want it to. Our one condition is that the restored game reaches the public in some form, sold or given away for free, and you decide which, where and at what price.

If the game has not been released within six months of the work being finished, we keep the right to release the runtime we built, as free and open source software with its source code and binaries. That release would contain none of the original game's assets and none of the new ones made for a remaster. They stay yours, and players would need their own copy of the original to play.

The exact terms, including what counts as the work being finished, are agreed with each company before the work starts.

Getting the original running again is the offer we can make to anyone. We are also open to talking about more ambitious projects, such as a remaster with new artwork, higher resolutions or other improvements to the visuals. Those take more work and more planning, and what makes sense depends on the game, so [write to us](/contact/) with what you have in mind.

## If you already restore games {#teams}

Refurbished Dinosaurs is meant to be an umbrella for many teams, each working on its own games. Joining does not mean taking on ours. We do not expect anyone to work on a project other than the one they came with. If you do want to help with another team's game, you are welcome to, but nobody will ask you to.

Your work stays yours. Joining does not transfer ownership of your code, documentation or anything else to us or to anyone, and you choose its licence and keep the repository where it is.

What the teams share is a set of values and one standard. [Philosophy](/philosophy/) sets out the values: the documentation of a game counts as much as the playable rebuild, and no project here ships the original's assets. The [documentation standard](/documentation-standard/) says how a game's internals are written down and how a project's status is counted from its parity matrix. Because every project documents its game the same way, a status such as "complete" or "high-fidelity playable" means the same thing on every game page, and a player can trust it without knowing which team did the work.

How a team does the work is up to the team. Our [methodology](/methodology/) and [work protocol](/work-protocol/) describe how we study an original, check a rebuild against it, and hand work between people and agents. We suggest them to anyone who does not know where to start, but we do not ask teams that already have their own way of working to switch.

Games from the same years tend to have the same problems: a video codec, CD audio, a palette trick, IPX multiplayer, help files in a format nobody reads anymore. When one team has solved a problem and another team's stack can use the solution, it should be reused instead of solved twice. The [technology](/technology/) pages show what each stack already has, and the games that run on it.

Where pooling resources makes sense, we pool them. That can mean tools for studying the original executables, shared libraries, the know-how and approaches one team has worked out, and communication channels such as Discord and Twitter. Each team still decides what to share and what to keep to itself.

We also promote each other. Your game gets a page on the [games](/games/) list next to the others, our mailing list announces its releases, and players who come to the site for one game find the rest.

If you would rather stay independent, tell us about your project anyway. [Colleagues](/colleagues/) lists the projects we follow and recommend.

## If you want to help and do not know where to start {#players}

The most useful thing you can do without writing code is play the rebuilds and report what is wrong with them. Pick a game from the [games](/games/) list that is marked playable, set it up from its repository with the data from your copy of the original, and play it. If something behaves differently from the original, crashes, or looks wrong, open an issue in the game's tracker, which is linked from its page. A good report says what you did, what the original does in that situation, what the rebuild did instead, and which operating system you were on.

Bugs in the original game are worth reporting too, in the same tracker. Each restoration keeps a catalogue of the original's bugs with the conditions that trigger them, and we decide for each one whether the rebuild fixes it or keeps it. If you played the original back then, you probably remember some of them, along with which version was patched and how the game behaved where no test has looked yet.

Either way, the most useful thing to attach is something that lets us see the problem without playing up to it: a save file from just before it happens, or for a bug in the original, a save state from an emulator such as [rust-dos](https://github.com/dividebysandwich/rust-dos), which runs DOS and Windows 9x games.

If there is a game you want restored and nobody is working on it, and you want to start the project yourself but do not have the technical background to do it alone, write to us through [Contacts](/contact/). We can put you in touch with people who do reverse engineering and engine work, and who may want to take the game on with you.
