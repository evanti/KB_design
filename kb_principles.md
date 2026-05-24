# Knowledge Base Principles

It defines the KB as a context engineering tool for agentic work in an enterprise system environment.

The KB is not primarily a document archive. It is an agent-facing retrieval and navigation system built to reduce the cost of acquiring the right context. Its structure, summaries, catalogs, evidence stores, and source references exist to help agents understand where they are, decide what to read next, and stop before opening material that the task does not require.

Use this document as the design-intent source when writing or revising specific KB policy documents.

## Primary Goal

The KB is optimized for agentic knowledge acquisition in a large enterprise context.

Its primary goals are:

- improve agent navigation through a complex evidence estate;
- reduce context cost by lowering token use;
- reduce elapsed time by lowering unnecessary tool calls and file reads;
- expose a navigable path to available knowledge without requiring the agent to search blindly;
- preserve evidence boundaries so agents know when a summary is enough and when raw proof is required.

The successful outcome is not a larger documentation set. The successful outcome is a shorter, more reliable path from task intake to sufficient context.

## Agent-Centered Design

The KB is designed around how agents actually find and consume context.

Documents, folders, catalogs, and evidence manifests are treated as agent interface elements. They should answer practical retrieval questions:

- What topic, environment, tenant, date range, or source family is this about?
- What should an agent read first?
- What can be answered at this layer?
- What requires a deeper source?
- Which exact file, export, log, query result, config, source path, or database object proves the claim?
- What is out of scope for this artifact?

Human-readable prose is useful only when it helps an agent route, answer, verify, compare, or execute. The KB should avoid decorative structure, generic background, marketing language, and broad restatement. Every navigation surface should reduce ambiguity or reduce context load.

## Source Of Truth

Documentation captures intent. The running system is what actually exists.

Functional and architectural documents are useful for understanding planned behavior, ownership, terminology, and design rationale. They are not sufficient for diagnosing or fixing real problems when deployed reality is available.

For operational and diagnostic work, the KB treats hard evidence as primary:

- source code;
- deployed configuration files;
- environment exports;
- logs and runtime traces;
- infrastructure settings;
- filesystem paths and directory contents;
- database metadata and query outputs;
- fresh operational artifacts from the relevant environment.

A config file deployed in an environment is stronger evidence than a document describing what should be in that config. A current export is stronger evidence than an old diagram for current state. A dated log proves events inside its window; it does not prove durable behavior outside that window.

This priority does not make documentation useless. Documentation remains valuable as background, vocabulary, intent, and a starting hypothesis. The KB must distinguish those roles from proof of actual state.

## Layered Context Model

The KB uses a top-down tree for navigation.

Agents enter through a thin orientation layer that gives them basic terminology, domain boundaries, environment and tenant rules, and the next useful places to go. From there, the tree descends into increasingly specific summaries, technical notes, source aggregations, configuration snapshots, logs, and source anchors.

Each layer should answer the common questions appropriate to that layer:

| Layer role | Purpose | Expected agent behavior |
|---|---|---|
| Orientation | Establish basic scope, terminology, routing, and guardrails | Read quickly, classify the task, choose the next surface |
| Summary | Provide compact first-pass facts and read-next guidance | Answer common questions without opening raw evidence |
| Technical note | Preserve interpreted detail, mappings, caveats, and source basis | Resolve a specific question class or prepare targeted verification |
| Evidence | Preserve proof, extraction material, and exact source anchors | Open only when proof, refresh, audit, extraction, or reconstruction is needed |

This is a layered cache for context. Higher layers prevent the agent from fetching more data than it needs. Lower layers remain available when the task requires proof or detail.

The layer model is not a claim hierarchy where higher layers are always more correct. Higher layers are more compact. Lower layers are closer to the source. A good KB makes that tradeoff explicit.

## Navigation Rules

Agent-facing navigation should be explicit, local, and bounded.

The preferred retrieval path is:

1. classify the task by domain, environment, tenant, time scope, and artifact anchor;
2. enter through the nearest useful orientation or summary surface;
3. use catalogs, source-basis tables, and read-next guidance to choose the next file;
4. open technical notes only when the summary is not enough;
5. open raw evidence only when the task requires proof, extraction, audit, refresh, or reconstruction.

