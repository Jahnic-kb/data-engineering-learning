# Learning workshop — 2026-12-21

**DRAFT for Learning Coach review. Nothing has been written to the learning resource.**

**Evidence labels used below:** **[R]** = stated in the release-intelligence report; **[G]** = general teaching context; **[I]** = my inference from the report.

**Coverage status:** All six relevant topic files and their review-card files are 1 byte (effectively empty), and their contents could not be retrieved. I could not compare against finalized entries, so **every concept below is classified NEW CONCEPT**. Each classification should be re-checked once the files are restored. Kienbaum's installed package versions were not provided, so all exposure is unknown.

## Why these concepts matter this week

The two urgent items are a security issue and a stability issue. The orjson advisory **[R]** involves code execution and auth bypass risk while serializing untrusted data, with no upstream fix. The Azure DevOps Server Patch 10 **[R]** reports blank pages and Elasticsearch startup failures, which are user-reported and not confirmed by Microsoft. Both raise questions about dependency exposure, untrusted input, and rollout control.

The opportunities raise questions about measurement and control: whether a vendor's extraction accuracy and confidence scores hold on your documents, whether agents pass multi-turn tests, whether a guardrail is enforced or only logged, and whether validation is placed where bad rows are caught.

**Learning objectives.** By the end of the workshop, the learner should be able to:

- Trace a transitive dependency to a lockfile and state an exposure conclusion for dev, CI, and production.
- Explain why parsing or serializing untrusted input is a trust-boundary problem.
- Distinguish GA, preview, and private preview, and choose a rollout and pinning strategy.
- Compute precision, recall, and F1 from a hand-labelled sample and check whether confidence scores are calibrated.
- Design a multi-turn agent test set and separate offline evaluation from runtime enforcement.
- Place schema validation at function boundaries and explain eager versus lazy execution.

## Learning map

```text
Dependency graph (direct + transitive packages)
↓
Lockfile records exact resolved versions
↓
Advisory matching: is the installed version in the affected range?
↓
Exposure statement per environment (dev, CI, prod image)

Untrusted bytes (partner JSON, API payloads)
↓
Parser / serializer = trust boundary
↓
Schema validation after parsing
↓
Least privilege limits blast radius

Preview vs GA (maturity and SLA)
↓
Pinned API version
↓
Staged rollout with hold and rollback path

Gold-labelled sample
↓
Precision / recall / F1 per field
↓
Confidence calibration
↓
Auto-accept vs human review threshold

Schema contract at function boundary
↓
Valid / invalid partitioning (quarantine)
↓
Lazy vs eager: when checks actually run

Multi-turn test set (offline evaluation)
↓
Runtime guardrail on tool calls (enforce or audit)
↓
Least-privilege permissions underneath
```

## Concepts

### C1. Dependency supply chain and vulnerability exposure

- **Classification:** NEW CONCEPT.
- **Prerequisites:** direct versus transitive dependencies; semantic versioning; lockfiles (for example `uv.lock`, `poetry.lock`); what a security advisory states (affected version range and fix status).
- **Intuition:** Your application inherits the risk of every package it installs, including packages your packages install. An advisory is actionable only once you know which exact version your build resolves.
- **Precise explanation:** Dependencies form a directed graph. A lockfile pins the resolved versions (and often hashes). An advisory maps a vulnerable version range to a package. Exposure is the intersection of the resolved version with that range, evaluated separately for each environment. Inverted-tree queries answer "which top-level packages pull in X?"
- **Report signals:** **[R]** The orjson flaws are unpatched, with affected versions including 3.13.0, 3.12.x, 3.11.x, and at least back to 3.10.6. The report suggests `uv tree --frozen --invert --package orjson` and recommends planning a move to standard `json` or `jiter`, and not downgrading. A temporary fork (meteorjson) is reported as maintained only until 31 May 2027. Installed versions were not provided, so exposure is unknown. None of these claims has been independently verified in this draft.
- **Realistic data-engineering example:** An ingestion service lists only its direct dependencies in `pyproject.toml`. The web framework pulls orjson in transitively. A text search of `requirements.txt` finds nothing, but the inverted lockfile tree shows the path, and the production container image is the environment that actually matters.
- **Why it matters:** Top-level requirement lists often under-report exposure. Pinning freezes whatever vulnerability is present. When no fix exists, the remedy is a migration plan, not an upgrade.
- **Common misconception:** "If it isn't in my requirements file, I'm not affected," and "pinned means safe."
- **Adjacent concepts:** C2 (what the vulnerable code path does with input); deployment and reproducible builds (what is actually in the image).
- **Hands-on exercise:** In a sample project, find every path to one package in the lockfile. Write a two-sentence exposure statement covering dev, CI, and production.
- **Recommended topic-file destination:** `security.md`, proposed sub-category "Dependencies and supply chain." The file's structure was not retrieved, so the category name is a proposal. Cross-reference `deployment-and-infrastructure.md` for build contents.
- **Recommended review-card destination:** `review-cards/security.md` (file-level; no section can be confirmed).

