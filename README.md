# fractera-redis-cache — the fast store of a Fractera node

A native element of the node, built on the Fractera native element template (v0.1.20). It is the fifth element of the node's
memory, next to **data** (the database), **storage** (files), **vectors** and **graph**.

**What it is for.** Applications have busy actions: likes, views, reactions, comments waiting to be written. Writing each one to the
database on every click loads the main application. The fast store is meant to take these counters and queues into Redis, in
memory, and to pass the totals to the database element in batches. The truth stays in the database element, so the fast store
keeps no backup of its own.

## Today: a body

Step 560 (owner 2026-10-22: «final dev will in server later, now only base and body with turn off state») built only the body:

- the element folder, its passport and node contract, a record in the core registry (`WEB4-ITEMS-REGISTRY/web4-items.json`);
- the passport says `power.default: "off"` with its reason (the owner 2026-11-06: «as default turn of both Stripe + Redis»; it had been on
  since step 619): the node installs it turned off, like Stripe; turned on, it is an `auto` element of the load rule (step 663) and wakes
  on a call; `npm run element:power -- cache status` in the core prints its state;
- the core shows it in the left menu, group **Memory**, with the reason on its pages.

**What it does not do yet:** there is no Redis, no door, no transfer of totals, no schedule. Running, it serves its landing (node step 660: what it is for and
where it stands) and nothing else.

## Where it runs

macOS and Linux (owner 2026-10-22: «mac and linux»). Redis is not built for Windows; on Windows the element stays off.

## When it is built further

The next step (on a server, by the owner's word) chooses the engine (Redis or a protocol-compatible one), its doors (through the
database element, `/service/cache/*`, or direct) and how totals reach the database. Any timer or background transfer is a behaviour
of the system and is built only by the owner's word, with its cost in memory named first.

## In the Fractera project

The code is open under the MIT license and the copy on your node is yours. The node installs this element from this repository
(`Fractera/fractera-redis-cache-starter`) by the tag written in the core registry; the core does not let you delete a built-in element
or move its address.

## Callers — who calls, whose key pays, whose history (core step 920)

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