Search remains useful for exact identifiers, broken links, stale navigation, and rare terms. It is not the organizing model. The organizing model is explicit structure that tells an agent where to go and why.

Catalogs and README files should route. They should not become broad essays or duplicate the technical content they point to. Summaries should answer first-pass questions. Technical notes should preserve interpreted depth. Evidence should preserve proof.

## Measured Agent Behavior

The KB design should be informed by observed agent behavior. Agent transcripts are a source of design feedback. They show which paths agents choose, where they over-read, where they search too broadly, where they miss source boundaries, and where a missing local summary causes unnecessary tool calls.

Useful measurements include:

- files opened before the agent reaches sufficient context;
- tool calls used for discovery and verification;
- tokens spent on startup context, repeated searches, and raw evidence;
- wrong turns caused by ambiguous folder names, stale links, or missing source-basis statements;
- before-and-after comparison of the agent's knowledge acquisition path after a KB change.
- hallucinated behaviour

The KB should improve through this loop: observe agent retrieval behavior, identify avoidable context cost, adjust navigation or summaries, and compare the next agent path against the previous one.

## Delegation Boundaries

Layer boundaries can also work as handoff points in an agent graph.

The main agent should usually operate in the upper layers: orientation files, summaries, technical notes, catalogs, and source-basis tables. When a task requires a noisy raw source set, the main agent can delegate that lower-layer pass to a background agent or specialist tool. The subagent spends its own context window on logs, exports, code, or source trees and returns a distilled answer with provenance.

This keeps the main agent's context focused on the task while still allowing deep evidence work. The same structure that helps a single agent navigate the filesystem can also help multiple agents divide work safely.

Delegation is optional. A narrow task can be handled by one agent end to end. The policy goal is to make delegation possible without making it mandatory.

## Build Direction

The KB presents a top-down navigation tree, but the reliable build direction is bottom-up.

Start from source-of-truth artifacts. Normalize them, group related evidence, extract durable facts, record source boundaries, and produce technical notes. Roll those notes into summaries, maps, catalogs, and orientation surfaces.

Docs are the output of evidence processing, not the input. When the KB is built correctly:

- raw artifacts remain available where proof is needed;
- technical notes state interpreted findings with evidence boundaries;
- summaries carry only durable, high-value context and read-next guidance;
- orientation surfaces route agents without absorbing the whole corpus;
- exact placement, link, catalog, and writing rules remain defined in their own policy documents.

This bottom-up discipline prevents the KB from becoming a set of planned-system descriptions disconnected from deployed reality.

## Design Rules

These rules follow from the principles above.

### Keep Context Bounded

Agents should load the smallest set of files that can answer the task safely. The KB should make the next useful context obvious and make unnecessary depth avoidable.

### Prefer Hard Evidence For Actual State

Use deployed configs, source code, logs, exports, database metadata, and fresh operational artifacts as primary evidence for current or incident-specific questions. Use design documentation as intent and background unless the task is explicitly about design intent.

### Separate Roles By Layer

Orientation, summaries, technical notes, and evidence have different jobs. Do not make raw evidence responsible for navigation. Do not make catalogs carry technical interpretation. Do not make summaries behave like evidence dumps.

### Preserve Source Boundaries

State environment, tenant, time window, source family, and evidence limits when they affect interpretation. Do not merge tenants, environments, CDB/PDB scope, old snapshots, or source types silently.

### Make Navigation Local

Once the task scope is known, prefer the nearest useful README, catalog, summary, or technical note over broad root-level reading. Local routing reduces repeated global searches.

### Measure Retrieval Cost

Treat agent transcript analysis as part of KB maintenance. If agents repeatedly over-read, miss a source, or search around a missing route, update the navigation surface or summary that should have prevented the detour.

### Build Summaries From Evidence

Promote stable findings upward from source material. Do not let planned documentation or old summaries override newer source-of-truth artifacts without an explicit reason and date scope.
