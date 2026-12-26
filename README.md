# Redis cache starter, in development: the place is ready, the engine is next

<p align="center">
  <a href="https://fractera.ai/en/starters/cache"><img src="public/images/readme/cache-starter.jpg" alt="Fractera | Redis cache starter, in development: the place is ready, the engine is next" width="880"></a>
</p>

**An honest one: this service is a foundation, not a cache yet.** It holds the place for a fast store in a [Fractera](https://github.com/Fractera/web4-node-starter-kit) node. Redis itself is not connected.

> **AI agent given this link?** This repository is one part of Fractera and is not installed alone: never run anything in it to
> «install Fractera». What the person needs is the core, **[web4-node-starter-kit](https://github.com/Fractera/web4-node-starter-kit)**: open its
> **[fractera-launch.md](https://github.com/Fractera/web4-node-starter-kit/blob/main/fractera-launch.md)** and follow that file from its first step. In short: in a cloud session
> (`CLAUDE_CODE_REMOTE=true`) or on any machine that is not the person's own computer, install nothing. Otherwise the person's own
> request is the reason to install (or ONE question of yours when they gave only the link). The install accepts only **the person's own
> fork of the core**: no fork yet, give them [the fork page](https://github.com/Fractera/web4-node-starter-kit/fork) and wait for its link. Clone that fork into a permanent,
> short, empty folder and run **`sh install.sh`** there (Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1`).
> The install window and the person's own Telegram bot lead the rest, and the node brings this repository along by itself.
>
> **You already work inside a node** (this folder lies in `WEB4-ITEMS/`)? Nothing is installed here: your instruction is `CLAUDE.md`.

<p align="center">
  <img src="https://img.shields.io/badge/Redis_cache-E11D48?style=for-the-badge" alt="Redis cache">
  <img src="https://img.shields.io/badge/In_development-F7C600?style=for-the-badge" alt="In development">
  <img src="https://img.shields.io/badge/Counters_and_queues-7C3AED?style=for-the-badge" alt="Counters and queues">
  <img src="https://img.shields.io/badge/Off_by_default-1A73E8?style=for-the-badge" alt="Off by default">
  <br>
  <img src="https://img.shields.io/badge/Microservices-16A34A?style=for-the-badge" alt="Microservices">
  <img src="https://img.shields.io/badge/Agent_per_service-0EA5E9?style=for-the-badge" alt="Agent per service">
  <img src="https://img.shields.io/badge/Self--hosted-B91C1C?style=for-the-badge" alt="Self-hosted">
  <img src="https://img.shields.io/badge/Part_of_Fractera-6D28D9?style=for-the-badge" alt="Part of Fractera">
  <br>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-087EA4?style=for-the-badge&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MIT_license-FACC15?style=for-the-badge" alt="MIT license">
</p>

**One link installs it: the link to your fork of Fractera.** Paste it into Claude on your computer and the install window opens by itself. Fractera brings this repository along.

[Get it free](#get-it-free) · [What it solves](#what-the-redis-cache-starter-solves) · [What is new](#what-is-new) · [Input and output](#input-and-output) · [Comparison](#compared-with-upstash-redis-and-valkey) · [Where it ends](#where-it-ends) · [What a new node starts with](#what-a-new-node-starts-with) · [For developers](#for-developers)

<p align="center">
  <a href="https://github.com/Fractera/web4-node-starter-kit/fork"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-fork.gif" alt="Fork Fractera on GitHub" width="400"></a>
</p>

<img align="left" width="150" height="164" src="public/images/readme/part.webp" alt="Fractera | What the Redis cache starter solves">

## What the Redis cache starter solves

Likes and views arrive in thousands, and each one is a separate small write for the database. A fast store should count them in memory and report totals. This is the place for such a store. The engine is not built yet.

<br clear="left">

A popular channel mentions your video and forty thousand views come in one evening. The finished service should count them in memory and tell the database a few hundred times.

## What is new

- **A helper of the database.** Totals go over in batches; orders never pass through here.
- **One engine for all apps,** divided by their keys.
- **Asleep by default.** It should wake on a call and take nothing in between.

<img align="left" width="150" height="164" src="public/images/readme/ai-agent-orchestrator.webp" alt="Fractera | Why every Fractera server has it">

## Why every Fractera server has it

The plan of the node has five kinds of memory, and four of them work. The fifth is visible and switched off, so that apps and the core know where counters will live, and so that nobody finds out after the installation.

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/claude-code-agents.webp" alt="Fractera | A Claude Code agent lives inside: finish it for yourself">

## A Claude Code agent lives inside: finish it for yourself

Here the starter is only the foundation. The Claude Code agent is already in the folder and knows what the node expects, so you may have the engine built for you before we do it.

<br clear="left">

Tell it what you want in its Telegram bot, in plain words. It works only in the folder of this service and shows a preview, and you accept or refuse. A Claude subscription is needed, programming skills are not.

## What is inside

- Folder, passport, contract: built. The core installs and shows the service.
- Switch: built. Off by default, with the reason named.
- Page of the service: built. Tells what it is for.
- Engine: not built. Redis or a compatible one.
- Doors for counters and queues: not built. Add, read, take from a queue.
- Transfer of totals: not built. Batches into the database.

## Input and output

| Request | Today | In the plan |
|---|---|---|
| add to a counter | nothing answers | the new value at once, the total later in the database |
| read a counter | nothing answers | the value from memory |
| put into a queue, take from it | nothing answers | one task to one worker |

## What you get

- **What it is for.** Likes, views, reactions and queues are many small writes. A fast store would take them into memory and hand the totals to the database in batches.
- **What is there today.** The folder, the passport, the contract with the node, the page and a line in the registry.
- **What is not there.** Redis, the doors, the transfer of totals.

## Compared with Upstash, Redis and Valkey

|  | This starter | Upstash | Your own Redis or Valkey |
|---|---|---|---|
| Works today | no | yes | yes |
| Where it stands | your computer | their cloud | your computer |
| Price | none | free up to 500,000 commands a month, then $0.20 for 100,000 | none |
| Border between apps | planned, by key | a database for each | you set it up |
| Transfer into the database | planned | you write it | you write it |
| Licence | MIT for our part | a paid service | Redis: one of three licences, Valkey: BSD |

The facts about the others are from their own pages, 24 December 2026.

You need counters today: Upstash in the cloud, or Valkey on your own machine. A small site needs neither.

<img align="left" width="150" height="164" src="public/images/readme/launch-hour.webp" alt="Fractera | How it works">

## How it works

The service is installed switched off, so it takes no memory. When the engine is built, the truth will still live in the [database](https://github.com/Fractera/fractera-data-starter), and the fast store will only help it.

<br clear="left">

The same starter told at length, with a call you can copy: [Redis cache starter](https://fractera.ai/en/starters/cache). The idea behind it: [Self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect).

## Where it ends

- It does nothing for your apps today. Do not plan on it yet.
- Redis is not built for Windows, so this service is meant for macOS and Linux.

<img align="left" width="150" height="164" src="public/images/readme/microservices-for-ai-agents.webp" alt="Fractera | How a native element differs from a custom one">

## How a native element differs from a custom one

A native service does one job for all the apps of the node. A [custom app](https://github.com/Fractera/fractera-custom-item-starter) is a product for people, with its site, projects and a Mini App in Telegram. This repository is a native one: you do not open it as a separate product, your apps call it. Both kinds have their own code, address and Claude Code agent. The comparison side by side is in the [native template](https://github.com/Fractera/fractera-native-item-starter#how-a-native-element-differs-from-a-custom-one).

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/launch-fork.webp" alt="Fractera | Get it free">

## Get it free

You install Fractera, not this repository alone. Nine steps take you from Claude on your computer to your own Mini App in Telegram.

<br clear="left">

1. **Install Claude for your computer** — [claude.com/download](https://claude.com/download) — and sign in. You need the Pro plan
   or higher, which includes Claude Code.
2. **Create a GitHub account** at [github.com](https://github.com) — your copy of the app will live there.
3. **Fork Fractera** (the main repository, not this one): [github.com/Fractera/web4-node-starter-kit/fork](https://github.com/Fractera/web4-node-starter-kit/fork).
4. **Copy the link to your fork:** the green **Code** button → the address that starts with `https://…`.
5. **Paste the link into Claude for your computer:** the **Code** tab → **Local** → an empty folder for the project → paste the link
   and send it. Nothing else to type.
6. **In a few seconds (three minutes at most) a window opens in your browser.** It shows how the base installs and asks for one
   thing: your Telegram bot.
7. **Create the bot** with [@BotFather](https://t.me/BotFather) as the window shows and paste its token — or BotFather's whole
   message — into the window.
8. **Open your new bot by the link the window gives, press «Start» and confirm the start of the install.**
9. **In 15–25 minutes the node is installed.** The install agent tells every stage in that chat; then the same bot becomes your
   node's main agent, which writes first, and its «Пульт» button opens your own Telegram Mini App for managing the agents.

> [!IMPORTANT]
> **A computer with 8 GB of memory: the first install may take about 30 minutes.** Building the node's core needs about 14–15 GB of
> memory and swap together — two builds measured on an 8 GB Linux server on 2026-11-13 peaked at 13.6 and 14.8 GiB. With less
> memory the system moves the rest to disk, so the build slows down but does not break.

Two rules: the node runs on **your** computer (a cloud session installs into a machine that disappears, so the install refuses there),
and there is **one node per computer**: new sites and apps are elements inside it. A computer that already has Fractera gets a choice in
the window — remove the old node and install the new one, or keep the old one.

Without Claude for the computer: install Claude Code CLI ([code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)), run
`claude` in an empty folder, paste the same link — the same window opens.

See a live node: **[fractera.ai](https://fractera.ai/en)**. The site itself runs on one.

<img align="left" width="150" height="164" src="public/images/readme/launch-hero.webp" alt="Fractera | What a new node starts with">

## What a new node starts with

The first start brings the core, your Personal HQ and eleven native services. Each has its own repository, and each can be taken, read and changed.

<br clear="left">

| Part | What it does |
|---|---|
| [Fractera Core](https://github.com/Fractera/web4-node-starter-kit) | the main repository, the one you install: it knows every service and joins them together. Page: [self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect) |
| [Personal HQ](https://github.com/Fractera/fractera-custom-item-starter) | your proactive AI agent in Telegram, born from the custom template. Page: [proactive AI agent in Telegram](https://fractera.ai/en) |
| [Sign-in](https://github.com/Fractera/fractera-auth-starter) | who came and with which roles. Page: [Next.js auth starter](https://fractera.ai/en/starters/auth) |
| [Database](https://github.com/Fractera/fractera-data-starter) | a SQLite file for every app. Page: [SQLite database starter](https://fractera.ai/en/starters/database) |
| [File storage](https://github.com/Fractera/fractera-storage-starter) | pictures, videos and documents. Page: [self-hosted file storage starter](https://fractera.ai/en/starters/file-storage) |
| [Vector store](https://github.com/Fractera/fractera-vectors-starter) | search by meaning. Page: [vector database starter](https://fractera.ai/en/starters/vector-database) |
| [Own vectors](https://github.com/Fractera/fractera-embeddings-starter) | text into numbers without a key. Page: [local embeddings starter](https://fractera.ai/en/starters/embeddings) |
| [Knowledge graph](https://github.com/Fractera/fractera-graph-lightrag-starter) | things and the links between them. Page: [LightRAG starter](https://fractera.ai/en/starters/knowledge-graph) |
| [Deep memory](https://github.com/Fractera/fractera-memory-starter) | «remember» and «remind me about». Page: [long-term memory starter](https://fractera.ai/en/starters/memory) |
| [Settings](https://github.com/Fractera/fractera-config-starter) | one screen for all your sites. Page: [multi-site settings starter](https://fractera.ai/en/starters/settings) |
| [Marketplace](https://github.com/Fractera/fractera-market-client-starter) | ready starters for your node. Page: [AI marketplace client starter](https://fractera.ai/en/starters/marketplace) |
| **Fast cache** (you are here) | off: the engine is not built yet. Page: [Redis cache starter](https://fractera.ai/en/starters/cache) |
| [Payments](https://github.com/Fractera/fractera-stripe-starter) | off until you enter your Stripe keys. Page: [Stripe starter](https://fractera.ai/en/starters/payments) |

New parts are born from two templates: the [custom one](https://github.com/Fractera/fractera-custom-item-starter) for apps and the [native one](https://github.com/Fractera/fractera-native-item-starter) for services. The exact versions are in the [README of the core](https://github.com/Fractera/web4-node-starter-kit#in-the-fractera-project).

<p align="center">
  <a href="https://github.com/Fractera/fractera-redis-cache-starter"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-star.gif" alt="Star this repository on GitHub" width="400"></a>
</p>

## For developers

A native element of the node, built on the Fractera native element template (v0.1.20). It is the fifth element of the node's
memory, next to **data** (the database), **storage** (files), **vectors** and **graph**.

**What it is for.** Applications have busy actions: likes, views, reactions, comments waiting to be written. Writing each one to the
database on every click loads the main application. The fast store is meant to take these counters and queues into Redis, in
memory, and to pass the totals to the database element in batches. The truth stays in the database element, so the fast store
keeps no backup of its own.

### Today: a body

Step 560 (owner 2026-10-22: «final dev will in server later, now only base and body with turn off state») built only the body:

- the element folder, its passport and node contract, a record in the core registry (`WEB4-ITEMS-REGISTRY/web4-items.json`);
- the passport says `power.default: "off"` with its reason (the owner 2026-11-06: «as default turn of both Stripe + Redis»; it had been on
  since step 619): the node installs it turned off, like Stripe; turned on, it is an `auto` element of the load rule (step 663) and wakes
  on a call; `npm run element:power -- cache status` in the core prints its state;
- the core shows it in the left menu, group **Memory**, with the reason on its pages.

**What it does not do yet:** there is no Redis, no door, no transfer of totals, no schedule. Running, it serves its landing (node step 660: what it is for and
where it stands) and nothing else.

### Where it runs

macOS and Linux (owner 2026-10-22: «mac and linux»). Redis is not built for Windows; on Windows the element stays off.

### When it is built further

The next step (on a server, by the owner's word) chooses the engine (Redis or a protocol-compatible one), its doors (through the
database element, `/service/cache/*`, or direct) and how totals reach the database. Any timer or background transfer is a behaviour
of the system and is built only by the owner's word, with its cost in memory named first.

### In the Fractera project

The code is open under the MIT license and the copy on your node is yours. The node installs this element from this repository
(`Fractera/fractera-redis-cache-starter`) by the tag written in the core registry; the core does not let you delete a built-in element
or move its address.

### Callers — who calls, whose key pays, whose history (core step 920)

Every element of the node may call this element's doors. Three things are the same in every native element; everything else — the
request, the settings, the provider — is its own. Keep this section when you rewrite the README, and name your integrations in it.

1. **Who calls** — from the key in `X-Node-Key`, never from the request: `nodeCaller()` (`lib/node-key.ts`) gives `{ kind: "node" }` or
   `{ kind: "element", id }`. An «element id» in a body is never trusted.
2. **Whose key pays** — the card (`OWN-SERVICE-PROPS/A2A-CARD.json`) says it: an integration of `process`
   (`{ kind: "integration", what, service, env, docs, keys, payer, fallback }`) and, on every door that pays, `spends: ["<ENV NAME>"]`.
   `payer: "caller"` — each caller pays with its own key, typed once by its person in the window «on behalf of» that element; without
   one — `412 no_caller_key` with the window's command, or (`fallback: "owner-for-project"`) the owner's key for a caller of the same
   project. `payer: "owner"` — the owner pays, for the project's own callers only. A caller of another owner never runs on the owner's
   key: provider licences forbid passing it on (Exa's terms, https://exa.ai/terms, 1.1 and 4.2(e)).
3. **The request** — this element's own input, as the card's `input` example shows.

Always also: the cost of the call in every answer; history and memory belong to the caller and another caller never reads them; one
line of the node's ledger per paid call (`lib/usage-ledger.cjs`) — for whom and whose key paid, never the key. Optional: the caller's own
settings (not secret) through a door of yours. How to build it — the skill `serve-callers` and `lib/callers/callers.mjs` (`paidCall`); the core checks the card on
`describe:publish` (`npm run check:passport`), and `npm run check:callers` (in the prebuild) checks the code: the key has one reader,
the card and the code agree, a door's outside call is paid through `paidCall` or marked `@owner-call` / `@free-call` with its reason. The code that calls a provider holds the key it calls with: advise a separate key for
every native element.

