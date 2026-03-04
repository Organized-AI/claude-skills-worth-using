---
name: skill-creator-enhanced
description: Create new skills, modify and improve existing skills, measure skill performance with evals and benchmarks, and optimize skill descriptions for better triggering. Use when user says "create a skill", "build a skill for X", "help me make a skill", "review this skill", "improve this skill", "test this skill", "benchmark this skill", "run evals", "optimize description", or wants to update an existing skill. Handles standalone skills, MCP-enhanced workflows, document/asset creation skills, eval-driven iteration, and blind A/B comparisons. Automatically offers to package and provide download links for immediate installation.
license: Complete terms in LICENSE.txt
---

# Skill Creator Enhanced

Create effective skills and iteratively improve them with evals, benchmarks, and description optimization.

The core loop: Draft → Test → Review → Improve → Repeat. Your job is to figure out where the user is in this process and help them progress. Maybe they want to start from scratch, or maybe they have a draft and need to add evals, or maybe they just want to vibe and skip the formal testing.

## Two Kinds of Skills

Understanding the type helps decide what testing matters:

**Capability uplift** skills help Claude do something the base model can't do consistently. Document creation skills, complex data transforms, specialized formatting. These may become less necessary as models improve — evals tell you when that's happened.

**Encoded preference** skills document workflows where Claude can already do each piece, but the skill sequences them according to your process. NDA review against set criteria, weekly updates from various MCPs. These are more durable, but evals verify fidelity to your actual workflow.

## Step 1: Understand the Use Case

Identify 2-3 concrete examples of how the skill will be used before writing anything.

Ask the user:
- What tasks should this skill handle?
- What would a user say to trigger it?
- What tools are needed (built-in or MCP)?
- What domain knowledge should be embedded?
- Should we set up test cases? Skills with objectively verifiable outputs (file transforms, data extraction, code generation) benefit from evals. Skills with subjective outputs (writing style, art) often don't. Suggest the appropriate default, but let the user decide.

Skills fall into three categories:

| Category | Best For | Example |
|----------|----------|---------|
| Document & Asset Creation | Consistent output (docs, apps, designs) | frontend-design, docx, pptx |
| Workflow Automation | Multi-step processes, consistent methodology | skill-creator, sprint-planner |
| MCP Enhancement | Workflow guidance on top of MCP tool access | sentry-code-review |

Check available MCPs — if useful for research (searching docs, finding similar skills, looking up best practices), research in parallel via subagents if available, otherwise inline.

## Step 2: Plan Reusable Contents

For each concrete example, analyze:
1. What code gets rewritten every time? → `scripts/`
2. What reference material is needed? → `references/`
3. What templates/assets are used in output? → `assets/`

## Step 3: Write the SKILL.md

### Frontmatter (Critical)

The frontmatter is how Claude decides whether to load the skill. This is the most important part.

```yaml
---
name: kebab-case-name
description: What it does. Use when user asks to [specific phrases]. Do NOT use for [exclusions].
---
```

**Field rules:**
- `name`: kebab-case only, max 64 chars, must match folder name
- `description`: max 1024 chars, MUST include WHAT + WHEN (trigger phrases), no XML angle brackets
- Names containing "claude" or "anthropic" are reserved
- All "when to use" info goes in description, NOT in the body (body loads after triggering)

Claude tends to "undertrigger" skills — to not use them when they'd be useful. Make descriptions a little pushy. Instead of "How to build a dashboard to display data", write "How to build a dashboard to display data. Use this skill whenever the user mentions dashboards, data visualization, internal metrics, or wants to display any kind of data, even if they don't explicitly ask for a 'dashboard.'"

### Body

Write instructions for another Claude instance. Include only what Claude doesn't already know.

**Core principle: Claude is already smart.** Only add non-obvious domain knowledge, specific workflows, or procedural steps. Challenge each paragraph: "Does this justify its token cost?"

**Writing patterns:**
- Keep body under 500 lines; split to `references/` if approaching limit
- Use imperative form
- Explain **why** behind instructions — today's LLMs are smart and respond better to reasoning than rigid ALWAYS/NEVER directives
- If you find yourself writing ALWAYS or NEVER in all caps, reframe and explain the reasoning instead

**Match specificity to fragility:**
- **High freedom** (text instructions): Multiple valid approaches, context-dependent
- **Medium freedom** (pseudocode/parameterized scripts): Preferred pattern, some variation OK
- **Low freedom** (specific scripts): Fragile operations, consistency critical

