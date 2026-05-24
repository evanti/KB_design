# Technical Documentation Standard

Agent-facing technical documents in the knowledge base should be written and reviewed for agent use.

Use `kb_principles.md` for the context-engineering rationale and source-of-truth model. Use `classification_and_structure.md` for L0-L3 terminology, funnel position, and artifact placement. Design rationale and artifact placement belong in those documents. The rules below make summaries, technical notes, inventories, mappings, comparisons, and playbooks usable by agents.

Raw evidence stays verbatim. Rewrite only authored explanation, interpretation, headings, tables, captions, conclusions, and instructions.

## Core Standard

Every sentence should help an agent route, answer, verify, compare, execute, or preserve a necessary caveat.

Keep a sentence when it contributes one of these:

- exact fact, identifier, value, object, path, metric, date, tenant, environment, host, process, table, file, or source;
- scope boundary;
- source basis or evidence limit;
- relationship, dependency, sequence, ownership boundary, comparison, or cause/effect claim;
- decision rule, validation check, operating rule, or executable step;
- evidence-backed finding or technical conclusion.

Delete or rewrite sentences that only add emphasis, ceremony, document self-description, marketing language, generic background, or process narration.

## Fit The Funnel Position

Choose the artifact position through `classification_and_structure.md` before applying this writing standard.

Writing expectations then follow the artifact's job:

| Artifact position | Writing expectation |
|---|---|
| L0 orientation | Route quickly. State boundaries and next surfaces. Do not absorb technical detail from lower layers. |
| L1 summary | Provide compact first-pass context, key caveats, and read-next guidance. Keep detail low enough to load with other summaries. |
| L2 technical note | Preserve interpreted depth with source basis, scope, findings, caveats, and reusable technical detail. |
| L2 aggregate or inventory | Make rows, columns, keys, and source boundaries explicit enough for filtering, comparison, and lookup. |
| L3 evidence | Keep source material unchanged except for required wrapping metadata, captions, or manifests. |

A document that mixes roles should be split or locally reorganized. Do not make a summary behave like a raw dump. Do not make a technical note carry broad orientation. Do not make evidence responsible for explaining conclusions.

## Source Basis

Evidence-backed claims need enough source basis for a future agent to verify, refresh, or safely interpret them.

Use the narrowest sufficient source basis:

- named source set;
- section-local evidence path;
- source-basis table;
- manifest or registry;
- query/export name and collection window;
- tool or source system plus environment, tenant, and date scope;
- claim-local caveat when the evidence is partial.

Do not include source-handling detail that does not change interpretation. Collection mechanics, attachment counts, screenshot mechanics, raw path lists, or export procedure notes belong only when they affect trust, refresh, routing, or reproducibility.

## Hard Evidence And Intent

Technical documentation can describe intent, but operational claims must distinguish intent from deployed reality.

Use hard evidence for claims about actual state:

- source code;
- deployed configuration;
- environment exports;
- logs and runtime traces;
- infrastructure settings;
- filesystem paths;
- database metadata and query outputs;
- fresh operational artifacts.

Functional and architectural documents may provide vocabulary, planned behavior, ownership, and design rationale. They do not override deployed evidence for current-state, incident, runtime, or diagnostic claims.

## Scope Boundaries

State scope where a claim changes by boundary.

Important boundaries include:

- environment;
- tenant;
- host or service;
- database container, schema, or query scope;
- source system;
- collection date or run window;
- artifact family;
- version or deployment slice;
- production versus non-production evidence.

Do not silently merge tenants, environments, source types, CDB/PDB scope, time windows, units, or metric names. If reviewed sources do not establish a value, state `unknown in reviewed sources` or name the evidence gap.

## Exact Values

Preserve exact source values unless the task explicitly requires normalization.

Do not silently rewrite:

- environment names;
- tenant labels;
- hostnames and IP addresses;
- file paths;
- schema, table, index, partition, and object names;
- SQL IDs and process identifiers;
- metric names, labels, units, and time zones;
- dates, run windows, and snapshot windows;
- account, product, workflow, job, report, page, and ticket identifiers;
- workbook, dashboard, export, attachment, and artifact names.

When normalization is useful, keep the source value visible or document the mapping.


## Structure

Use the fastest structure that preserves meaning.

Prefer tables for:

