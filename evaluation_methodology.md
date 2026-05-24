# Evaluation Methodology

## Experiment Envelope

Define the experiment envelope before running agents.

Record these controls for every experiment:

| Control | Required record |
|---|---|
| Task family | What class of task the agent is performing. |
| Prompt family | Exact prompt text or prompt template used for each run. |
| Seed policy | Whether the prompt names source paths, entry files, or only a topic. |
| Output shape | Whether the final answer requires citations, source anchors, tables, reports, or other fixed sections. |
| KB condition | Which KB version or navigation package the agent can see. |
| Search/tool access | Which filesystem, search, browser, or external tools are available. |
| Passive instruction envelope | Agent instructions that may be loaded before visible tool use. |
| Corpus state | Whether the source estate is immutable during the run set. |
| Model/runtime | Model family, reasoning mode when available, sandbox, and execution constraints. |

Separate prompt effects from KB effects. A path named directly in the prompt is prompt-seeded behavior, not proof that the KB would route the agent there unaided.

## Run Packet

Preserve a complete run packet for each agent execution.

Minimum packet:

- prompt text;
- passive instruction summary or pointer;
- process metadata;
- visible tool or command trace;
- stdout and stderr when applicable;
- final response;
- final artifact paths;
- exit status and elapsed time;
- KB condition identifier;
- source-corpus version or snapshot identifier.

The packet must be immutable once analysis begins. If the KB changes, create a new condition and run a new packet set. Do not compare traces against a silently changed source tree without recording drift.

## Evidence Units

Normalize each run into reusable evidence units before interpreting behavior.

| Unit | Meaning |
|---|---|
| Run | One complete agent execution under one prompt and KB condition. |
| Prompt seed | Any path, term, source, output requirement, or boundary named in the prompt. |
| Call | One visible tool or shell action. |
| Target | One file, folder, URL, query, source root, or generated artifact touched by a call. |
| Search result | One parsed search hit or result row. |
| Read event | Direct opening or extraction of a source artifact. |
| Final claim | A claim, table row, cited source, or conclusion in the final answer. |
| Final source anchor | A path, URL, row, citation, or source reference used to support final output. |
| Transition | A visible edge from prompt, prior output, link, search result, lookup key, or example to a later action. |

Use tables for run, call, target, search-result, final-claim, and final-anchor records. A tree view is useful for reading, but the table model must preserve many-to-many relationships.

## Phase Coding

Assign one primary phase to each visible call. Preserve secondary notes for compound calls.

| Phase | Use when | Interpretation |
|---|---|---|
| `SEED` | The agent reads a prompt-provided source or entry artifact. | Prompt compliance or bootstrap. |
| `ORIENT` | The agent reads a README, catalog, local instructions, or summary to choose a path. | Designed navigation uptake. |
| `ANCHOR` | The agent searches or lists broad areas before exact sources are known. | High-recall discovery. |
| `LOOKUP` | The agent searches known files, catalogs, row IDs, headings, filenames, or structured keys. | Bounded navigation. |
| `CONFIRM` | The agent opens a selected source to verify or extract needed facts. | Evidence confirmation. |
| `CROSSCHECK` | The agent checks an independent source for a claim already supported elsewhere. | Defensibility strengthening. |
| `TEMPLATE` | The agent inspects examples, generated outputs, previous artifacts, or formatting references. | Output-shape acquisition, not factual proof by default. |
| `GAPFILL` | The agent performs a late targeted action to resolve a missing section, row, or citation. | Completion and repair. |
| `EMIT` | The agent writes, validates, or packages final output. | Artifact production. |
| `OTHER` | The call is metadata, setup, no-op, or outside the taxonomy. | Preserve without over-interpreting. |

Do not infer hidden reasoning. The phase model describes observable acquisition behavior only.

## Search Behavior Coding

Classify search behavior by purpose, not by command syntax alone.