### C2. Untrusted input and parser or serializer trust boundaries

- **Classification:** NEW CONCEPT.
- **Prerequisites:** JSON as a data format; what a trust boundary is; the difference between a data format and the library that implements it; input validation.
- **Intuition:** Bytes from outside your system are program input. The library that parses or serializes them is code that runs on attacker-chosen data, so its defects become part of your attack surface.
- **Precise explanation:** A trust boundary separates sources with different trust levels. Decoding and encoding convert between bytes and objects. A safe data format does not guarantee a safe implementation: defects in a library can turn crafted input into unintended behavior. Layered defenses include size and source limits before parsing, schema validation after parsing, patched and minimal dependencies, and isolating high-risk parsing.
- **Report signals:** **[R]** The report describes the orjson risk as "code execution while serializing untrusted data" and "attacker-controlled JSON reads (possible privilege escalation)." It does not describe the mechanism, so do not assume details from the report alone; read the advisory first.
- **Realistic example:** A pipeline accepts JSON from partner systems, enforces a 5 MB size limit at the API gateway, parses with the library, and validates the schema before writing to the warehouse. The library sits on the trust boundary, so its patch level matters.
- **Why it matters:** Data professionals often treat JSON as "just data," which hides where the risk is.
- **Common misconception:** "JSON can't contain code, so parsing it is safe." The format is not the risk; the implementation is.
- **Adjacent concepts:** C1 (exposure), C3 (blast radius), C8 (schema validation after parsing).
- **Hands-on exercise:** List every point in one pipeline where external bytes are parsed. Mark the trust level of each source and propose one size or source limit.
- **Recommended topic-file destination:** `security.md`, proposed sub-category "Input handling and trust boundaries." Cross-reference `validation-and-data-quality.md` for schema checks.
- **Recommended review-card destination:** `review-cards/security.md` (file-level).

### C3. Least privilege and delegated-action attribution

- **Classification:** NEW CONCEPT.
- **Prerequisites:** authentication (who is acting) versus authorization (what they may do); service identities versus user identities; audit logs; token scope.
- **Intuition:** An automation that acts with your credentials is you in the logs and has your permissions. The safest automation uses its own identity with only the rights it needs.
- **Precise explanation:** Least privilege grants the minimum action, resource, and time scope a task needs. Delegation means an agent acts on behalf of a principal. Attribution requires recording the human, the tool, and the session separately. Blast radius is the set of resources reachable with a given credential.
- **Report signals:** **[R]** For the Azure DevOps integration in the GitHub Copilot app, the report cites GitHub documentation via InfoQ: there is no setting to limit it to selected repositories, no separate audit log, and actions appear under the signed-in user's name. Private code, diffs, and build-log excerpts are kept in local session history. For Foundry, the report recommends read-only permissions or isolated resources for optimization runs because they can execute agent tools.
- **Realistic example:** A data engineer's agent session, using a personal token, opens pull requests against a shared pipeline repository and enables auto-merge. The audit trail shows the engineer, not the agent. If the token can write to every repository, the blast radius is all of them. A dedicated service identity with branch policies and a scoped token reduces both risks.
- **Why it matters:** Accountability and blast radius determine whether an automation is acceptable, regardless of how good its output is.
- **Common misconception:** "Authentication tells us what the agent can do." Authentication identifies the actor; authorization decides the permissions; and audit records only the identity that was used.
- **Adjacent concepts:** C7 (runtime enforcement), C2, observability (audit logging).
- **Hands-on exercise:** For one agent tool, write down the identity used, the scope granted, and the log entry produced. Propose a narrower alternative.
- **Recommended topic-file destination:** `security.md`, existing category for authorization and least privilege (exact section unconfirmed).
- **Recommended review-card destination:** `review-cards/security.md` (file-level).

