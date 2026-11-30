---
title: "Lockstep multiplayer server"
meta_title: "Lockstep multiplayer server: online play for the restorations"
description: "A TypeScript server on Hono that relays turn orders between players, runs on Cloudflare Workers or Node.js, and is written to be reused by any restoration with online play."
weight: 2
draft: false
---

Chaos Overlords is the first restoration with online play, and its server is written to be reused by the others. It is TypeScript on [Hono](https://hono.dev). Matches run in lockstep: every player's machine runs the full simulation, and the server runs none of it. The server collects each turn's orders until every player has submitted, releases them all at once, and compares the state fingerprints the clients report back. If they disagree, the host uploads a snapshot and the other players resync from it. Orders go up as HTTP requests, and the match log comes down as server-sent events.

The same server code runs in two places. The public server for Chaos Overlords, at chaos-overlords.dinorefurb.com, is a Cloudflare Worker that keeps matches in D1, uses one Durable Object per match to push events and enforce turn deadlines, and stores uploaded bug reports in R2. The Node.js build runs on SQLite or PostgreSQL, so anyone can host their own server. Both use [Drizzle](https://orm.drizzle.team) for the database.

The API is defined once as [valibot](https://valibot.dev) schemas with [toad-contracts](https://github.com/kibertoad/toad-contracts). The C# types the game uses to talk to the server are generated from those schemas, and CI fails if the generated code is out of date. Server tests run on [Vitest](https://vitest.dev), against SQLite, PostgreSQL and a local copy of the Cloudflare runtime. The server packages are published to npm under `@chaos-overlords`.
