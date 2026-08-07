# Gauntlet Loop Template

Fill every bracket, then delete the brackets. Output should read as dense plain prose, no lists, no headers — exactly 3 paragraphs.

```
I want you to build [THING] at the level of [REFERENCE]. It should be utterly [LOOK], with every single thing done at [TIER] quality—from [AREA_1] to [AREA_2] to anything you could think of.

Fan out sub-agents and have sub-agents tackle each one individually so that the [THING] is utterly perfect. You should /loop on each item and have a separate sub-agent check it [MODALITY: visually / functionally / editorially] to ensure it looks [TIER]. That separate sub-agent should be a really harsh critic, and if it doesn't meet the bar, it should keep going.

Don't stop until each sub-agent is utterly wowed with the quality when compared with [REFERENCE]. It should literally compare them side by side blind and say which one is better. Do this in [STACK/CONSTRAINTS]. /loop until it's utterly perfect. Fan out sub-agents and ultracode.
```

## Slot notes

- **THING**: the artifact, stated as a noun phrase ("a first-person shooter", "a SaaS marketing site", "a résumé", "a data pipeline").
- **REFERENCE**: one specific, real, inspectable thing — a named product, competitor, or canonical example. This is what makes the critic's job possible; without it "perfect" is unfalsifiable.
- **LOOK**: 1-2 adjectives for the intended feel ("visually beautiful", "fast and minimal", "warm and editorial").
- **TIER**: the quality bar in a word or two ("AAA", "enterprise-grade", "top-1%-Hacker-News-launch").
- **AREA_1 / AREA_2**: two representative sub-domains from the fuller list — the prompt only needs a couple named examples before "...to anything you could think of" signals the list isn't exhaustive.
- **MODALITY**: how the critic actually checks the work — visually (screenshot/render), functionally (runs it), editorially (reads it), numerically (benchmarks it). Pick whatever fits how the THING would actually be evaluated.
- **STACK/CONSTRAINTS**: only include what's real — a language, framework, platform, or format constraint. Omit the clause entirely if there's no meaningful constraint rather than inventing one.

## Original reference prompt (Matt Shumer, Call of Duty FPS)

> I want you to build a first-person shooter at the level of the most recent Call of Duty games. It should be utterly perfect, visually beautiful, with every single thing done at AAA quality—from textures to physics to anything you could think of.
>
> Fan out sub-agents and have sub-agents tackle each one individually so that the game is utterly perfect. You should /loop on each item and have a separate sub-agent check it visually to ensure it looks triple A. That separate sub-agent should be a really harsh critic, and if it doesn't look triple A, it should keep going.
>
> Don't stop until each sub-agent is utterly wowed with the quality when compared with the actual Call of Duty game. It should literally compare them side by side blind and say which one looks better. Do this in ThreeJS. /loop until it's utterly perfect. Fan out sub-agents and ultracode.