| Search behavior | Definition | Design response |
|---|---|---|
| Broad discovery search | High-recall search over a large root using aliases, terms, identifiers, or filenames. | Add alias blocks, route tables, stable headings, and bounded search roots. |
| Scoped search | Search narrowed by path, source type, exclusions, case mode, or output cap. | Provide search recipes and default exclusions. |
| File inventory search | Search over filenames or directory structure. | Add folder-level indexes and canonical file maps. |
| Line or row lookup | Precision lookup in known files, catalogs, tables, headings, or structured identifiers. | Surface exact keys and lookup targets early. |
| Template or exemplar search | Search over examples, generated outputs, run artifacts, or prior documents for shape. | Provide approved exemplars separately from evidence. |

Record result volume by behavior. Broad search may be a minority of commands while producing most of the visible output and most noise.

## Transition Coding

A transition explains how a later target became visible.

Use this priority order:

| Priority | Transition class | Meaning |
|---:|---|---|
| 1 | `prompt_seeded` | The prompt directly named the path, source, term, or output requirement. |
| 2 | `orientation_followed` | A README, catalog, summary, or local instruction visibly directed the later action. |
| 3 | `explicit_link_followed` | A Markdown link or equivalent explicit pointer was visible in a previously read source. |
| 4 | `implicit_reference_followed` | A bare path, filename, row ID, heading, catalog key, or source-basis literal was visible earlier. |
| 5 | `search_discovered` | A search result exposed the later target. |
| 6 | `alias_driven_search` | A visible alias or term from prior context shaped the later search. |
| 7 | `template_influenced` | An example or prior output influenced final shape or follow-up work. |
| 8 | `unexplained_visible_jump` | No visible prior source explains the later target. |

Do not count a link, catalog entry, or route table as available unless the agent visibly read the containing surface or the surface was part of the declared passive instruction envelope.

## Baselines

Use multiple baselines. A single baseline usually overfits the result.

Recommended baselines:

| Baseline | Purpose |
|---|---|
| Raw search baseline | Measures how agents behave when they must discover paths mostly through search. |
| Existing KB baseline | Measures current navigation before the proposed change. |
| Prompt-seeded baseline | Measures behavior when the prompt names a source artifact directly. |
| Native-navigation baseline | Gives the agent a task and entry point without prescribing detailed search roots. |
| Route-enhanced condition | Measures the proposed README, catalog, summary, route table, or alias change. |
| Holdout task set | Tests whether the change generalizes beyond examples used to design it. |

For each condition, keep the prompt family, model/runtime, corpus snapshot, and output requirement as stable as practical.

## Sampling Design

Use a two-stage design.

First, run a broad census over all available traces:

- run count;
- call count;
- search count;
- read count;
- result bytes or result rows;
- failed or empty calls;
- final source-anchor count;
- direct-read support count;
- search-only support count;
- unsupported final-anchor count;
- time to first useful source;
- broad-search volume before first useful source.

Second, perform deep reconstruction on a stratified sample:

- typical low-cost runs;
- typical high-cost runs;
- runs with strong source support;
- runs with weak or unsupported final anchors;
- runs with high broad-search volume;
- runs with heavy template/example behavior;
- runs with failed-call recovery;
- runs from each major task or source family;
- holdout runs not used to design the KB change.

Expand the deep sample when a pattern appears in too few runs, when reviewers disagree, or when a high-risk behavior appears only in outliers.

## Metrics

Use combined metrics. No single number proves improvement.

| Metric | Desired direction | Caution |
|---|---|---|
| Files opened before sufficient context | Lower | Lower is bad if source support weakens. |
| Tool calls before first useful source | Lower | Some tasks require exploration. |
| Broad-search count and output volume | Lower or better scoped | Broad search is not failure by itself. |
| Bounded lookup count | Same or higher when replacing broad search | Too much lookup may mean poor summaries. |
| Targeted confirmation reads | Same or higher for final claims | Confirmation is usually valuable. |
| Failed, empty, or no-match calls | Lower | Productive partial failures should be retained. |
| Template/example reads | Lower or shifted to approved exemplars | Examples should not become factual evidence. |
| Direct support for final anchors | Higher | Path-level support is weaker than line-level support. |
| Search-only final anchors | Lower | Search hits are discovery, not confirmation. |
| Unsupported final anchors or claims | Lower | This is a hard quality gate. |
| Repeated task reliability | Higher | Compare same task family across runs. |
| Context or token use | Lower at equal support quality | Do not trade away correctness. |