### C4. Release maturity, pinning, and staged rollout

- **Classification:** NEW CONCEPT.
- **Prerequisites:** environments (dev, test, production); service-level agreements (SLAs); API versioning; rollback; feature flags.
- **Intuition:** "Available" does not mean "supported for production." Maturity labels tell you which guarantees exist. A rollout is a controlled experiment that you can stop.
- **Precise explanation:** GA features carry the vendor's SLA and compatibility commitments. Preview features may change and have no SLA. Private preview is access-limited. Staged rollout deploys to a subset, observes metrics, then expands or holds. Pinning an explicit API version string means breaking changes arrive only when you choose to move.
- **Report signals:** **[R]** Azure DevOps Server Patch 10: hold on production on-prem servers and test non-English user languages and Elasticsearch startup first. For Content Understanding: the preview has no SLA; Microsoft Learn recommends the 2025-11-01 API for production and does not recommend 2026-06-01-preview for production. For Foundry: most features are in preview, and custom guardrail rules are in private preview.
- **Realistic example:** A pipeline calls a document-extraction REST API with `api-version` pinned to 2025-11-01 in configuration. A feature flag routes a small share of sandbox documents to the preview, and the release is promoted only after the comparison in C5.
- **Why it matters:** Vendor patches and API changes are rollout events. You need a hold option and a rollback path.
- **Common misconception:** "Installing the newest patch or using the newest API version is the safe default," and "a preview is just a beta with the same contract."
- **Adjacent concepts:** C3 (permissions for rollout), observability (canary metrics), CI/CD.
- **Hands-on exercise:** Write a rollout checklist with three items: pre-production test cases, one rollback step, and one metric to watch during expansion.
- **Recommended topic-file destination:** `deployment-and-infrastructure.md`, proposed category "Release management and staged rollout." Cross-reference `observability-and-reliability.md` for canary signals.
- **Recommended review-card destination:** `review-cards/deployment-and-infrastructure.md` (file-level).

### C5. Precision, recall, F1, and confidence calibration against gold labels

- **Classification:** NEW CONCEPT.
- **Prerequisites:** confusion-matrix terms (TP, FP, FN); sampling variability; how a hand-labelled "gold" set is created.
- **Intuition:** A headline benchmark describes the vendor's data. Your documents are the test that matters. A confidence score is a claim you must check, not a fact.
- **Precise explanation:** Precision is the share of returned values that are correct; recall is the share of expected values that are correctly returned. F1 is their harmonic mean. Calibration means that among predictions with confidence $$c$$, roughly a fraction $$c$$ are correct. Check calibration by bucketing predictions by confidence and comparing each bucket's observed accuracy with its stated confidence.

$$
\text{F1} = \frac{2PR}{P+R}
$$

- **Report signals:** **[R]** The vendor benchmark reports mean F1 rising from 97.41% to 99.32% and modeled cost down 51% across 19 tax-form categories. The report states it is vendor-modeled and not independently verified. The pilot compares about 30 anonymized documents against hand labels, checks whether confidence tracks real errors, and measures cost per page.
- **Realistic example (hypothetical numbers):** On 30 invoices with 4 fields each (120 gold values), the extractor returns 116 values; 108 are correct and 8 are wrong; 4 are missing. Then TP = 108, FP = 8, and FN = 12 (8 wrong plus 4 missing). Precision = 108/116 ≈ 0.931, recall = 108/120 = 0.900, and F1 ≈ 0.915, which is well below the headline benchmark. If predictions at confidence 0.7 to 0.9 are correct only 61.5% of the time, that bucket is overconfident and should route to human review.
- **Why it matters:** One aggregate score hides field-level failures and does not show whether a confidence threshold can safely auto-accept values.
- **Common misconception:** "F1 of 97% means 3% of my values are wrong." It is a benchmark average on other data, it can hide precision/recall imbalance, and error costs differ by field.
- **Adjacent concepts:** C8 (rule-based checks independent of confidence), C6 (evaluation sets), sampling uncertainty.
- **Hands-on exercise:** Recompute the example with 6 missing values instead of 4. Then choose a confidence threshold and justify it using the calibration buckets.
- **Recommended topic-file destination:** `statistics-and-evaluation.md`, proposed category "Classification metrics and calibration." Cross-reference `ai-and-llm-systems.md` for model evaluation.
- **Recommended review-card destination:** `review-cards/statistics-and-evaluation.md` (file-level).

