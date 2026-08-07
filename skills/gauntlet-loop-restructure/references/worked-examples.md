# Worked Examples

Each shows a plain request → the Gauntlet Loop restructure. These are prompt outputs only — none of these are being executed.

---

### Marketing landing page

**Input:** "build me a landing page for my SaaS"

**Output:**

I want you to build a SaaS marketing landing page at the level of Linear's website. It should be utterly clean and fast, with every single thing done at top-1% product-launch quality—from copywriting to visual hierarchy to anything you could think of.

Fan out sub-agents and have sub-agents tackle each one individually so that the page is utterly perfect. You should /loop on each item and have a separate sub-agent check it visually to ensure it matches that bar. That separate sub-agent should be a really harsh critic, and if it doesn't meet the bar, it should keep going.

Don't stop until each sub-agent is utterly wowed with the quality when compared with linear.app. It should literally compare them side by side blind and say which one is better. Do this in Next.js and Tailwind. /loop until it's utterly perfect. Fan out sub-agents and ultracode.

*(Assumption flagged to user: picked Linear as the reference since none was given — swap if there's a closer comparable.)*

---

### Résumé

**Input:** "rewrite my resume to be really strong"

**Output:**

I want you to build a résumé at the level of what gets a candidate interviews at top-tier tech companies. It should be utterly sharp and specific, with every single line done at executive-recruiter quality—from impact statements to formatting to anything you could think of.

Fan out sub-agents and have sub-agents tackle each section individually so that the résumé is utterly perfect. You should /loop on each section and have a separate sub-agent check it editorially to ensure it clears that bar. That separate sub-agent should be a really harsh critic, and if a line doesn't meet the bar, it should keep going.

Don't stop until each sub-agent is utterly wowed with the quality when compared against real résumés that got candidates hired at that level. It should literally compare them side by side blind and say which one is stronger. /loop until it's utterly perfect.

*(No stack clause — not applicable to a document. Ultracode line dropped since there's no code to fan out on; kept /loop for the iteration mechanic.)*

---

### Data pipeline

**Input:** "clean up my ETL pipeline, make it production grade"

**Output:**

I want you to build a data ingestion pipeline at the level of a well-run Series-B data team's production ETL. It should be utterly reliable and observable, with every single thing done at production-grade quality—from schema validation to failure handling to anything you could think of.

Fan out sub-agents and have sub-agents tackle each pipeline stage individually so that it is utterly perfect. You should /loop on each stage and have a separate sub-agent check it functionally, running it against edge cases, to ensure it meets that bar. That separate sub-agent should be a really harsh critic, and if it doesn't meet the bar, it should keep going.

Don't stop until each sub-agent is utterly wowed with the quality when compared with dbt/Airflow reference implementations for the same pattern. It should literally compare them side by side blind and say which one is more robust. Do this in Python. /loop until it's utterly perfect. Fan out sub-agents and ultracode.

---

## Pattern notes across examples

- The REFERENCE doesn't have to be a single named product — "real résumés that got candidates hired at that level" or "dbt/Airflow reference implementations for the same pattern" still work because they're inspectable classes of real artifact, not vibes.
- MODALITY shifts per domain: visually (page, game), editorially (résumé, copy), functionally (pipeline, backend). Pick whichever way a human would actually judge the thing.
- Drop clauses that don't apply (no stack for a document) rather than forcing every slot to be filled.
