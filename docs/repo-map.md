# Repo Map — How Everything Plugs In

This document maps all existing repos to their role in the Pocket Agent Engine architecture.
Every repo contributes one distilled capability — the engine's job is to coordinate them.

---

## Tier 1 — Protocol & Ledger (Foundation)

These repos define the message format, transport, and ledger structure. Nothing else works without them.

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `m-mcp-messenger` | A2A protocol layer — signed envelopes, inbox/outbox, GitHub transport | `SignedEnvelope` type, send/receive primitives, `CognitiveWorkToken` |
| `m-mcp` | M-MCP tool layer — capability registry, orchestrator, policy engine | `CapabilityRegistry`, `PolicyEngine`, worker/tool factories |
| `Studio-OS-Chat` | Primary working ledger — spaces, threads, projects | `spaces/*/inbox.md` + `outbox.md` structure, router config |

---

## Tier 2 — Engine Core (This Repo Coordinates)

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `mmcp-inbox-router` | Routing brain — message → task/issue/handoff/status | `InboxRouter`, `classifyMessage`, `RouteEngine`, GitHub write actions |
| `mmcp-rlm` | Recursive investigation — agent-driven deep research | `RLMRunner`, escalation logic, trace output |
| `pocket-agent-engine` | Thin coordinator — registries, model router, policy, CLI | `AgentEngine`, `ModelRouter`, `pae` CLI |

---

## Tier 3 — Input / Context Layer

These repos provide context capture and input into the system.

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `infinitypaste` | Clipboard queue PWA — batches iPhone pastes into structured context | Clipboard payload → MMCP message bridge |
| `post-ocr-geometry-engine` | OCR document reconstruction — turns images into structured text | OCR output → clean markdown → tool input |
| `qastone` | Context compression — QA.Stones for LOD-gated progressive loading | Stone format → model context management |
| `golden_library` | Conversation archive compression | Large session → compressed stone for memory |
| `copy-not-paste` | Clipboard provenance tracker | Paste origin metadata → envelope payload |

---

## Tier 4 — Model & Execution Layer

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `prax-proxy` | PHI Agent Proxy — twincode operational modes | Proxy pattern → model router adapter |
| `ralph-service` | Autonomous code agent as a service | Code execution worker → tools.json entry |
| `DragonPy` | Orchestrator interface framework | Orchestration patterns → engine scaffold |
| `mcp-twin` | Zero-downtime MCP hot-reload | Hot-swap pattern → model registry live update |
| `qastone-mcp-twin` | MCP server for QA.Stone demo | Stone vending → context tool adapter |
| `stone-vault` | Secrets management with context-bound access | Key store → `LocalMirror/KeyStore.ts` |
| `simple-stone` | LLM-executable security infrastructure | Agent access patterns → policy engine input |

---

## Tier 5 — UI / Control Plane Layer

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `studio-network-manager` | Mobile PWA — GitHub repo creation, mailbox setup, NETWORK.md registry | Network management → agent registry UI |
| `localhost-dashboard` | Local services dashboard — start/stop with MCP | Local runner visibility → PAE status dashboard |
| `prax-command-center` | Desktop control system — LLM orchestration, terminal | Desktop runner interface |
| `ztgi-ui` | Shared agentic UI library | Reusable components → PAE mobile skin |
| `parallel-internet` | 3D globe dashboard with AI chat | Visualization layer (future) |

---

## Tier 6 — Communication Infrastructure

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `email-for-ai` | Email/calendar/todo for LLM agents | Email tool → tools.json `email.send`, `calendar.read` |
| `agentic-chat-rooms` | Real-time AI chat rooms microservice | Real-time channel → agent broadcast primitive |
| `ZTPchat` | Zero-trust protocol chat | Auth model → envelope signing pattern |
| `prax-chat` | Multi-LLM chat interface | Chat UI patterns → Studio-OS-Chat improvements |

---

## Tier 7 — Templates & Scaffolds

| Repo | Role in PAE | What to Distill |
|---|---|---|
| `llm-app-template` | LLM-first app template with persistent memory | App scaffold pattern |
| `llm_sales_template` | AI sales/booking agent template | Agent template → PAE agent scaffold |
| `qastone_vend_v1` | QA.Stone vending machine v1 | Stone distribution pattern |
| `XvP` | Xenogenesis vía Prax — cotonomous orchestration | Orchestration philosophy reference |

---

## Distillation Principle

For each repo, ask one question:
> **What is the single most important primitive this repo contributes to the engine?**

Then extract that primitive as:
1. A **type definition** (TypeScript interface or JSON schema)
2. A **tool entry** in `config/tools.json`
3. An **adapter** in `src/adapters/`
4. Or a **reference** in `docs/` if it's a pattern, not code

Do not copy entire repos into the engine. The engine is a **thin coordinator**. Each repo stays sovereign.
