---
name: gauntlet-loop-restructure
description: Rewrites any build/creation prompt into Matt Shumer's "Gauntlet Loop" 3-paragraph format — an external quality bar, fan-out sub-agents with a harsh independent critic, and a blind side-by-side stop condition. Use when the user says "gauntlet loop", "gauntlet-ify this prompt", "restructure this prompt", "make this a gauntlet prompt", "fan out sub-agents on this", or wants a vague build request turned into an aim-prompt with critics and a /loop stop condition. Do NOT use for prompts that aren't about building/creating an artifact (game, app, site, design, doc), and do NOT execute the build — this skill only outputs the restructured prompt text.
---

# Gauntlet Loop Restructure

Turns any "build me X" request into the 3-paragraph Gauntlet Loop shape popularized by Matt Shumer (@mattshumer_), originally demonstrated with a 152-word prompt that produced a Three.js Call-of-Duty-style FPS. The pattern's power isn't architectural detail — it's giving the agent an external, inspectable quality bar, permission to decompose the work itself, independent critics who don't see the builder's reasoning, and permission to keep looping until it clears the bar.

This skill only **outputs the restructured prompt**. It does not execute a build, spin up sub-agents, or write project code — unless the user explicitly asks you to run it after seeing it.

**Do not pre-decide the decomposition.** Shumer's own guide is explicit on this: *"You should not decide all of those pieces in advance. Tell the lead agent to do it."* This skill's job is to write the bar, the mechanics, and the stop condition — not to hand the building agent a fixed list of sub-tasks. Where this skill names example AREAS, they are illustrative seeds for the prompt's "...to anything you could think of" clause, never a mandatory decomposition the builder is boxed into.

**Do not mandate parallel execution either.** The actual Claude-of-Duty repo (mshumer/Claude-of-Duty, the reference run the whole pattern is named after) documents this directly in its own postmortem: three rounds of parallel fan-out — one agent per directory — moved the quality score +0.46 but left defects *higher* than they started (60 → 47 → 66), because coupled systems (tonemapping, sky, indirect light) broke each other's assumptions under isolated parallel edits. A single sequential pass with one owner per coupled concern moved the score +1.00 and cut defects 66 → 26. Parallel fan-out is the pattern's headline mechanic, but it is not free, and it actively backfires on tightly coupled work. Leave sequential-vs-parallel to the building agent's judgment the same way decomposition is left to it — don't bake "always parallel" into the restructured prompt.

## The shape (always exactly 3 paragraphs)

**Paragraph 1 — The bar.** State the THING to build, an external REFERENCE it must match or beat (a real, inspectable product/work — not a vague adjective), the intended LOOK/feel, a QUALITY TIER, and 1-2 illustrative AREA examples — closed with "...to anything you could think of" so the agent treats the list as seeds, not a spec, and is free to find its own split.

**Paragraph 2 — The fan-out.** Instruct the agent to decompose the work itself **and decide, per piece, whether it can run in parallel or needs a single sequential owner** — coupled/shared-state work (e.g. anything touching one global rendering, theming, or data-flow system) should default to sequential single-ownership; genuinely independent pieces can fan out. For every item, `/loop` on it and hand it to a **separate** sub-agent whose only job is to critique it — that critic must be described as harsh/ruthless, and told explicitly to send work back if it falls short, while also treating the critic's own diagnosis as fallible: if a fix based on the critic's stated complaint doesn't help, the builder should be told it's allowed to override the critic's diagnosis rather than keep complying literally.