### C6. Multi-turn agent evaluation and test sets

- **Classification:** NEW CONCEPT.
- **Prerequisites:** C5 (metrics and variance); test-set design; non-deterministic model output; rubrics; human annotation.
- **Intuition:** A single good answer shows little. Errors often appear later in a conversation, once state has accumulated, so the unit of evaluation is the whole trajectory.
- **Precise explanation:** An evaluation set consists of scenarios with inputs, expected behavior or tool calls, and graders. Graders can be deterministic checks, human annotators, or rubric-based evaluators, which are themselves models and need calibration. Multi-turn evaluation scores state carry-over, tool-call correctness, and the final outcome. Because outputs vary between runs, repeat each scenario and report pass rates with their uncertainty.
- **Report signals:** **[R]** The report says Foundry's insights and multi-turn evaluation are GA; human annotation, rubric evaluators, and Agent Optimizer are in preview. The stated problem is agents that pass single demo answers but fail multi-turn. The pilot proposes a 50-case multi-turn test set.
- **Realistic example:** An agent answers questions about a warehouse. The test set has 50 conversations of 3 to 6 turns. Graders check that the correct table is chosen, the query returns the expected row count, and no write statements are issued. Each conversation runs three times.
- **Why it matters:** Evaluation is the gate before agents reach users. Without repeated runs, results are anecdotes.
- **Common misconception:** "An LLM judge is objective," and "passing the test set means production-ready." Judges have errors and test sets drift as usage changes.
- **Adjacent concepts:** C5, C7 (runtime enforcement), C3 (read-only permissions for optimization runs).
- **Hands-on exercise:** Write five multi-turn scenarios, each with an expected tool call and a pass criterion. Run each twice and note any disagreements between runs.
- **Recommended topic-file destination:** `ai-and-llm-systems.md`, proposed category "Agent and model evaluation."
- **Recommended review-card destination:** `review-cards/ai-and-llm-systems.md` (file-level).

### C7. Runtime guardrails and enforce versus audit modes

