# Gauntlet Loop Template

Fill every bracket, then delete the brackets. Output should read as dense plain prose, no lists, no headers — exactly 3 paragraphs.

```
I want you to build [THING] at the level of [REFERENCE]. It should be utterly [LOOK], with every single thing done at [TIER] quality—from [AREA_1] to [AREA_2] to anything you could think of.

Break the work into whatever pieces make sense, and for each one decide whether it can run in parallel or needs a single owner working sequentially — anything sharing state with other pieces (rendering, theming, global data flow) should default to one owner, not isolated parallel agents. /loop on each piece and have a separate sub-agent check it [MODALITY: visually / functionally / editorially] to ensure it meets that bar. That separate sub-agent should be a really harsh critic, and if it doesn't meet the bar, it should keep going — but if a fix based on the critic's stated complaint isn't working, the builder can override the critic's diagnosis rather than keep complying with it literally.

Don't stop until each sub-agent is utterly wowed with the quality when compared with [REFERENCE]. It should literally compare them side by side blind and say which one is better. Do this in [STACK/CONSTRAINTS]. /loop until it's utterly perfect. Fan out sub-agents and ultracode.
```

## Slot notes

- **THING**: the artifact, stated as a noun phrase ("a first-person shooter", "a SaaS marketing site", "a résumé", "a data pipeline").
- **REFERENCE**: one specific, real, inspectable thing — a named product, competitor, or canonical example. This is what makes the critic's job possible; without it "perfect" is unfalsifiable.
- **LOOK**: 1-2 adjectives for the intended feel ("visually beautiful", "fast and minimal", "warm and editorial").
- **TIER**: the quality bar in a word or two ("AAA", "enterprise-grade", "top-1%-Hacker-News-launch").
- **AREA_1 / AREA_2**: two illustrative examples, not the actual decomposition — the agent decides the real split. Keep it to two; more starts to read as a spec rather than a seed for "...to anything you could think of."
- **MODALITY**: how the critic actually checks the work — visually (screenshot/render), functionally (runs it), editorially (reads it), numerically (benchmarks it). Pick whatever fits how the THING would actually be evaluated.
- **STACK/CONSTRAINTS**: only include what's real — a language, framework, platform, or format constraint. Omit the clause entirely if there's no meaningful constraint rather than inventing one.

## Why paragraph 2 now includes sequential-vs-parallel and critic-fallibility clauses

Both are directly evidenced in the reference run itself (mshumer/Claude-of-Duty), not theoretical:

- **Sequential vs. parallel**: three rounds of parallel fan-out (one agent per directory) moved the quality score +0.46 but left defects *higher* than they started (60 → 47 → 66), because coupled systems (tonemapping, sky, indirect light) broke each other's assumptions under isolated parallel edits. One sequential pass with a single owner per coupled concern moved the score +1.00 and cut defects 66 → 26. The original template's unconditional "tackle each one individually" reads as always-parallel; that's not what the evidence supports.
- **Critic fallibility**: every critic for three rounds reported the weapon as "untextured." It wasn't — it was specular-dominated (diffuse term measured at L=26 against a shipped L=67). Agents crushed albedos each round to fight the "untextured" complaint, which made it worse. The fix was an agent overriding the critic's diagnosis. A critic that's never allowed to be wrong produces builders that chase the wrong fix indefinitely.

## Original reference prompt (Matt Shumer, Call of Duty FPS)

> I want you to build a first-person shooter at the level of the most recent Call of Duty games. It should be utterly perfect, visually beautiful, with every single thing done at AAA quality—from textures to physics to anything you could think of.
>
> Fan out sub-agents and have sub-agents tackle each one individually so that the game is utterly perfect. You should /loop on each item and have a separate sub-agent check it visually to ensure it looks triple A. That separate sub-agent should be a really harsh critic, and if it doesn't look triple A, it should keep going.
>
> Don't stop until each sub-agent is utterly wowed with the quality when compared with the actual Call of Duty game. It should literally compare them side by side blind and say which one looks better. Do this in ThreeJS. /loop until it's utterly perfect. Fan out sub-agents and ultracode.

Note: the original prompt above is what Shumer *typed*. The process-note clauses above are what his own agents *learned they needed* partway through the run — not present in the original 152 words, but present in how the successful passes actually worked. This skill's template now includes them up front rather than waiting for a build to rediscover them.