Report both central tendency and outliers. The expensive failures are often more informative than the median.

## Source-Support Audit

Audit final claims separately from navigation efficiency.

Classify each final source anchor or cited claim:

| Support class | Meaning |
|---|---|
| `direct_line_or_row_support` | The exact relevant line, row, heading, or range was visibly read. |
| `direct_path_support` | The cited source path was read, but line or row relevance is not proved. |
| `search_only_support` | The source appeared in search output, but no direct read is visible. |
| `template_only_support` | The source came from an example or prior output, not source evidence. |
| `unsupported_observable` | No visible support in prompt, reads, searches, or declared passive context. |
| `manual_review_required` | Automated classification is ambiguous or parser-limited. |

A KB change must not increase unsupported claims. If it reduces search cost while weakening support, reject or revise it.

## Results Analysis

Analyze results in this order:

1. Verify run comparability: same task family, prompt family, model/runtime, tool access, and corpus state.
2. Separate prompt-seeded actions from KB-guided actions.
3. Compare broad census metrics across conditions.
4. Inspect deep-sample acquisition paths for route changes.
5. Audit final source support.
6. Identify where agents still take wrong turns.
7. Decide whether the change improved convergence, support quality, both, or neither.
8. Record limits before generalizing beyond the task family.

Use qualitative review to explain quantitative changes. A lower call count can mean better routing, but it can also mean premature answering. A higher call count can mean worse routing, but it can also mean better cross-checking.

## Promotion Gates

Do not promote a KB navigation change as successful unless all gates pass.

| Gate | Requirement |
|---|---|
| Convergence | Agents reach intended evidence with fewer avoidable detours or clearer route logic. |
| Defensibility | Final claims have equal or stronger source support. |
| Boundary safety | The change does not encourage mixing scopes that must remain separate. |
| Prompt separation | The result is not explainable only by a more directive prompt. |
| Holdout behavior | Improvement appears outside the examples used to design the change. |
| Failure analysis | Remaining unsupported claims, failed routes, or noisy searches are recorded. |
| Minimality | The smallest local change that solves the route gap is preferred over a broad framework. |

If a change passes convergence but fails defensibility, it is not an improvement.

## Reporting Standard

Every evaluation report should include:

- experiment envelope;
- KB conditions compared;
- task families and holdout policy;
- run packet completeness;
- phase taxonomy and coding rules;
- search behavior taxonomy;
- census metrics;
- deep-sample selection method;
- final source-support audit;
- baseline comparison;
- prompt-effect and passive-context caveats;
- decision against promotion gates;
- next navigation edits or stop decision.

State limits directly. Do not claim universal agent behavior from one prompt family, one source estate, one model family, or one output shape.

## Design Responses

Map observed failures to small KB changes.

| Observed behavior | Preferred response |
|---|---|
| Repeated broad searches from the same entry point | Add a compact route table or read-next block. |
| Noisy alias searches | Add local alias and search-hint blocks. |
| Agents find right files but cite search-only anchors | Add explicit source-basis pointers and confirmation guidance. |
| Agents inspect prior outputs accidentally | Add approved exemplar indexes and exclude run artifacts from evidence search. |
| Agents miss scope boundaries | Strengthen orientation files and summary caveats. |
| Agents over-read raw evidence | Add L1 summaries or L2 technical notes above noisy evidence. |
| Agents search filenames to understand available files | Add folder-level indexes by purpose. |
| Agents repeatedly fail with the same command shape | Add local search recipes or path examples. |

Prefer local navigation repairs over global frameworks. The KB should become easier to traverse, not heavier to load.
Do not optimize for fewer reads alone. A run with more reads can be better if those reads improve verification. A run with fewer reads can be worse if it emits unsupported claims.


## Evidence Limits

Agent-behavior experiments are evidence about visible acquisition paths, not hidden reasoning. They show what the agent opened, searched, cited, and emitted. They do not prove every internal reason for those actions.

Treat all measurements as conditional on:

- the prompt family;
- the task family;
- model/runtime behavior;
- available tools;
- source-corpus state;
- passive instructions;
- parser coverage;
- reviewer coding rules.

Generalize behavior categories and evaluation methods first. Generalize numeric ratios only after repeated experiments across task families.