- **Classification:** NEW CONCEPT.
- **Prerequisites:** tool calling; authorization (C3); the difference between offline evaluation and runtime control; false positives and false negatives.
- **Intuition:** Evaluation estimates what an agent tends to do. A guardrail decides what it may do at the moment of action.
- **Precise explanation:** A policy check intercepts a proposed tool call with its arguments, evaluates rules, and returns allow or deny before execution. Audit (log-only) mode records would-be decisions without blocking, so you can measure false positives before enforcing. Defaults matter: fail-closed blocks when the check is unavailable, fail-open allows. Rules on free text, such as SQL strings, are brittle; database-level permissions are a stronger control.
- **Report signals:** **[R]** Agent controls in public preview can reject a tool action (the report's example is a transfer above a limit) before it runs. Custom guardrail rules are in private preview. Cost controls are not a guaranteed invoice cap. The pilot runs one agent control rule in audit mode.
- **Realistic example:** A data-operations agent has a `run_sql` tool. A rule blocks statements that are not SELECT or that touch a finance schema. In audit mode for two weeks, the rule logs 14 would-be blocks; review finds 3 legitimate queries, so the rule is tuned before enforcement.
- **Why it matters:** A prompt instruction such as "never delete" is not a control. A deterministic gate that logs its decisions is.
- **Common misconception:** "A system prompt is a guardrail," and "a budget is a spending cap." The report explicitly says cost controls are not a guaranteed cap.
- **Adjacent concepts:** C3 (database-level permissions as the stronger control), C6 (blocked events become test cases), observability (decision logs).
- **Hands-on exercise:** Write one guardrail rule for one tool. Define two audit-mode metrics: would-block rate and a sample of blocks for manual review.
- **Recommended topic-file destination:** `ai-and-llm-systems.md`, proposed category "Agent tool use and runtime controls." Cross-reference `security.md` for authorization.
- **Recommended review-card destination:** `review-cards/ai-and-llm-systems.md` (file-level).

### C8. Schema contracts and valid/invalid partitioning at boundaries

- **Classification:** NEW CONCEPT.
- **Prerequisites:** tables and DataFrames; dtypes and nullability; function boundaries in pipeline code; the difference between type checks and semantic constraints.
- **Intuition:** Check data where it crosses into a function or stage. Then decide explicitly what happens to bad rows, rather than letting them flow silently into reports.
- **Precise explanation:** A schema defines column names, types, nullability, and constraints such as uniqueness and value domains. A data contract adds ownership, meaning, and expectations. Validation can happen at three points: function boundaries (fail fast on inputs and outputs), table-level reports (pass/fail counts per rule), or row-level partitioning into valid and invalid (quarantine). Fail-fast halts the pipeline; quarantine keeps it running but requires an owner.
- **Report signals:** **[R]** Daffy decorators check function inputs and outputs; Pointblank produces validation reports; Dataframely separates valid from invalid rows. The Posit survey (30 November 2026) covers Pandera, Pointblank, Dataframely, and Daffy. The report marks exact release dates and version numbers as unverified: "[INCOMPLETE EVIDENCE]." It also notes that Dataframely v3 switched to lazy execution and recommends checking the changelog. It found no comparable R package in this window.
- **Realistic example:** A Polars function `clean_orders(df)` requires `order_id` to be unique and non-null, `amount` to be non-negative, and `currency` to be in an allowed list. Valid rows go to the warehouse. Invalid rows go to a quarantine table with the rule name. A daily report counts failures by rule.
- **Why it matters:** Bad data often fails silently inside aggregates. Validation makes failures explicit and attributable.
- **Common misconception:** "Validation is type checking." Types do not capture semantics such as non-negativity or uniqueness. Also, "dropping invalid rows is cleaning": silent drops can bias results.
- **Adjacent concepts:** C2 (validation after parsing), C9 (when checks execute), C5 (rule checks complement confidence scores), data contracts with upstream producers.
- **Hands-on exercise:** Write five rules for one dataset. For each, name an owner, an expected pass rate, and the action taken on failure.
- **Recommended topic-file destination:** `validation-and-data-quality.md`, proposed category "Schemas, contracts, and quarantine." Cross-reference `data-processing.md` for pipeline placement.
- **Recommended review-card destination:** `review-cards/validation-and-data-quality.md` (file-level).

### C9. Lazy versus eager execution

- **Classification:** NEW CONCEPT.
- **Prerequisites:** DataFrame operations; the idea of a query plan; side effects in user functions; repeated reads of a source.
- **Intuition:** Eager execution runs each step immediately. Lazy execution records a plan and runs it when you collect. The engine can optimize, but the timing of errors and side effects changes.
- **Precise explanation:** Eager operations materialize results immediately. Lazy operations build a logical plan that runs at a collect or sink step, enabling optimizations such as predicate and projection pushdown. Consequences include: errors surface at collect time; a validation check that inspects values triggers a full computation; and if a lazy plan is collected twice, the source may be scanned twice.
- **Report signals:** **[R]** Dataframely v3 switched to lazy execution, so the report recommends checking the changelog before upgrading schemas. The general Polars lazy API model is **[G]**; the report does not describe Dataframely's internals.
- **Realistic example:** A `LazyFrame` for orders is used both for a summary report and a quarantine extract. Each branch calls `collect()`, so the source is scanned twice. Collecting once, or caching the result, makes the cost explicit.
- **Why it matters:** Lazy execution affects when checks run, what they cost, and where failures appear, which is relevant to upgrade risk.
- **Common misconception:** "Lazy just means faster." It changes timing and error location, not only speed. Also, "calling a function means it ran": under lazy execution, it may not have run yet.
- **Adjacent concepts:** C8 (validation placement), batch and streaming models, memory use.
- **Hands-on exercise:** Build a small lazy pipeline with a logging side effect in one step. Predict when it runs, then check by collecting once and then twice.
- **Recommended topic-file destination:** `data-processing.md`, proposed category "Execution models (eager and lazy)."
- **Recommended review-card destination:** `review-cards/data-processing.md` (file-level).

## Proposed permanent-resource changes

No changes are proposed in this run. Following the run instructions, I have not proposed modifications to `learning/README.md`, any `learning/<topic>.md`, or any `review-cards/<topic>.md`. The routing below records where each concept would be recommended for the later human-reviewed process.

| Concept | Recommended topic file | Recommended review-card file | Status |
|---|---|---|---|
| C1 Dependency supply chain | security.md | review-cards/security.md | NEW |
| C2 Untrusted input and parsers | security.md | review-cards/security.md | NEW |
| C3 Least privilege and attribution | security.md | review-cards/security.md | NEW |
| C4 Release maturity and rollout | deployment-and-infrastructure.md | review-cards/deployment-and-infrastructure.md | NEW |
| C5 Precision, recall, F1, calibration | statistics-and-evaluation.md | review-cards/statistics-and-evaluation.md | NEW |
| C6 Multi-turn agent evaluation | ai-and-llm-systems.md | review-cards/ai-and-llm-systems.md | NEW |
| C7 Runtime guardrails | ai-and-llm-systems.md | review-cards/ai-and-llm-systems.md | NEW |
| C8 Schema contracts and quarantine | validation-and-data-quality.md | review-cards/validation-and-data-quality.md | NEW |
| C9 Lazy versus eager execution | data-processing.md | review-cards/data-processing.md | NEW |

Items for the human-reviewed process to verify (these are checks, not proposed edits):

- Restore or retrieve the six topic files and six review-card files, which are currently 1 byte. Confirm they are empty and recheck every NEW classification.
- Confirm the category and section names used above. They are proposals because the file structures were not retrieved.
- Confirm that no new topic file is needed. The report's routing rule is satisfied by the existing files for all nine concepts.

## Proposed review cards

**C1. Dependency supply chain**
- **Recall:** Exposure is determined by the resolved dependency graph in each environment, not by the top-level requirements list.
- **Mental hook:** The lockfile is the packing list; the inverted tree shows who packed each item.
- **Why I care:** An advisory with no upstream fix cannot be solved by upgrading.
- **Contrast:** Top-level dependency versus resolved transitive version.
- **Tiny example:** `uv tree --frozen --invert --package orjson` (per the report).
- **Test yourself:** Why can a requirements-file search give a false "not affected"?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/security.md.

**C2. Untrusted input and parsers**
- **Recall:** The parser or serializer is code that runs on external bytes; a safe format does not guarantee a safe implementation.
- **Mental hook:** A parser is a doorman who has to open every package.
- **Why I care:** Partner JSON enters pipelines without a human look.
- **Contrast:** Data format safety versus library implementation safety.
- **Tiny example:** Enforce a size limit before parsing, and a schema check after.
- **Test yourself:** Which two controls go before and after parsing, and why?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/security.md.

**C3. Least privilege and attribution**
- **Recall:** Authentication identifies the actor; authorization limits the actions; audit logs record the identity used.
- **Mental hook:** A borrowed key opens every door and signs every log entry with your name.
- **Why I care:** Agent actions under a personal token inherit its full blast radius.
- **Contrast:** Personal token versus scoped service identity.
- **Tiny example:** A token scoped to one repository with branch policies.
- **Test yourself:** Why does an audit log that shows a user's name not prove a human acted?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/security.md.

**C4. Release maturity and rollout**
- **Recall:** GA carries SLA and compatibility commitments; preview does not; pin API versions and roll out in stages.
- **Mental hook:** "Available" is a shop window, not a warranty.
- **Why I care:** The report recommends holding Patch 10 and not using the 2026-06-01-preview API for production.
- **Contrast:** Preview versus GA.
- **Tiny example:** `api-version` pinned in configuration, with a flag routing 5% of sandbox traffic.
- **Test yourself:** What is the first thing to check before moving a preview API into production?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/deployment-and-infrastructure.md.

**C5. Precision, recall, F1, calibration**
- **Recall:** Precision = TP/(TP+FP), recall = TP/(TP+FN), and calibration checks whether confidence matches observed accuracy.
- **Mental hook:** Precision asks "were my answers right?"; recall asks "did I find what I should?"
- **Why I care:** A 97% vendor F1 is not a forecast for my invoices.
- **Contrast:** Headline benchmark versus field-level results on my own gold labels.
- **Tiny example:** 108 correct, 8 wrong, 4 missing out of 120 gives F1 ≈ 0.915.
- **Test yourself:** If predictions with confidence 0.8 are correct 60% of the time, what does that imply?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/statistics-and-evaluation.md.

**C6. Multi-turn agent evaluation**
- **Recall:** Evaluate whole conversations with repeated runs, and check the graders themselves.
- **Mental hook:** One good answer is a photo; a trajectory is a film.
- **Why I care:** The report notes agents that pass single demos can still fail multi-turn.
- **Contrast:** Single-turn accuracy versus trajectory pass rate.
- **Tiny example:** 50 scenarios, each run three times, with a pass rate per scenario.
- **Test yourself:** Why is an LLM judge's score not automatically ground truth?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/ai-and-llm-systems.md.

**C7. Runtime guardrails**
- **Recall:** A guardrail checks each tool call before it runs; audit mode measures would-be blocks before enforcement.
- **Mental hook:** A prompt is a request; a guardrail is a turnstile.
- **Why I care:** The report says cost controls are not a guaranteed cap, so do not treat them as one.
- **Contrast:** Enforce mode versus audit mode.
- **Tiny example:** A rule blocking non-SELECT SQL, logged for two weeks before enforcement.
- **Test yourself:** Why is database-level permission often stronger than a text-matching rule?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/ai-and-llm-systems.md.

**C8. Schema contracts and quarantine**
- **Recall:** Validate at boundaries, and decide explicitly what happens to invalid rows.
- **Mental hook:** A checkpoint with a quarantine lane, not a trash chute.
- **Why I care:** Bad rows that reach reports fail silently and are hard to attribute.
- **Contrast:** Type checks versus semantic constraints.
- **Tiny example:** `amount >= 0` and unique `order_id`, with failures routed to a quarantine table.
- **Test yourself:** What is the risk of silently dropping invalid rows?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/validation-and-data-quality.md.

**C9. Lazy versus eager execution**
- **Recall:** Lazy execution defers work to collect time, which changes when errors appear and how often sources are scanned.
- **Mental hook:** Eager is cooking as you go; lazy is writing the recipe and cooking when the guests arrive.
- **Why I care:** The report flags Dataframely's switch to lazy execution as an upgrade risk.
- **Contrast:** Eager materialization versus lazy plan collection.
- **Tiny example:** Two `collect()` calls on the same LazyFrame scan the source twice.
- **Test yourself:** Why might a validation error appear later than expected after an upgrade?
- **First learned date:** 2026-12-21.
- **Recommended review-card destination:** review-cards/data-processing.md.

## Questions worth discussing

1. For an orjson exposure with unknown installed versions, what is the fastest reliable way to bound exposure across dev, CI, and production images, and what evidence would count as "verified clean"?
2. If a preview API performs better on our 30 documents, what evidence threshold would justify moving a client-facing pipeline off the GA version?
3. How many hand-labelled documents do we need to tell a 97% field accuracy from a 93% one with useful confidence? How would the answer change if errors are costly for some fields?
4. When is a rule-based guardrail sufficient, and when must permissions be enforced at the database or API level?
5. Should a lazy validation check run before or after expensive transformations, and who owns the quarantine table?
6. If an agent acts under an engineer's name, what does that mean for audit, incident response, and offboarding?

## Safety and permanence

- This is a **DRAFT** for discussion with a Learning Coach. No files were created, modified, or appended. No permanent index, topic, or review-card file was changed.
- The proposals above are recommendations, not completed changes.
- Facts come from the report and have not been independently verified here. In particular: the orjson mechanism and affected-version list; the Patch 10 issues (user-reported, not confirmed by Microsoft); the vendor benchmark; the Pointblank and Dataframely versions and dates (marked incomplete in the report); and the Copilot integration limits (from secondary reporting). Astral's ty was excluded as unverified.
- The existing topic and review-card files are empty, so no finalized content was compared. All nine concepts are NEW CONCEPT pending restoration of those files.
- Pilot data should stay anonymized. The report notes that annotated agent traces can contain sensitive content and that local Copilot session history stores private code.
