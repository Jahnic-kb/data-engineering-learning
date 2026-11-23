# Learning workshop — 2026-11-23

**DRAFT for discussion with a Learning Coach.** Review type: biweekly_opportunity. Scan window: 2–23 Nov 2026. Prepared for Beck, Jahnic. Installed versions at Kienbaum are unknown. Facts below are as reported in the supplied release-intelligence report and have not been independently verified. No permanent files were created or changed.

## Urgent actions

These are operational tasks. Complete them before the workshop.

1. **agent-framework on PyPI.** Per [Wiz](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi), malicious releases 1.26.1 and 1.26.2 were published on 17 Nov and then removed. Search lockfiles, CI logs, virtual environments, and container images for these versions. If you find them, treat that environment as compromised: rebuild from clean images, rotate every secret it could reach, and audit Azure managed identities and GitHub federated credentials. Wiz names 1.26.0 as the latest safe version. Confirm the release history on PyPI yourself before pinning anything.
2. **Python security releases.** The report lists 3.15.2, 3.14.10, 3.13.18, 3.12.16, and 3.11.18, released 25 Oct 2026 ([python.org downloads](https://www.python.org/downloads/)). Inventory interpreters on laptops, runners, containers, and images, and move each to the patch release for its minor version. A third-party link to CVE-2026-115557 is unverified.
3. **pandera.** Version 0.36.0 fixes a remote code execution issue in tensordict loading (GHSA-vpwq-239f-3cf7), per the [pandera releases page](https://github.com/unionai-oss/pandera/releases). Upgrade wherever pandera is installed. Prioritize any code path that loads tensordict objects.

## Why these concepts matter this week

Four of the five items put an automated actor into a path that used to be human-only: an AI reviewer on pull requests, an agent that opens and may merge changes, an LLM feature that needs tracing and evaluation, and an extraction pipeline that can be run in a more expensive mode. The fifth item, DuckDB and DuckLake, is about how data is stored and read back correctly. The common lesson is that each new actor needs the same controls as a human: clear permissions, measured quality, known cost, and pinned versions. Cost-per-unit pricing appears in several items, so the pilots must measure cost directly rather than assume it.

## Learning map

```text
Pull requests and branch policies
↓
Human approval gates (Modules 1, 4)
↓
Agents acting on repositories and identities (Module 4)
↓
Least privilege and credential audit (Module 4, Urgent actions)

LLM calls, spans, and cost
↓
Traces and attribution (Module 2)
↓
Evaluation against labeled examples (Modules 1, 2, 3)
↓
Field accuracy, precision, percentile latency (Modules 1, 3)

Parquet files and metadata
↓
Catalog, snapshots, time travel (Module 5)
↓
Statistics-based pruning and correctness (Module 5)
```

## Module 1 — Copilot Code Review for Azure Repos

Sources: [Copilot Code Reviews for Azure Repos is GA](https://devblogs.microsoft.com/devops/copilot-code-reviews-for-azure-repos-is-generally-available/) and [Azure DevOps and GitHub agentic journey](https://devblogs.microsoft.com/devops/azure-devops-and-github-start-your-agentic-journey-where-you-are/).

**Classification:** NEW CONCEPT (the supplied topic files are empty).

**Learning goal:** Explain how an AI first-pass review fits into a human-approved pull request flow, and design a pilot that measures usefulness and cost instead of assuming them.

**Key concepts**

- **Human-in-the-loop gate.** The report says humans still approve. An AI comment is advice; the required human approval and branch policy are the merge control. *Prerequisite: branch policies.*
- **Precision and false positives.** Precision is the share of AI suggestions that were useful:
  $$
  \text{Precision} = \frac{TP}{TP + FP}
  $$
  The report says false positives are likely and R and SQL quality is untested. *Prerequisite: confusion-matrix terms.*
- **Metered cost per unit.** The report gives USD 0.01 per GitHub AI credit per review, with Azure Cost Management tags and budget alerts. Credits consumed per review must be measured in the pilot. *Prerequisite: unit economics.*
- **Versioned review instructions (inference).** Custom instructions steer review behavior, so they should be versioned and tested like code.
- **Baseline and fixed window.** Compare against pre-pilot metrics over a fixed four-week period.

**Hands-on exercise (about 45 minutes):** Take 40 past pull requests from a sandbox repository that contains SQL joins. A reviewer labels each AI comment as accepted, false positive, or missed issue. Calculate precision, then write a short recommendation that states the sample-size limits.

**Review questions**

1. Why isn't an AI approval a merge control, and what must the branch policy enforce?
2. With 12 accepted and 8 false-positive comments, what is precision? Why is this sample too small for a firm decision?
3. Which two Azure Cost Management features does the report name for attributing cost?

**Destinations:** Topic file `deployment-and-infrastructure.md` (CI/CD review gates and cost attribution). Secondary cross-reference: `software-architecture.md` (review rules as versioned configuration). Review card: `review-cards/deployment-and-infrastructure.md`.

## Module 2 — Langfuse (v4, Python SDK v5) and OpenLIT

Sources: [Langfuse changelog](https://langfuse.com/changelog) and [OpenLIT releases](https://github.com/openlit/openlit/releases).

**Classification:** NEW CONCEPT.

**Learning goal:** Understand what an LLM trace records, how cost and evaluation attach to traces, and how to pin and pilot an observability SDK safely.

**Key concepts**

- **Trace and span.** A trace covers one request end to end. Spans are timed steps (retrieval, model call, tool call) nested inside it. *Prerequisite: distributed tracing basics.*
- **Cost attribution.** Cost is roughly tokens multiplied by the model's price per token. Aggregating by feature or user tag shows where money goes. *Prerequisite: token counting.*
- **Evaluators.** An evaluator scores a trace, either by rule or by an LLM judge. Check it against human labels before trusting its scores. *Prerequisite: agreement measures.*
- **OpenTelemetry-native instrumentation.** Vendor-neutral spans make a backend change cheaper. The report contrasts OpenLIT (OpenTelemetry-native, self-hosted) with Langfuse. *General teaching context.*
- **Major-version pinning.** The report says Python SDK v5 is on the pilot path, pinned, with migration notes to check. *Prerequisite: semantic versioning.*

**Hands-on exercise:** In a sandbox, wrap one toy LLM function (a stub that returns token counts) so that each step emits a span with a cost field. Run it on 50 synthetic inputs. Check that the span tree matches the code path, and hand-calculate the cost of three traces against the dashboard values. Use no production data.

**Review questions**

1. What is the difference between a trace and a span, and how would a retrieval step nested in a request appear?
2. Why test an LLM-judge evaluator against human labels before relying on it?
3. What should you do before upgrading a pinned major SDK version in a service?

**Caution:** The report says Langfuse Cloud trace-level evaluators reportedly stopped after 16 Nov 2026. This is unverified, so do not teach Cloud evaluator behavior until it is checked. The third-party ClickHouse acquisition report is also unverified and matters for licensing. The report recommends a self-hosted pilot, but self-hosting has not been tested.

**Destinations:** Topic file `observability-and-reliability.md` (tracing, cost, monitoring). Secondary: `ai-and-llm-systems.md` (evaluators). Review card: `review-cards/observability-and-reliability.md`.

## Module 3 — Azure Content Understanding agentic mode

Sources: [When one pass isn't enough](https://devblogs.microsoft.com/foundry/when-one-pass-isnt-enough-agentic-mode-in-azure-content-understanding/) and [Content Understanding overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/overview).

**Classification:** NEW CONCEPT.

**Learning goal:** Compare single-pass and agentic extraction on a labeled document set, and decide from field accuracy, cost, and latency rather than from vendor examples.

**Key concepts**

- **Single-pass versus agentic extraction.** The report says agentic mode plans steps, navigates tables, inspects charts, and checks results. This adds cost and latency, and standard mode remains the default. *General context: a plan, act, check loop.*
- **Gold sets and field-level accuracy.** Score each extracted field against a known answer, using exact match or a numeric tolerance. Accuracy is measured per field, not per document. *Prerequisite: schemas.*
- **Latency distributions.** Report median and 90th percentile, not only the mean, because a few slow documents can dominate a batch. *Prerequisite: percentiles.*
- **Preview versus GA API versions.** The report lists 2025-11-01 as the production (GA) API version and 2026-06-01-preview as preview. Production pipelines should pin the GA version.
- **Vendor-supplied evidence.** The 137-page bulletin example is supplied by the vendor. Treat it as a demonstration, not a benchmark.

**Hands-on exercise:** Choose 30 documents with known answers, including some with tables. Run both modes, mark each field correct or incorrect, and calculate accuracy by mode and by field type. Record median and p90 latency and cost per document. Write a one-page decision.

**Review questions**

1. Why report p90 latency alongside the mean for a batch of 30–50 documents?
2. Field accuracy is 92% in standard mode and 95% in agentic mode across 40 documents. What checks are needed before concluding that agentic mode is better?
3. Why should a production pipeline pin the GA API version rather than the preview version?

**Destinations:** Topic files `ai-and-llm-systems.md` (agents, model evaluation) and `validation-and-data-quality.md` (gold sets, output validation). Review card: `review-cards/ai-and-llm-systems.md`, with a cross-reference to `review-cards/validation-and-data-quality.md`.

## Module 4 — GitHub Copilot app with Azure Repos

Source: [Azure DevOps integration with the GitHub Copilot app (public preview)](https://devblogs.microsoft.com/devops/azure-devops-integration-with-the-github-copilot-app-public-preview/).

**Classification:** NEW CONCEPT.

**Learning goal:** Understand how agent-created changes get authorship, approval, and identity, and why merge authority should stay off by default.

**Key concepts**

- **Least privilege.** An agent should hold only the scopes its task needs. Opening a pull request and merging one are different privilege levels. *Prerequisite: role-based access control.*
- **Non-human identity and attribution.** Agent actions should be traceable to an identity separate from any human. The report flags attribution as unverified. *Prerequisite: service principals.*
- **Branch policies and separation of duties.** Required human reviewers and passing checks form the control. A merge that bypasses the approver defeats it. *Prerequisite: pull request workflow.*
- **Opt-in feature flags.** The report says the feature is off by default under Settings > Experimental. Enable it per repository, with a named owner.
- **Federated credentials.** Short-lived tokens bound to a repository or branch reduce stored secrets. These are the credentials the urgent audit should check. *Prerequisite: OIDC basics.*

**Hands-on exercise:** In a sandbox repository, write a table of what the agent identity can do: read, push a branch, open a pull request, approve, merge, and read secrets. Require one human approval and passing checks. Then have the agent make a bug fix and add one test. Record which controls blocked which actions. Do not enable Agent Merge on production.

**Review questions**

1. Why is Agent Merge a different risk from an agent opening a pull request?
2. What does separation of duties require for an agent-authored change that a human approved?
3. Which credentials should be audited first after the agent-framework incident, and why?

**Destinations:** Topic files `security.md` (least privilege, identities, secrets) and `deployment-and-infrastructure.md` (branch policies, CI gates). Review card: `review-cards/security.md`, with a cross-reference to `review-cards/deployment-and-infrastructure.md`.

## Module 5 — DuckDB 2.0 and DuckLake

Sources: [DuckDB releases](https://github.com/duckdb/duckdb/releases) and [ducklake R package on CRAN](https://cran.r-project.org/web/packages/ducklake/index.html).

**Classification:** NEW CONCEPT.

**Learning goal:** Understand how a lake's data files differ from its catalog, how snapshots support ACID and time travel, and why wrong Parquet statistics can silently return fewer rows.

**Key concepts**

- **Data files versus catalog.** Parquet files hold the data. The catalog (the report lists DuckDB, PostgreSQL, SQLite, and MySQL) holds table versions, snapshots, and file lists. *Prerequisite: metadata and database transactions.*
- **Snapshots, ACID, and time travel.** Each committed change creates a snapshot, and earlier snapshots remain queryable until they expire. *Prerequisite: isolation levels.*
- **Row-group statistics and pruning.** Minimum and maximum values per row group let readers skip data. The report says v2.0.1 fixed statistics for all-NULL row groups. *General inference: wrong statistics can skip matching rows without an error.*
- **Batch writes and chunking.** The report says v2.0.0 added async Parquet writes, and v2.0.1 fixed appends for chunks larger than the vector size. Test large batches, not only small ones. *Prerequisite: batch sizing.*
- **Pre-1.0 API stability.** The report says the ducklake R package is pre-1.0, so expect breaking changes and pin the version.

**Hands-on exercise (R, sandbox):** Install a pinned DuckDB and ducklake version. Create a lake with a PostgreSQL catalog, then write three versions of a small orders table. Query each snapshot with time travel and reconcile counts and sums against the same data computed in dplyr. Write a Parquet file with an all-NULL column and inspect its statistics with DuckDB's `parquet_metadata()`. Finally, append a batch well above the default vector size (about 2,048 rows) and compare row counts.

**Review questions**

1. Where does the catalog sit relative to the Parquet files, and what breaks if it is lost?
2. Why is time travel a consequence of snapshots rather than a separate feature?
3. Why can a wrong minimum or maximum statistic return fewer rows without any error?

**Destinations:** Topic files `databases.md` (transactions, snapshots, query execution) and `data-processing.md` (file formats, batch writes). Review card: `review-cards/databases.md`, with a cross-reference to `review-cards/data-processing.md`.

## Proposed review cards

All cards are proposals. First learned is 2026-11-23 for each.

| Concept | Recall | Mental hook | Destination |
|---|---|---|---|
| Human-in-the-loop gate | AI review advises; a required human approval controls the merge | Bouncer with a checklist, not a second bouncer | review-cards/deployment-and-infrastructure.md |
| Precision | Useful suggestions divided by all suggestions | Of the alarms, how many were real? | review-cards/deployment-and-infrastructure.md (cross-ref statistics-and-evaluation.md) |
| Metered cost per unit | Cost equals units consumed times rate, tagged for attribution | Every review has a price tag | review-cards/deployment-and-infrastructure.md |
| Trace and span | A trace is one request; spans are timed steps inside it | Receipt with line items | review-cards/observability-and-reliability.md |
| Cost attribution | Tokens times price per model, grouped by tag | Cost by department, not just a total | review-cards/observability-and-reliability.md |
| Evaluator validation | Check a judge against human labels before trusting it | Calibrate the scale before weighing | review-cards/observability-and-reliability.md (cross-ref ai-and-llm-systems.md) |
| Single-pass versus agentic | Agentic adds planning and checking loops, at more cost and latency | One read versus reading, checking, and rereading | review-cards/ai-and-llm-systems.md |
| Field-level accuracy | Score each extracted field against a gold answer | Grade each question, not the whole exam | review-cards/validation-and-data-quality.md |
| Percentile latency | Report p90 alongside the mean | The mean hides the slow tail | review-cards/ai-and-llm-systems.md |
| Least privilege | Grant only the scopes a task needs | Keys for the room, not the building | review-cards/security.md |
| Separation of duties | The author cannot be the only approver | Four eyes on a change | review-cards/security.md |
| Federated credentials | Short-lived, scoped tokens replace stored secrets | Temporary badge instead of a copied key | review-cards/security.md |
| Catalog versus data files | Catalog tracks versions and file lists; Parquet holds data | Index card catalog and the books | review-cards/databases.md |
| Snapshots and time travel | Each commit creates a queryable version | Dated copies of the ledger | review-cards/databases.md |
| Row-group statistics | Min and max per row group let readers skip data | Chapter labels in a book | review-cards/data-processing.md |

## Proposed permanent-resource changes

These are proposals only. Nothing has been changed.

- **learning/README.md (index):** No new topic files are proposed. Add links to the concepts above under the relevant existing categories after Learning Coach approval. Confirm that review-cards filenames mirror topic filenames, since this was assumed.
- **Topic files (currently a single newline each):** Propose section headings for the concepts in the table. Additional cross-references are proposed for `statistics-and-evaluation.md` (precision, percentiles) and `software-architecture.md` (versioned review configuration). Neither file was supplied, so their contents could not be checked.
- **Review-card files:** Propose adding the cards in the table. No existing cards exist to modify.
- **Gating:** Make no permanent change until the UNVERIFIED items below are checked.

## Questions worth discussing

1. What false positive rate should the Copilot Code Review pilot accept, and who decides?
2. How should a team tell a trustworthy evaluator from one that merely sounds confident?
3. Where should the line sit between an agent opening a pull request and merging it?
4. When is a self-hosted OpenTelemetry-native stack worth the operating burden compared with a managed SDK?
5. If agentic extraction doubles cost for a small accuracy gain, how would you decide?
6. Should a lake catalog be treated as a single point of failure, and how would you back it up?

## Footer: to verify before teaching

Items below are unverified or secondary-sourced. Do not teach them as fact until checked:

- Langfuse Cloud trace-level evaluators reportedly stopped after 16 Nov 2026 (Module 2).
- Microsoft Foundry evaluation GA (not used in any module).
- CVE-2026-115557 linked to the Python security releases (Urgent actions).
- Azure o3/o4-mini retirement on 19 Nov 2026, per a secondary report (not used in any module).
- Agent identity attribution for the Copilot app with Azure Repos (Module 4).
- Langfuse ClickHouse acquisition, per third-party reports, relevant to licensing (Module 2).
