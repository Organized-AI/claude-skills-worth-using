# Cloudflare Workers Infra Gate

When the THING is a Cloudflare Worker (or touches D1/KV/R2/secrets/deploy), the standard 3-paragraph shape stays intact, but paragraph 2 gets one added clause and the loop mechanics change underneath it: sub-agents fan out and iterate freely against code, local preview (`wrangler dev`), and read-only MCP calls (KV/D1/R2 reads, listing Workers) — but nothing that writes to live infra runs inside the loop unattended.

## The gate

Apply this whenever the build touches real Cloudflare resources: Workers deploy, D1 migrations, KV key writes, R2 object writes, secrets, queues, or Workers Assets publish. Consistent with the CF MCP/Wrangler boundary: MCP tools can read (KV get, D1 query, R2 list, list Workers) freely inside the loop; anything requiring the Wrangler CLI is gated.

**Gated operations (require confirmation before executing):**
- `wrangler deploy`
- `wrangler d1 migrations apply`
- `wrangler secret put`
- `wrangler r2 object put` / delete
- `wrangler kv key put` / delete
- `wrangler queues` operations
- Any Workers Assets publish

**Add this clause to paragraph 2**, right after the fan-out/critic sentence:

> "...Sub-agents may iterate freely against code and a local preview, but any Wrangler CLI operation — deploy, secrets, D1 migrations, R2 or KV writes — must stop and confirm with me before executing, listing exactly what will change."

**Mechanics of the gate:**
1. Sub-agents build and critique against `wrangler dev` / local preview + read-only MCP calls. The `/loop` runs freely at this layer — no infra risk, cheap iterations.
2. Once a sub-agent's item is critic-approved locally, it stops before the real write and surfaces a one-line diff of what would change (e.g. "D1 migration 0004_add_index.sql — adds index on users.email", "wrangler deploy — routes /api/* to worker v12").
3. The user confirms (or the plan's "## Wrangler CLI Prerequisites" section, if this came out of a phased plan, is what's actually run) before the write executes.
4. Only after confirmation does that item count as "done" for the blind-comparison stop condition in paragraph 3 — the reference comparison should ideally run against the live confirmed deploy, not the local preview, since that's the artifact that actually matters.

**Why gate here and not elsewhere:** the FPS/landing-page/résumé versions of this pattern operate on artifacts that are safe to regenerate endlessly — a bad iteration just gets discarded. Live Cloudflare infra doesn't have that property: a rejected D1 migration or premature deploy is a real side effect (orphaned KV keys, a broken route going live between loop iterations, deploy quota burned). The gate keeps the exploratory, iterate-until-wowed spirit of the Gauntlet Loop for everything that's actually reversible, and inserts a human checkpoint at exactly the boundary that isn't.

## Example (gated)

**Input:** "build me a Cloudflare Worker API for user auth with D1"

**Output:**

I want you to build a Cloudflare Worker authentication API at the level of a well-run production auth service (Clerk/Auth0-grade correctness, not necessarily their UI). It should be utterly reliable and secure, with every single thing done at production-grade quality—from token validation to rate limiting to anything you could think of.

Fan out sub-agents and have sub-agents tackle each one individually so that the API is utterly perfect. You should /loop on each item and have a separate sub-agent check it functionally against a local preview to ensure it meets that bar. That separate sub-agent should be a really harsh critic, and if it doesn't meet the bar, it should keep going. Sub-agents may iterate freely against code and `wrangler dev`, but any Wrangler CLI operation — deploy, secrets, D1 migrations, R2 or KV writes — must stop and confirm with me before executing, listing exactly what will change.

Don't stop until each sub-agent is utterly wowed with the quality when compared with a reference implementation of token-based auth on Workers + D1. It should literally compare them side by side blind and say which one is more robust. Do this in TypeScript on Cloudflare Workers with D1. /loop until it's utterly perfect on the local preview, then confirm before deploying.
