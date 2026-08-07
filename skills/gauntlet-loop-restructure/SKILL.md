---
name: gauntlet-loop-restructure
description: Rewrites any build/creation prompt into Matt Shumer's "Gauntlet Loop" 3-paragraph format — an external quality bar, fan-out sub-agents with a harsh independent critic, and a blind side-by-side stop condition. Use when the user says "gauntlet loop", "gauntlet-ify this prompt", "restructure this prompt", "make this a gauntlet prompt", "fan out sub-agents on this", or wants a vague build request turned into an aim-prompt with critics and a /loop stop condition. Do NOT use for prompts that aren't about building/creating an artifact (game, app, site, design, doc), and do NOT execute the build — this skill only outputs the restructured prompt text.
---

# Gauntlet Loop Restructure

Turns any "build me X" request into the 3-paragraph Gauntlet Loop shape popularized by Matt Shumer (@mattshumer_), originally demonstrated with a 152-word prompt that produced a Three.js Call-of-Duty-style FPS. The pattern's power isn't architectural detail — it's giving the agent an external, inspectable quality bar, permission to decompose the work itself, independent critics who don't see the builder's reasoning, and permission to keep looping until it clears the bar.

This skill only **outputs the restructured prompt**. It does not execute a build, spin up sub-agents, or write project code — unless the user explicitly asks you to run it after seeing it.

## The shape (always exactly 3 paragraphs)

**Paragraph 1 — The bar.** State the THING to build, an external REFERENCE it must match or beat (a real, inspectable product/work — not a vague adjective), the intended LOOK/feel, a QUALITY TIER, and a non-exhaustive list of AREAS it must nail — closed with "...to anything you could think of" so the agent treats the list as illustrative, not exhaustive.

**Paragraph 2 — The fan-out.** Instruct the agent to decompose the work itself and fan out sub-agents, one per area/item, each working independently. For every item, `/loop` on it and hand it to a **separate** sub-agent whose only job is to critique it — that critic must be described as harsh/ruthless, and told explicitly to send work back if it falls short.

**Paragraph 3 — The stop condition.** Define "done" as each critic being genuinely wowed relative to the REFERENCE, via a **blind** side-by-side comparison (critic doesn't know which is which, states which one looks/works better). Name the tech stack/constraints if any. Close with `/loop until it's utterly perfect. Fan out sub-agents and ultracode.`

See `references/template.md` for the fill-in-the-blank version and `references/worked-examples.md` for transformations across domains (game, marketing site, resume, dataset pipeline).

## Transformation algorithm

1. **Extract or infer the THING** — the concrete artifact the user wants built.
2. **Find a REFERENCE.** This is the part people skip and the part that does the most work. If the user gave one, use it. If not, propose the single most obvious real-world benchmark for that category (a specific competitor, product, or well-known work) and state the assumption inline rather than blocking on a question — the user can swap it.
3. **Pull LOOK + TIER** from whatever adjectives the user used ("clean", "premium", "brutalist," "AAA," "enterprise-grade"). If none given, default TIER to "the best publicly available example of this category" rather than inventing hype language.
4. **Enumerate AREAS.** 4–7 concrete sub-domains of the thing (e.g. for a game: textures, physics, sound design, UI/UX, level design, enemy AI; for a marketing site: copy, visual design, page speed, conversion flow, mobile responsiveness). These become the fan-out units in paragraph 2 — don't invent more than what a sub-agent could meaningfully own.
5. **Identify constraints** (tech stack, platform, format) the user mentioned or that are obviously implied. Only state what's known; don't fabricate a stack.
6. **Write the 3 paragraphs** using the template. Keep it tight — the original is 152 words. Do not add extra paragraphs, headers, bullet points, or meta-commentary inside the prompt itself; the whole point is that it's one dense, plain-prose ask.
7. **If the THING touches live Cloudflare infra** (Workers deploy, D1 migrations, KV/R2 writes, secrets, queues, Workers Assets publish), apply the infra gate — see `references/cloudflare-workers-gate.md` — before finalizing paragraph 2.
8. **Output as a single copy-pasteable block**, followed by a one-line note on what reference/assumption you picked if you had to infer one, and an offer to adjust.

## Rules

- Never expand this into more than 3 paragraphs, and never use bullets/numbered lists inside the restructured prompt — the format's terseness is load-bearing.
- Always keep a real, named, inspectable REFERENCE — "AAA quality" alone is not a bar; "the most recent Call of Duty" is.
- The critic in paragraph 2 must be a genuinely separate agent role from the builder, and must be described as harsh — soft critics defeat the pattern.
- The comparison in paragraph 3 must be blind — this is what stops the critic from grading its sibling agent's homework charitably.
- If the request has no plausible external reference (e.g. something wholly novel with no comparable), say so plainly and offer the closest proxy rather than silently omitting paragraph 1's bar.
- This is a prompt-writing skill, not a build-execution skill. Do not fan out actual sub-agents or start looping unless the user separately asks you to run the resulting prompt.
- **Cloudflare Workers infra gate:** whenever the build writes to live Cloudflare resources (deploy, D1 migrations, KV/R2 writes, secrets, queues, Workers Assets publish), the loop must stop and get explicit confirmation before any Wrangler CLI operation executes — sub-agents iterate freely against code and local preview (`wrangler dev`) plus read-only MCP calls, but never against live infra unattended. See `references/cloudflare-workers-gate.md` for the exact clause to insert and worked example. This mirrors the existing Wrangler CLI boundary: MCP can read (KV/D1/R2/list Workers), Wrangler-required writes always get a human gate.