**Paragraph 3 — The stop condition.** Define "done" as each critic being genuinely wowed relative to the REFERENCE, via a **blind** side-by-side comparison (critic doesn't know which is which, states which one looks/works better). Name the tech stack/constraints if any. Close with `/loop until it's utterly perfect. Fan out sub-agents and ultracode.`

See `references/template.md` for the fill-in-the-blank version and `references/worked-examples.md` for transformations across domains (game, marketing site, resume, dataset pipeline).

## Transformation algorithm

1. **Extract or infer the THING** — the concrete artifact the user wants built.
2. **Find a REFERENCE.** This is the part people skip and the part that does the most work. If the user gave one, use it. If not, propose the single most obvious real-world benchmark for that category (a specific competitor, product, or well-known work) and state the assumption inline rather than blocking on a question — the user can swap it.
3. **Pull LOOK + TIER** from whatever adjectives the user used ("clean", "premium", "brutalist," "AAA," "enterprise-grade"). If none given, default TIER to "the best publicly available example of this category" rather than inventing hype language.
4. **Name 1-2 illustrative AREAS, not a full decomposition.** Pick two examples obvious enough to anchor the "...to anything you could think of" clause (e.g. for a game: "textures... physics..."; for a marketing site: "copy... visual design..."). Do not enumerate a complete 4-7 item breakdown and do not treat these examples as the fan-out plan — that decomposition is the building agent's job, not this skill's. If you find yourself listing more than 2 areas, stop and cut it down.
5. **Identify constraints** (tech stack, platform, format) the user mentioned or that are obviously implied. Only state what's known; don't fabricate a stack.
6. **Write the 3 paragraphs** using the template. Keep it tight — the original is 152 words. Paragraph 2 must include the sequential-vs-parallel judgment call and the critic-fallibility clause (see template). Do not add extra paragraphs, headers, bullet points, or meta-commentary inside the prompt itself; the whole point is that it's one dense, plain-prose ask.
7. **If the THING touches live Cloudflare infra** (Workers deploy, D1 migrations, KV/R2 writes, secrets, queues, Workers Assets publish), apply the infra gate — see `references/cloudflare-workers-gate.md` — before finalizing paragraph 2.
8. **Output as a single copy-pasteable block**, followed by a one-line note on what reference/assumption you picked if you had to infer one, and an offer to adjust.

## Rules

- Never expand this into more than 3 paragraphs, and never use bullets/numbered lists inside the restructured prompt — the format's terseness is load-bearing.
- Always keep a real, named, inspectable REFERENCE — "AAA quality" alone is not a bar; "the most recent Call of Duty" is.
- **Never pre-decompose the work.** The prompt should name at most 1-2 illustrative areas before "...to anything you could think of" — it must not hand the builder a fixed checklist. Deciding the split is explicitly the lead agent's job, not this skill's; over-specifying it here is one documented way this skill has been shown to work against the technique it implements.
- **Never mandate parallel fan-out unconditionally.** The restructured prompt should tell the agent to decide sequential-vs-parallel per piece based on coupling, not assume every piece can be worked in isolation — the primary reference run itself shows unconditional parallel fan-out on coupled systems made defects worse, not better.
- The critic in paragraph 2 must be a genuinely separate agent role from the builder, and must be described as harsh — soft critics defeat the pattern. But the critic isn't infallible: the prompt should give the builder room to override a critic's stated diagnosis if fixes based on it aren't working, rather than mechanically complying every round.
- The comparison in paragraph 3 must be blind — this is what stops the critic from grading its sibling agent's homework charitably.
- If the request has no plausible external reference (e.g. something wholly novel with no comparable), say so plainly and offer the closest proxy rather than silently omitting paragraph 1's bar.
- This is a prompt-writing skill, not a build-execution skill. Do not fan out actual sub-agents or start looping unless the user separately asks you to run the resulting prompt.
- Set expectations honestly when helping someone plan a run: even the reference implementation of this technique did not beat its own bar (best score 5.05/10 against real Call of Duty, every blind A/B round won by the real reference) and its score was not monotonic round-to-round. "Keep looping until it wins" is aspirational, not a guarantee — say so if asked what to expect.
- **Cloudflare Workers infra gate:** whenever the build writes to live Cloudflare resources (deploy, D1 migrations, KV/R2 writes, secrets, queues, Workers Assets publish), the loop must stop and get explicit confirmation before any Wrangler CLI operation executes — sub-agents iterate freely against code and local preview (`wrangler dev`) plus read-only MCP calls, but never against live infra unattended. See `references/cloudflare-workers-gate.md` for the exact clause to insert and worked example. This mirrors the existing Wrangler CLI boundary: MCP can read (KV/D1/R2/list Workers), Wrangler-required writes always get a human gate.

## Open test

This skill is the subject of an active test (tracked in Penumbra, project `ed0a44b7-aae9-4048-a33d-da33ae5e9055`, workspace "Gauntlet Loop Skill vs Opus 5 Test"): whether the pre-decomposition instruction (now loosened) and the unconditional-parallel-fan-out instruction (now also loosened) measurably hurt Opus 5 build quality relative to an unconstrained prompt. A Layer 1 pilot (single-session, non-blind) plus primary evidence from the reference implementation's own postmortem (mshumer/Claude-of-Duty) both support the hypothesis; a real Layer 2 test (3 separate Claude Code sessions, Opus 5, blind judge, 3-5 goals) is still pending. If you're asked to help run or extend that test, check the graph for current findings before re-deriving them.
