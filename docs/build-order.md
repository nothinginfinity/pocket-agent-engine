# Build Order — Phased Roadmap

> Build the protocol before the platform. Build the router before the engine. Build the CLI before the UI.

---

## Phase 0 — Foundations (Already Done)

These are complete or substantially complete.

- [x] `m-mcp-messenger` — signed envelope protocol, inbox/outbox, GitHub transport
- [x] `m-mcp` — mobile-MCP tool layer, capability registry, policy engine, OCR adapter
- [x] `Studio-OS-Chat` — working ledger with spaces structure
- [x] `infinitypaste` — clipboard queue PWA operational
- [x] `studio-network-manager` — network/mailbox management PWA

**Gate:** Messages can be sent, signed, and read from GitHub inboxes.

---

## Phase 1 — The Router (Active Build)

**Repo:** `mmcp-inbox-router`

This is the first piece of the engine that makes GitHub feel like an operating system.

### Build Steps (in order)
1. Scaffold TypeScript repo with envelope types
2. Markdown inbox parser (`parseMarkdownInbox`)
3. Deterministic classifier (`classifyMessage` — no LLM calls)
4. Route engine (`matchRouteRules`)
5. Dry-run CLI (`mmcp-router scan --file sample.md --dry-run`)
6. GitHub read support (`GitHubLedgerReader`)
7. State/dedupe store (`ProcessedMessageStore`)
8. GitHub write actions (createIssue, appendThread, updateStatus, writeReceipt)
9. GitHub Actions workflow trigger
10. Agent policy layer

**Gate:** `mmcp-router scan --space alice.mmcp` reads real inbox, classifies messages, creates issues, updates `projects/status.md`.

---

## Phase 2 — The Investigator

**Repo:** `mmcp-rlm`

Gives the engine the ability to investigate a problem recursively without the human driving every step.

### Core Capabilities
- Accept a task envelope as input
- Break task into sub-investigations
- Route each sub-task to appropriate agent/model via capability request
- Aggregate results into a structured report
- Write report back to ledger as MMCP message
- Escalate to human when blocked

**Gate:** Human sends "investigate why CI is failing" → RLM produces structured root-cause report in `threads/` without human intervention.

---

## Phase 3 — The Engine

**Repo:** `pocket-agent-engine` (this repo)

A thin coordinator that wraps the router, RLM, and registries into a unified runtime.

### Core Files to Build
```
src/
  engine/
    AgentEngine.ts       ← top-level coordinator
    ModelRouter.ts       ← capability → provider/model mapping
    ToolRegistry.ts      ← tool lookup + permission check
    PolicyEngine.ts      ← per-agent action permissions
    RunScheduler.ts      ← queue + priority management
  mmcp/
    readInbox.ts         ← read spaces/*/inbox.md
    sendMessage.ts       ← append to outbox
    verifyEnvelope.ts    ← signature validation
  github/
    GitHubLedger.ts      ← read/write markdown ledger files
  local/
    LocalMirror.ts       ← local cache of GitHub state
    KeyStore.ts          ← API keys by provider
  cli/
    pae.ts               ← pae CLI entry point
```

### CLI Commands (v1)
```bash
pae status                          # Show all agent/thread/project status
pae send --from alice --to bob      # Send MMCP message
pae route                           # Run inbox router manually
pae run-rlm --task "..."            # Launch RLM investigation
pae agents                          # List agent registry
pae models                          # List model registry
pae tools                           # List tool registry
pae doctor                          # Validate config + connectivity
```

**Gate:** `pae status` shows live status of all agents, active threads, open tasks, and model routing from a single command.

---

## Phase 4 — The Mobile Skin

**PWA:** Mobile dashboard hosted on GitHub Pages or Cloudflare Pages

Makes the engine feel like a phone-native control plane rather than a developer tool.

### Screens
1. **Command Deck** — send message, pick agent, pick capability
2. **Status Board** — active threads, open tasks, recent agent events
3. **Agent Cards** — per-agent inbox depth, last active, capabilities
4. **Model Router** — live view of capability → provider mapping
5. **Handoff Review** — approve or redirect pending handoffs
6. **Issue Feed** — GitHub issues tagged `mmcp` in chronological order

### iPhone Integration
- iOS Shortcuts for one-tap task dispatch
- Home Screen shortcuts for most-used commands
- Perplexity Spaces as the primary AI conversation layer
- GitHub app for reviewing ledger state

**Gate:** Human can send a task, review agent output, and approve a handoff entirely from iPhone without opening a terminal.

---

## Phase 5 — Repo Distillation

With the engine running, systematically distill primitives from the 70+ existing repos:

### Priority Order
1. **`qastone`** → context compression tool (feeds model context management)
2. **`stone-vault`** → key store patterns → `LocalMirror/KeyStore.ts`
3. **`email-for-ai`** → `email.send`, `calendar.read` tool entries
4. **`ralph-service`** → code execution worker → tools.json
5. **`post-ocr-geometry-engine`** → already bridged via m-mcp OCR adapter
6. **`prax-proxy`** → model proxy patterns → ModelRouter adapter

For each distillation:
- Extract the single key primitive
- Add a type definition to `src/types/`
- Add a tool entry to `config/tools.json`
- Add an adapter to `src/adapters/`
- Archive or deprecate the source repo if fully absorbed

---

## Success Criteria (Full Stack)

- [ ] Human sends task from iPhone → agent executes → result reviewed on iPhone (no terminal)
- [ ] CI failure → MMCP message → router → GitHub issue → RLM investigation → root cause report
- [ ] Model routing works: cheap tasks use Groq, deep reasoning uses OpenAI, code uses Claude
- [ ] Agent handoffs are structured files, not free-form chat
- [ ] Every action has a routing receipt — full audit trail in GitHub
- [ ] New agent can be added by editing `config/agents.json` only
- [ ] New model provider can be added by editing `config/models.json` only
