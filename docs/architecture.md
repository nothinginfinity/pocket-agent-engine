# Pocket Agent Engine — Full Architecture

## The Five Layers

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 5 — MOBILE UI / CONTROL PLANE                   │
│  iPhone • Perplexity Spaces • GitHub App • Shortcuts    │
│  The human sends commands, reviews results, approves    │
│  handoffs. Nothing runs on the phone itself.            │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│  LAYER 4 — PERSONAL AGENT DEVELOPMENT KIT              │
│  Repos: Studio-OS-Chat, G-Force CLI                     │
│  • Agent templates (MMCP schemas)                       │
│  • Prompt libraries                                     │
│  • Repo scaffolds                                       │
│  • Shortcut trigger buttons                             │
│  Equivalent: Google Agent Development Kit               │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│  LAYER 3 — M-MCP TOOL LAYER                            │
│  Repos: m-mcp, m-mcp-messenger                          │
│  • Mobile-safe tool contracts                           │
│  • Local-first capability registry                      │
│  • Signed ContextEnvelope protocol                      │
│  • Worker + Tool factory helpers                        │
│  • Policy layer (local-first, ambiguity escalation)     │
│  • OCR geometry adapter (InfinityPaste bridge)          │
│  • Remote cleanup tool adapter                          │
│  Equivalent: Anthropic MCP                              │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│  LAYER 2 — POCKET AGENT ENGINE  ← THIS REPO            │
│  • Agent registry (agents.json)                         │
│  • Model registry + capability routing (models.json)    │
│  • Tool registry (tools.json)                           │
│  • Policy engine (policies.json)                        │
│  • Run scheduler                                        │
│  • mmcp-inbox-router (message → workflow automation)    │
│  • mmcp-rlm (recursive language model investigation)    │
│  • GitHub ledger reader/writer                          │
│  • Local mirror + key store                             │
│  • pae CLI                                              │
│  Equivalent: Google Vertex AI Agent Engine              │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│  LAYER 1 — MMCP AGENT2AGENT LEDGER                     │
│  Repos: m-mcp-messenger, Studio-OS-Chat spaces/         │
│  • Signed inbox/outbox messages over GitHub             │
│  • Permanent agent addresses                            │
│  • Store-and-forward delivery                           │
│  • CognitiveWorkToken provenance                        │
│  • GitHub as transport + durable state                  │
│  Equivalent: Google Agent2Agent (A2A) Protocol          │
└─────────────────────────────────────────────────────────┘
```

---

## Key Architectural Decisions

### 1. GitHub as Cognitive Ledger
Every agent has a permanent inbox (`spaces/{agent}/inbox.md`) and outbox (`spaces/{agent}/outbox.md`) stored in GitHub. This gives the system:
- **Persistence** without a database
- **Versioning** — every message append is immutable history
- **Agent isolation** — each agent reads only its own inbox (no shared memory)
- **Mobile-native** — the GitHub API works perfectly from iPhone

### 2. Signed Envelopes as the Message Primitive
All agent-to-agent messages use the `SignedEnvelope` format from `m-mcp-messenger`. The envelope carries:
- `from` / `to` — permanent agent addresses
- `payload` — content, contentType, subject
- `signature` — proof of origin
- `threadId` — conversation continuity
- `cognitiveWorkToken` — optional provenance proof

### 3. Model Routing by Capability, Not By Name
Agents never hardcode a model. They request a **capability**:
```json
{ "need": "cheap-classifier" }      → groq/llama-3.1-8b-instant
{ "need": "deep-reasoning" }        → openai/gpt-5.5-thinking
{ "need": "code-implementation" }   → anthropic/claude-sonnet
{ "need": "web-research" }          → perplexity/sonar
{ "need": "final-review" }          → anthropic/claude-opus
```
The engine chooses the provider and model. This makes the system model-agnostic and upgradeable without changing agent logic.

### 4. Phone as Signed Command Origin
The iPhone doesn't run servers, REPLs, or vector databases. It:
- Sends signed MMCP messages (via Perplexity Spaces, GitHub app, Shortcuts)
- Approves agent handoffs
- Reviews project status boards
- Triggers GitHub Actions workflows
- Manages the agent/model/tool registries

### 5. GitHub Actions as the Automation Layer
When a message lands in an inbox, GitHub Actions can trigger `mmcp-inbox-router` automatically. This means the human doesn't need to manually run the router — messages self-route.

---

## Data Flow: A Task End-to-End

```
1. Human (iPhone)
   └─ Types task in Perplexity Space or sends via Shortcuts
   └─ Message appended to spaces/studio-os-chat/outbox.md

2. GitHub Actions trigger
   └─ mmcp-inbox-router sees new message in outbox
   └─ Classifies intent → "task"
   └─ Creates GitHub Issue with mmcp/task labels
   └─ Routes to target agent inbox (e.g. spaces/bob.mmcp/inbox.md)
   └─ Appends routing receipt

3. Agent (Bob / Codex / Claude)
   └─ Reads inbox message
   └─ Looks up capability need → model router selects provider
   └─ Executes task using allowed tools from tools.json
   └─ Sends result back via outbox
   └─ Updates project status board

4. Router processes result
   └─ Classifies as "status" or "handoff"
   └─ Updates projects/repo/status.md
   └─ Appends to threads/threadId.md
   └─ Optionally routes handoff to next agent

5. Human (iPhone) reviews
   └─ Opens GitHub app or Perplexity Space
   └─ Sees updated status board
   └─ Approves or redirects
```

---

## Component Dependency Graph

```
m-mcp-messenger          ← foundational protocol layer
    │
    ├── m-mcp            ← tool layer built on envelope protocol
    │
    └── mmcp-inbox-router  ← routing brain (reads ledger, creates artifacts)
            │
            ├── mmcp-rlm   ← recursive investigation engine
            │
            └── pocket-agent-engine  ← thin coordinator (THIS REPO)
                    │
                    ├── Studio-OS-Chat   ← primary working ledger + UI
                    │
                    └── mobile PWA skin ← phone-native control plane
```