- mappings;
- inventories;
- comparisons;
- source lists;
- environment and tenant boundaries;
- ownership boundaries;
- decision matrices;
- routing or read-next guidance.

Prefer numbered steps when order matters. Prefer bullets when order does not matter. Prefer prose when a table would obscure a dependency, sequence, or caveat.

Keep one primary claim per sentence, bullet, or table row. Put searchable identifiers in headings, table keys, and bullets when exact retrieval matters.

## Final Form

Agent-facing technical documents should read as final technical material.

State the applicable fact, rule, finding, definition, architecture, or decision directly. Do not preserve the editing path that produced it unless the document is intentionally historical, methodological, or audit-oriented.

Remove or locally reword:

- prior-draft references;
- correction history;
- prompt-following language;
- previous-agent notes;
- provisional conclusions that have been resolved;
- abandoned interpretations;
- superseded rules;
- self-referential commentary about document generation;
- hedging caused only by staged drafting.

Preserve genuine technical uncertainty, assumptions, evidence limits, dates, audit trails, methodology, and intentional revision history.

## Tone

Use neutral maintainer and operator language.

Prefer direct claims, active voice when ownership matters, stable present tense for durable facts, and dated past tense for snapshots.

Avoid:

- marketing language;
- document self-praise;
- drama or reassurance;
- rhetorical contrast;
- generic essay framing;
- anthropomorphism;
- value adjectives without a concrete consequence;
- process narration unless the process itself is evidence.

Replace weak prose with concrete content: counts, source sets, exact identifiers, boundaries, consequences, evidence, or decision rules.

## Layer-Specific Writing Checks

### L1 Summary

An L1 summary should answer common first-pass questions without forcing deeper retrieval.

Include:

- stable facts needed early;
- scope boundaries that affect routing;
- high-impact caveats;
- compact source basis or source priority;
- read-next guidance.

Exclude:

- raw evidence sprawl;
- exhaustive inventories;
- detailed derivations;
- long historical cleanup notes;
- L2 findings that only narrow tasks need.

### L2 Technical Note

An L2 technical note should answer a defined technical question class without requiring raw-source interpretation.

Include:

- source-backed findings;
- scope and evidence basis;
- mappings, inventories, comparisons, or procedures when needed;
- caveats that change interpretation;
- refresh or verification guidance when useful.

Exclude:

- unprocessed logs and exports;
- unsupported synthesis;
- generic instructions to read raw evidence;
- source-audit narrative that does not change a finding;
- obsolete-source detail in active documents unless omission would cause a likely wrong claim.

### Aggregates And Inventories

Aggregates and inventories should be readable by both agents and simple tooling.

Use stable column names, explicit units, explicit scope fields, and exact source identifiers. Keep environment, tenant, date, source system, and database scope as separate fields when they affect interpretation.

Do not compress source-specific distinctions into a convenient label if the distinction matters downstream.

## Review Checklist

Before promoting or finalizing an authored technical document, check it against this list.

| Check | Expected condition |
|---|---|
| Agent value | Each section helps route, answer, verify, compare, execute, or preserve a necessary caveat. |
| Funnel fit | The document's writing matches its L0/L1/L2/L3 role from `classification_and_structure.md`. |
| Source basis | Evidence-backed claims include enough provenance for verification or refresh. |
| Source priority | Claims about actual state rely on hard evidence when available. |
| Scope | Boundaries are explicit where claims change by environment, tenant, host, source, database scope, or time window. |
| Exactness | Source identifiers, values, names, units, and dates are preserved. |
| No silent merge | Tenants, environments, source types, CDB/PDB scope, units, time zones, and metric names are not collapsed silently. |
| Evidence limits | Partial, stale, conflicting, or one-time evidence is labeled where it affects use. |
| Structure | Tables, bullets, steps, and prose are chosen by readability and task fit. |
| Searchability | Important identifiers appear in headings, table keys, bullets, or source-basis fields. |
| Final form | Drafting residue, prompt language, correction history, and obsolete intermediate conclusions are removed. |
| Tone | The document states facts, rules, limits, and actions without persuasion, drama, praise, or process narration. |

The acceptable result is not maximum detail. The acceptable result is a document that gives an agent enough reliable context to act without spending unnecessary tokens or tool calls.