### Skill Anatomy

```
skill-name/
├── SKILL.md          # Required: instructions with YAML frontmatter
├── evals/            # Optional: test cases (evals.json + input files)
├── scripts/          # Optional: executable code (Python/Bash/etc.)
├── references/       # Optional: docs loaded into context as needed
└── assets/           # Optional: files used in output (templates, fonts, icons)
```

### Progressive Disclosure

Skills use three loading levels:
1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - Loaded when skill triggers (<500 lines ideal)
3. **Bundled resources** - Loaded as needed (unlimited, scripts can execute without loading)

**Domain organization** — when a skill supports multiple domains/frameworks:
```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
Claude reads only the relevant reference file.

## Step 4: Create Test Cases (Evals)

After writing the skill draft, come up with 2-3 realistic test prompts — the kind of thing a real user would actually say. Share them with the user for confirmation.

Save test cases to `evals/evals.json`. Don't write assertions yet — just the prompts. You'll draft assertions while runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

See `references/schemas.md` for the full schema (including the `assertions` field, which you'll add later).

## Step 5: Run and Evaluate Test Cases

This section is one continuous sequence — don't stop partway through.

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Within the workspace, organize results by iteration (`iteration-1/`, `iteration-2/`, etc.) and within that, each test case gets a directory (`eval-0/`, `eval-1/`, etc.). Create directories as you go.

### 5a: Spawn All Runs (with-skill AND baseline) in the Same Turn

For each test case, spawn two subagents simultaneously — one with the skill, one without. Launch everything at once so it finishes around the same time.

**With-skill run:**
```
Execute this task:
- Skill path: <path-to-skill>
- Task: <eval prompt>
- Input files: <eval files if any, or "none">
- Save outputs to: <workspace>/iteration-<N>/eval-<ID>/with_skill/outputs/
```

**Baseline run** (depends on context):
- **Creating a new skill**: no skill at all. Same prompt, no skill path, save to `without_skill/outputs/`.
- **Improving an existing skill**: the old version. Snapshot the skill first (`cp -r <skill-path> <workspace>/skill-snapshot/`), then point baseline at snapshot. Save to `old_skill/outputs/`.

Write an `eval_metadata.json` for each test case with descriptive names.

### 5b: While Runs Are in Progress, Draft Assertions

Draft quantitative assertions for each test case and explain them to the user. Good assertions are objectively verifiable and have descriptive names. Subjective skills (writing style, design quality) are better evaluated qualitatively — don't force assertions onto things that need human judgment.

Update `eval_metadata.json` and `evals/evals.json` with the assertions.

### 5c: As Runs Complete, Capture Timing Data

When each subagent task completes, the notification contains `total_tokens` and `duration_ms`. Save immediately to `timing.json` — this is the only opportunity to capture this data.

### 5d: Grade, Aggregate, and Launch the Viewer

Once all runs are done:

1. **Grade each run** — spawn a grader subagent that reads `agents/grader.md` and evaluates assertions against outputs. Save to `grading.json`. The grading.json expectations array must use fields `text`, `passed`, and `evidence` — the viewer depends on these exact field names. For assertions checkable programmatically, write and run a script rather than eyeballing it.

2. **Aggregate into benchmark:**
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <n>
   ```
   Produces `benchmark.json` and `benchmark.md` with pass_rate, time, and tokens per configuration, with mean ± stddev and delta.

3. **Do an analyst pass** — read `agents/analyzer.md` (the "Analyzing Benchmark Results" section) for what to look for: non-discriminating assertions, high-variance evals, time/token tradeoffs.

4. **Launch the viewer:**
   ```bash
   nohup python <skill-creator-path>/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     > /dev/null 2>&1 &
   VIEWER_PID=$!
   ```
   For iteration 2+, pass `--previous-workspace <workspace>/iteration-<N-1>`.

   **Headless environments:** Use `--static <output_path>` to write standalone HTML instead of starting a server.

5. **Tell the user** to review both the Outputs tab (qualitative) and Benchmark tab (quantitative).

### 5e: Read the Feedback

Read `feedback.json` after the user finishes review. Empty feedback means they thought it was fine. Focus improvements on test cases with specific complaints.

## Step 6: Improve the Skill

This is the heart of the loop.

### How to Think About Improvements

1. **Generalize from feedback.** The skill needs to work across many prompts, not just these test examples. Avoid fiddly overfitty changes or oppressive MUSTs. If there's a stubborn issue, try different metaphors or patterns.

