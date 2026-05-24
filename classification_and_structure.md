# Classification And Structure

Classification and structure define the practical shape of the knowledge base navigation funnel.

The KB is built bottom-up from source artifacts and read top-down by agents. The two directions serve different purposes:

- bottom-up build creates trustworthy context from hard evidence;
- top-down navigation lets an agent acquire only the context needed for the current task.

The structure is a reverse funnel. The broad base contains source artifacts. Above it are aggregated data, technical notes, topic summaries, and a thin orientation layer. The upper layers are smaller because they exist to save context, not to replace the source base.

## Layer Terminology

The KB uses four layer names as stable shorthand.

| Layer | Name | Funnel position | Main role |
|---|---|---|---|
| L0 | Orientation | Top | Entry, routing, task classification, and local agent behavior |
| L1 | Summary | Upper | First-pass technical context, key facts, caveats, and read-next guidance |
| L2 | Technical and synthetic | Middle | Interpreted findings, mappings, inventories, comparisons, playbooks, and reusable aggregates |
| L3 | Evidence | Base | Retained source artifacts and proof material |

The funnel has more visible bands than the layer model because aggregated data sits between raw evidence and interpreted documents. Use L0-L3 to describe classification. Use the funnel to describe how context is built from evidence upward and read by agents from orientation downward.

## Navigation Funnel

The funnel has five practical bands.

| Funnel band | Main role | Typical artifacts | Agent use |
|---|---|---|---|
| Orientation | L0 entry and routing | `AGENTS.md`, `README.md`, routing notes, domain entry maps | Classify the request, establish boundaries, choose the next surface |
| Topic summaries | L1 first-pass context | summaries, compact maps, key caveats, read-next tables | Answer common questions and avoid deeper reads when possible |
| Technical notes and documents | L2 interpreted depth | findings, architecture notes, inventories, comparisons, playbooks, source-basis tables | Resolve defined technical questions without reinterpreting raw artifacts |
| Aggregated data | L2/L3 bridge | normalized CSV/TSV tables, extracted inventories, grouped exports, generated manifests | Support analysis, comparison, and technical notes with machine-readable evidence views |
| Source artifacts | L3 source of truth | deployed configs, logs, exports, database metadata, source code, filesystem listings, tickets, attachments, screenshots | Verify, extract, audit, refresh, or reconstruct claims |

Approximate file counts are not classification criteria. The governing shape is many raw artifacts at the base, fewer aggregates and notes above them, fewer summaries above that, and a very small orientation layer at the top.

## Build Bottom-Up

Source artifacts are the primary evidence for actual state. They include deployed configuration, source code, database metadata, environment exports, logs, infrastructure settings, filesystem paths, and fresh operational artifacts. Functional and architectural documentation are not considered source of truths – they can explain architect's intent, but for agents to perform practical tasks they need to have reliable information about reality, not intent.

The build path is:

1. collect or identify source artifacts;
2. preserve source boundaries such as environment, tenant, host, database scope, source system, and collection window;
3. normalize or group source artifacts when repeated comparison or lookup is needed;
4. create aggregated data from the normalized source set;
5. derive technical notes from the source artifacts and aggregates;
6. roll stable technical conclusions into topic summaries;
7. create or update orientation surfaces so future agents can enter at the right point.

Docs are the output of this process. They are not the starting authority unless the task is explicitly about design intent or documented requirements.

## Read Top-Down

Agents read in the opposite direction for most analysis and authoring tasks.

The top-down path is:

1. start at orientation to classify the request;
2. open the nearest topic summary for first-pass context;
3. open technical notes when the summary is not enough;
4. inspect aggregated data when the task needs structured detail or comparison;
5. open source artifacts only when proof, extraction, audit, refresh, or reconstruction is required.

This path keeps the main agent's context bounded. The agent must not start from raw artifacts unless the request is extraction-only, the target artifact is already known, or the upper layers are missing or suspect.

## Source Artifacts

Source artifacts are the base of the funnel and the strongest evidence for deployed reality.

Use source artifacts for:

- actual environment state;
- incident or run-window reconstruction;
- exact values, identifiers, paths, timestamps, and object names;
- verification of claims made in summaries or technical notes;
- refresh when a higher-layer document may be stale.

Examples include:

- source code;
- deployed configuration files;
- command output;
- database metadata exports;
- Database query results;
- logs and runtime traces;
- Grafana or monitoring exports;
- filesystem listings;
- scheduler, service, and infrastructure settings;
- ticket or Confluence exports when they are the source being analyzed.

Source artifacts should retain their provenance. A future agent should be able to tell what source system produced the artifact, when it was collected, which environment and tenant it describes, and what it can or cannot prove.

## Aggregated Data

Aggregated data is the first transformation above raw source artifacts.

Its job is to make repeated source facts usable without forcing every agent to reread the raw material. Aggregates are useful when raw artifacts are numerous, noisy, repetitive, or hard to compare directly.

Use aggregated data for:

- inventories extracted from many source files;
- normalized views of command output;
- grouped log facts;
- merged source indexes;
- path, host, service, table, or config registries;
- CSV/TSV tables that support sorting, filtering, and comparison;
- evidence manifests that connect source artifacts to higher-level findings.


## Technical Notes And Documents

Technical notes are interpreted artifacts. They convert source material and aggregates into reusable technical documentation.

