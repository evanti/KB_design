# Agent Orientation Documents

Agent orientation documents are the top layer of the knowledge base navigation funnel. They help an agent enter a folder, classify the task, understand local boundaries, and choose the next useful context without opening unnecessary files.

Use `kb_principles.md` for the context-engineering rationale. Use `classification_and_structure.md` for L0-L3 terminology and the bottom-up build, top-down read model. This document defines the practical role of the main L0 orientation artifacts: `README.md`, `catalog.json`, and local agent instruction files.

## Orientation Contract

An orientation artifact must reduce retrieval uncertainty.

It should help an agent answer:

- What is this folder or subtree for?
- What does it cover?
- What should it not be confused with?
- Where should reading start?
- Which lower-layer artifacts answer common questions?
- Where does retained evidence live?
- Which boundaries affect interpretation?

Orientation artifacts should not replace summaries, technical notes, aggregates, or source artifacts. They sit above those materials and help agents choose among them.

## Orientation Artifact Roles

| Artifact | Primary role | Expected use |
|---|---|---|
| `README.md` | Semantic entry surface | Explain local meaning, scope, boundaries, and first reading paths |
| `catalog.json` | Structured routing aid | Help agents or tools choose among local navigation targets |
| `AGENTS/CLAUDE.md` or local instruction file | Behavior surface | State local operating instructions when behavior differs from the parent context |

Most semantic folders need a `README.md`. Fewer folders need `catalog.json`. Local instruction files are only needed when the agent must change behavior inside that subtree.

## README.md

A `README.md` is the canonical semantic entry surface for a knowledge-base folder.

Its job is to make the folder locally intelligible before the agent loads summaries, technical notes, aggregates, evidence, or working material. A good README gives the agent enough orientation to decide whether this folder is the right context and where deeper reading should begin.

### When A README Is Needed

Create or maintain a README when a folder is a reusable entry point.

Common triggers:

- the folder is a recurring starting point for questions, investigations, or maintenance;
- the folder contains multiple local topics;
- the folder has boundaries that are easy to misuse;
- the folder bridges to another KB branch;
- the folder contains evidence that needs a local warning or posture statement;
- the folder can be read without its parent context;
- the folder's purpose is not obvious from its name alone.

A folder does not need a README merely because it exists. Narrow evidence leaves, generated output folders, caches, temporary work areas, and low-level structural folders can rely on parent context, manifests, inventories, or local naming when direct semantic entry is not expected.

### What A README Should Contain

A README should state local entry semantics, not a full technical account.

Useful content includes:

- folder purpose;
- folder boundary;
- nearby topics that should not be confused with this one;
- recommended first files or sections;
- relationship to topic summaries, technical notes, aggregates, catalogs, and evidence;
- evidence posture when raw artifacts are present or important;
- environment, tenant, host, source, date, or database boundaries when they affect safe use;
- cross-branch routing only when it prevents likely wrong navigation.

The README should be stable. It should not require updates for ordinary file churn.

### What A README Should Not Become

A README must stay local, compact, and entry-oriented.

Do not use it as:

- a recursive file inventory;
- a clone of `catalog.json`;
- a technical summary that belongs in L1;
- an interpreted analysis that belongs in L2;
- a raw evidence container;
- an investigation diary;
- a scratch log;
- a maintenance ledger;
- a runtime prompt or tool procedure;
- a place for secrets, credentials, tokens, customer data, or production-sensitive payloads.

Small local maps are useful when they clarify folder meaning. Large file lists, command output, SQL results, logs, metric extracts, screenshots, generated counts, and detailed inventories belong in lower funnel positions.

### README Writing Standard

Write the README after understanding the folder as a whole.

Do not start by listing filenames. First determine why the folder exists, what knowledge or work it represents, and which next surface an agent should open. The README should summarize the folder's role, not the directory tree.

For a policy or design folder, describe the body of governance it contains and the best starting documents. For a technical knowledge folder, describe the local domain, boundaries, evidence posture, and first-pass route. For a research or working folder that is expected to remain navigable, describe the question, source family, and intended result rather than transient status.

Use direct language. Preserve exact environment, tenant, source, and time boundaries where they affect routing. Prefer short paragraphs and small tables over long prose. Link only to the few surfaces that shape safe entry.

### Updating A README

Update a README when the folder's entry contract changes.

Examples:

- purpose changes;
- scope changes;
- the first useful reading surface changes;
- a new child topic becomes a recurring entry point;
- evidence posture changes;
- cross-branch routing changes;
- the folder becomes stable enough to serve as a semantic node.

Do not update a README only because files were added, removed, renamed, or regenerated. File churn belongs in catalogs, manifests, inventories, evidence registries, or lower-level documents when it matters.

## catalog.json

A `catalog.json` is an optional structured orientation aid.

Its purpose is to help an agent or simple tooling choose among local navigation targets when a folder has several plausible next paths. It is not a full inventory, evidence manifest, or technical summary.

Each knowledge base may need its own catalog shape. This policy does not prescribe fields, schema, nesting rules, generation procedure, or validation mechanics. The expected behavior is higher level:

- a catalog helps route, not explain;
- it points to useful local destinations;
- it stays close to the folder it describes;
- it avoids recursive file listing;
- it does not carry raw evidence payloads;
- it does not replace the README;
- it does not define technical truth.

A folder can have a README without a catalog. A catalog should exist only when structured routing makes agent navigation faster or safer than prose alone.

When both are present, the README explains the local semantics and the catalog provides structured routing choices. The README should not duplicate catalog entries one by one, and the catalog should not contain the narrative explanation that belongs in the README.

## Local Agent Instructions

Local agent instruction files are behavior surfaces, not topic summaries.

Use a local `AGENTS.md` or equivalent instruction file only when agents must follow behavior that differs from the parent context. Examples include local tool restrictions, evidence-handling rules, required entry paths, naming conventions, or task-specific routing constraints.

Do not use local agent instructions to store ordinary technical findings, folder descriptions, inventories, or evidence interpretation. Those belong in summaries, technical notes, aggregates, evidence registries, or README orientation depending on their role.

## How The Artifacts Work Together

The orientation set should be small and coordinated.

The normal relationship is:

1. the agent enters a folder through `README.md`;
2. the README states local meaning, boundaries, and first reading paths;
3. `catalog.json`, when present, gives structured routing among local choices;
4. local agent instructions, when present, define behavior constraints;
5. L1 summaries, L2 notes, aggregates, and L3 evidence carry the technical substance.

This keeps orientation thin. The agent should leave the orientation layer with a clear next step, not with the entire subtree loaded into context.

## Link And Reference Behavior

Orientation links should follow the top-down read path.

README files may point to:

- child README files;
- topic summaries;
- technical notes;
- aggregate indexes;
- catalogs;
- evidence registries or selected evidence paths when proof routing matters.

Orientation links should not make lower-layer documents depend on the README for meaning. Summaries, technical notes, aggregates, and evidence must remain interpretable through their own source basis and layer role.

Do not route normal agent reading through `work/`. If a work artifact becomes durable knowledge or retained proof, promote it into the appropriate funnel position.

## Quality Check

An orientation set is acceptable when an agent can enter the folder and answer:

- whether the folder is relevant to the task;
- which boundary controls interpretation;
- which file or artifact to open first;
- whether a catalog exists and why;
- whether evidence exists and when to open it;
- where technical substance begins.

The orientation set is too heavy when it duplicates summaries, catalogs, evidence manifests, or technical notes. It is too weak when agents must search broadly, open raw evidence, or inspect many filenames before they know how to proceed.