2. **Keep the prompt lean.** Remove things that aren't pulling their weight. Read transcripts — if the skill makes the model waste time on unproductive tasks, trim those instructions.

3. **Explain the why.** Even if user feedback is terse, understand the task deeply and transmit that understanding into the instructions. Reframe rigid directives with reasoning.

4. **Look for repeated work across test cases.** If all test runs independently wrote similar helper scripts, that's a signal the skill should bundle that script in `scripts/`.

### The Iteration Loop

After improving:
1. Apply improvements to the skill
2. Rerun all test cases into `iteration-<N+1>/`, including baseline runs
3. Launch reviewer with `--previous-workspace` pointing at previous iteration
4. Wait for user review
5. Read new feedback, improve again, repeat

Keep going until the user is happy, feedback is all empty, or you're not making meaningful progress.

## Step 7: Blind Comparison (Advanced, Optional)

For rigorous comparison between two skill versions, use the blind comparison system. Read `agents/comparator.md` and `agents/analyzer.md`. The basic idea: give two outputs to an independent agent without telling it which is which, and let it judge quality. Then analyze why the winner won.

Requires subagents. Most users won't need it — the human review loop is usually sufficient.

## Step 8: Description Optimization

The description field is the primary mechanism that determines whether Claude invokes a skill. After creating or improving a skill, offer to optimize the description for better triggering accuracy.

### 8a: Generate Trigger Eval Queries

Create 20 eval queries — mix of should-trigger (8-10) and should-not-trigger (8-10). Save as JSON.

Queries must be realistic with concrete details — file paths, personal context, column names, company names, URLs. Mix lengths, focus on edge cases rather than clear-cut cases.

**Bad:** `"Format this data"`, `"Extract text from PDF"`
**Good:** `"ok so my boss just sent me this xlsx file (its in my downloads, called something like 'Q4 sales final FINAL v2.xlsx') and she wants me to add a column that shows the profit margin as a percentage"`

For **should-not-trigger** queries, the most valuable ones are near-misses — queries sharing keywords with the skill but actually needing something different.

### 8b: Review with User

Present the eval set using the HTML template in `assets/eval_review.html`. Replace placeholders (`__EVAL_DATA_PLACEHOLDER__`, `__SKILL_NAME_PLACEHOLDER__`, `__SKILL_DESCRIPTION_PLACEHOLDER__`), write to temp file, open in browser. User can edit queries, toggle should-trigger, add/remove entries, then export.

### 8c: Run the Optimization Loop

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id-powering-this-session> \
  --max-iterations 5 \
  --verbose
```

This splits eval set 60/40 train/test, evaluates current description (3 runs each for reliability), proposes improvements with extended thinking, re-evaluates on both splits, iterates up to 5 times. Selects best by test score to avoid overfitting.

### 8d: Apply the Result

Take `best_description` from the JSON output and update the skill's SKILL.md frontmatter. Show before/after with scores.

## Step 9: Package and Validate

```bash
python -m scripts.package_skill <path/to/skill-folder> [output-directory]
```

Validates frontmatter, naming, and structure, then creates a distributable `.skill` file (zip format).

For validation only:
```bash
python -m scripts.quick_validate <path/to/skill-folder>
```

If `present_files` tool is available, present the `.skill` file to the user for download.

## Environment-Specific Notes

**Claude.ai:** No subagents — run test cases one at a time yourself. Skip baseline runs and quantitative benchmarking. Present results directly in conversation. Skip description optimization (requires `claude -p` CLI).

**Cowork:** Subagents work but use `--static` for eval viewer (no browser). Feedback downloads as file.

**Claude Code:** Full workflow supported including parallel subagents, browser viewer, and description optimization.

## Reference Files

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison
- `agents/analyzer.md` — How to analyze benchmark results and why one version beat another
- `references/schemas.md` — JSON structures for evals.json, grading.json, benchmark.json, etc.

## Iteration Signals

- Under-triggering → Add more trigger phrases and keywords to description
- Over-triggering → Add negative triggers ("Do NOT use for..."), be more specific
- Instructions not followed → Make instructions more concise, explain the why, use scripts for critical validations
- Context bloat → Move detailed content to `references/`, reduce SKILL.md body size
- Assertions always pass regardless of skill → Non-discriminating, rewrite to test what the skill uniquely enables
- High variance across runs → Flaky eval or non-deterministic behavior, investigate
