# Context Engineering for Enterprise Agents

Agents do not usually fail in large technical environments because the information is absent. They fail because the information is scattered, unevenly trustworthy, and expensive to find.

Before an agent can answer a hard question, it has to solve a context acquisition problem: identify the domain, learn the local terminology, avoid crossing the wrong boundary, distinguish intent from deployed reality, find the right summary, and know when only raw evidence is good enough. If that path is not designed, the agent spends its context window on discovery instead of reasoning.

This repository documents a knowledge-base architecture for that problem. It treats documentation, folder structure, catalogs, summaries, aggregates, and retained evidence as an interface for agents. The goal is not to store more material. The goal is to make the path from task intake to source-backed context shorter, more repeatable, and measurable.

## Core Model

The system is built bottom-up from evidence and read top-down by agents.

```text
raw source material
  -> aggregates and inventories
  -> technical notes
  -> topic summaries
  -> orientation layer

agent task
  -> orientation layer
  -> topic summary
  -> technical note
  -> aggregate or inventory
  -> source evidence, only when needed
```

This is a layered cache for context. Higher layers are compact and navigational. Lower layers are more detailed and closer to the source. The top of the tree helps an agent decide where to go; the bottom of the tree keeps the proof available.

Search is still useful for exact identifiers and broken paths. It is not the organizing model. The organizing model is explicit structure: each layer tells the agent what it can answer, what it cannot answer, and where to go next.

## Why This Matters

Enterprise-scale work has a different failure mode from small-project coding. The source estate may contain years of code, architecture notes, tickets, operational records, logs, configuration exports, monitoring data, generated reports, and local conventions. A human expert knows which of those sources matter for a given question. An agent starts cold.

A useful agent-facing KB has to preserve that expert routing behavior:

- which folder is the right entry point;
- which terms are aliases rather than separate concepts;
- which boundary controls interpretation;
- which source is evidence and which source is only intent;
- which summary is enough for a common question;
- which raw artifact proves a claim;
- which details should stay out of the main context until needed.

The design in this repository turns those decisions into durable structure.

## Repository Contents

Read the documents in this order:

| Document | Role |
|---|---|
| [`kb_principles.md`](kb_principles.md) | The design thesis: a KB as context acquisition infrastructure rather than a document archive. |
| [`classification_and_structure.md`](classification_and_structure.md) | The layer model, navigation funnel, bottom-up build path, top-down read path, and folder structure. |
| [`agent_orientation_documents.md`](agent_orientation_documents.md) | The entry-layer contract for README files, catalogs, and local agent instruction files. |
| [`technical_documentation_standard.md`](technical_documentation_standard.md) | The writing standard for preserving exact values, scope boundaries, source basis, and agent-usable technical knowledge. |
| [`evaluation_methodology.md`](evaluation_methodology.md) | The experiment design, trace-coding method, baseline comparison model, result analysis rules, and promotion gates for KB navigation changes. |

## What Is Included

This repository contains the public design layer only:

- the conceptual model;
- the layer definitions;
- the orientation contract;
- the documentation quality standard;
- the evaluation methodology for agent retrieval behavior.

It does not include a private implementation corpus, source evidence, logs, tickets, exports, run transcripts, or generated knowledge-base content from any specific environment.

## When To Use This Pattern

This pattern is useful when a repository or knowledge estate is too large for blind search to be reliable.

It fits environments where:

- multiple domains, environments, tenants, versions, or time windows must not be mixed;
- source evidence and interpreted documentation both matter;
- agents need to answer recurring questions, support investigations, or perform technical analysis;
- raw material must remain available for verification but should not be loaded by default;
- the same evidence needs to support both fast Q&A and deeper audit paths.

It is unnecessary for small projects where a single README and a few source files are enough.

## Design Principles

The main principles are:

- build durable knowledge from evidence upward;
- read through the KB from orientation downward;
- keep the top layers small;
- make boundaries explicit;
- preserve source provenance;
- separate summaries from proof;
- keep exact identifiers and source values intact;
- treat folder structure and document shape as part of the agent interface;
- improve the KB by measuring where agents waste context or miss evidence.

The intended result is a knowledge base that lets an agent know where it is, what to read next, when to stop, and how to verify claims when verification is required.
