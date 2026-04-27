# Glossary

## Core Terms

**Pocket Agent Engine (PAE)**
The thin coordinator at the center of the personal agentic stack. Holds the registries, routes model requests, enforces policies, and exposes the `pae` CLI.

**MMCP (Mobile MCP)**
The mobile-safe variant of MCP (Model Context Protocol). Adds local-first policy, mobile-safe capability contracts, signed envelopes, and an inbox/outbox ledger model. Defined in `m-mcp` and `m-mcp-messenger`.

**SignedEnvelope**
The atomic unit of agent-to-agent communication. Contains `from`, `to`, `payload`, `signature`, `threadId`, and optional `cognitiveWorkToken`. Defined in `m-mcp-messenger`.

**CognitiveWorkToken (CWT)**
Optional provenance proof attached to a message. Records which agent minted it, when, and which envelope it refers to. Used for audit trails.

**GitHub Ledger**
The use of GitHub markdown files as the durable, versioned state store for the engine. Agent inboxes, outboxes, threads, project boards, and routing receipts all live here.

**Capability Request**
The way agents request model compute. Instead of naming a model, agents say what they need (e.g. `"need": "deep-reasoning"`). The engine's `ModelRouter` maps this to the current best provider+model.

**Agent Address**
A permanent identifier for an agent in the format `{name}.mmcp` (e.g. `alice.mmcp`, `bob.mmcp`). Maps to a fixed inbox/outbox path in the GitHub ledger.

**Control Plane**
The iPhone. Sends commands, approves handoffs, reviews results. Does not run compute.

**Compute Layer**
GitHub Actions, local machine, and API providers. Runs the actual work.

**Inbox Router**
The `mmcp-inbox-router` — reads signed messages from agent inboxes, classifies their intent, and routes them to the right GitHub artifacts (issues, threads, status boards, handoff files).

**RLM (Recursive Language Model)**
The `mmcp-rlm` — an investigation engine that breaks down a complex task into sub-tasks, routes each to an appropriate agent/model, and aggregates results into a structured report.

**Routing Receipt**
A record written after each message is processed. Contains the message ID, what actions were taken, and their status. Prevents duplicate processing.

**Handoff**
A structured file written when one agent completes work and passes it to another. Lives in `projects/{repo}/handoffs.md`. Contains summary, thread link, and original message.

**QA.Stone**
A compressed, LOD-gated context artifact from the `qastone` ecosystem. Used to feed large contexts to models at controlled detail levels.

**LOD (Level of Detail)**
A progressive disclosure mechanism for context. A QA.Stone can be loaded at low LOD (summary only) or high LOD (full detail) depending on what the model needs.