Use technical notes for:

- explaining how a subsystem works in a defined scope;
- recording evidence-backed findings;
- mapping systems, hosts, services, schemas, jobs, files, or flows;
- comparing environments, tenants, versions, or run windows;
- documenting caveats and evidence limits;
- preserving decision rules or operational playbooks;
- linking claims to their source basis.

A technical note should let an agent answer a defined class of questions without reinterpreting raw source material. It should still expose enough provenance for verification.

Use Technical documentation standard document as a reference for technical note requirements.

## Topic Summaries

Topic summaries are compact first-pass context.

Use topic summaries for:

- stable facts that many tasks need early;
- terminology and domain boundaries;
- environment and tenant distinctions that prevent wrong routing;
- short architecture or runtime maps;
- high-impact caveats;
- read-next guidance into technical notes, aggregates, or source artifacts.

A topic summary is not a shortened technical note. It is a routing and first-answer surface. It should answer the common questions at that level and stop before it absorbs details that only some tasks need.

When a summary grows too large, move lower-frequency detail into technical notes or aggregated data and keep the summary focused on first-pass context.

## Orientation Layer

The orientation layer is the narrowest part of the funnel.

It helps agents classify a request before they choose a deeper path. Orientation material should establish:

- the main domains and terminology;
- environment and tenant rules;
- source-of-truth priorities;
- where to start for common task types;
- which folders or summaries own major topics;
- any local agent behavior that prevents wrong evidence use.

Orientation should be thin. It should route to summaries and technical notes instead of restating them. 

## Classification As Funnel Position

Classification answers one practical question: where does this artifact sit in the funnel?

| Question | If yes, classify toward |
|---|---|
| Is this hard source material from a system, tool, export, source page, or runtime observation? | Source artifact |
| Is this a normalized or grouped view derived from source artifacts? | Aggregated data |
| Does this interpret evidence into findings, mappings, explanations, comparisons, or playbooks? | Technical note |
| Does this provide compact first-pass facts and routing for a topic? | Topic summary |
| Does this tell agents where to enter, how to classify a request, or which path to take? | Orientation |

Classification is based on purpose and consumption path, not file extension. A Markdown file can be a source artifact if it is an exported ticket or retained source excerpt. A CSV can be aggregated data if it is synthesized from multiple artifacts. A CSV can also be a source artifact if it is the original export being preserved.

## Folder Structure

Folder structure should make funnel position visible.

The normal pattern is:

```text
topic/
  README.md
  topic_summary.md
  technical_notes*.md
  aggregated_data/
  evidence/
```

This is a pattern, not a mandatory template. Use only the parts the topic needs.

The structural intent is:

- orientation and summaries sit where agents enter;
- technical notes sit close to the topic they explain;
- aggregated data sits where agents can find reusable structured views;
- source artifacts sit under `evidence/`;
- drafts, temporary outputs, scripts, and process notes sit under `work/` until promoted.

Do not mix raw evidence, temporary work, and canonical knowledge in one ordinary directory. Agents should be able to list a folder and understand what is safe to read as context.


## Link Direction

Links should follow the way agents read.

Orientation points to summaries and major topic entry points. Summaries point to technical notes, aggregates, and selected source artifacts. Technical notes point to aggregates and source artifacts that support their findings. Aggregated data points to source artifacts or manifests when that helps verification.

Source artifacts should not be responsible for explaining the conclusions built from them. Reverse discovery belongs in summaries, technical notes, evidence registries, manifests, or catalogs.

This rule keeps the source base clean. Evidence proves claims; higher layers explain why the evidence matters.

## Agent Retrieval Behavior

The structure should reduce retrieval cost.

For a normal analysis or authoring task, the agent path should become shorter over time:

- fewer broad searches;
- fewer repeated file reads;
- fewer raw artifacts opened before a sufficient summary is found;
- fewer mistaken jumps across tenant, environment, or source boundaries;
- faster transition from task intake to the first reliable answer.

When transcripts show that agents repeatedly search around a missing route, over-read a noisy evidence folder, or open technical notes before finding a summary, the funnel needs adjustment. The fix may be a better summary, a clearer orientation entry, a new aggregate, or a technical note split.

## Delegation In The Funnel

The funnel optionally defines handoff points for agent's delegation.

A main agent can stay near the top of the funnel while a subagent works lower in the source base. The main agent keeps orientation, summaries, and the active task in context. The subagent reads noisy evidence, source code, logs, exports, or aggregates and returns a distilled answer with provenance.

This pattern is useful when the source base is large or noisy. It is not mandatory for narrow tasks. The structure should support both single-agent traversal and delegated evidence work.

## Practical Build Rules

Use these rules when maintaining the funnel:

- start from source artifacts when creating new durable knowledge;
- preserve environment, tenant, host, database, source system, and collection-window boundaries;
- aggregate repeated source facts before writing broad technical conclusions;
- write technical notes from evidence and aggregates, not from memory;
- roll only stable, frequently needed conclusions into summaries;
- keep orientation small and focused on routing;
- move stale or low-frequency detail downward instead of expanding the top layers;
- keep source artifacts available for verification when they support durable claims.

The structure is working when the KB can be built from evidence upward and read by agents from orientation downward without losing provenance, scope, or trust.
