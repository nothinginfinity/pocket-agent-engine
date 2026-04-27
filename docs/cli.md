# PAE CLI Reference

The `pae` CLI is the primary interface for operating the Pocket Agent Engine.
It runs from terminal, iOS Shortcuts (via a-Shell or SSH), or GitHub Actions.

---

## Installation

```bash
npm install -g pocket-agent-engine
# or run locally:
npx pae <command>
```

---

## Commands

### `pae status`
Show a live markdown dashboard of all agent, thread, and project status.

```bash
pae status
pae status --agent bob.mmcp
pae status --project Studio-OS-Chat
```

Output:
```
Pocket Agent Engine — Status
Last updated: 2026-04-27T14:00:00Z

Agents
  alice.mmcp     active    last: 2026-04-27T13:45Z    inbox: 2 unread
  bob.mmcp       idle      last: 2026-04-27T12:00Z    inbox: 0 unread
  codex.mmcp     running   last: 2026-04-27T13:58Z    thread: roadmap-phase5

Active Threads
  roadmap-phase5           active    bob.mmcp      2026-04-27T13:45Z
  ci-debug-studio-os-chat  open      alice.mmcp    2026-04-27T12:30Z

Open Tasks (GitHub Issues tagged mmcp)
  #42  [mmcp/task]    Implement local file mirror
  #43  [mmcp/ci]      Fix CI app build — failing on ingest.spec.ts
```

---

### `pae send`
Send a signed MMCP message from one agent to another.

```bash
pae send --from alice.mmcp --to bob.mmcp --subject "Task" --body "Implement the auth module."
pae send --from alice.mmcp --to bob.mmcp --file task.md
pae send --from studio-os-chat --to codex.mmcp --thread roadmap-phase5
```

---

### `pae route`
Run the inbox router manually against all configured spaces.

```bash
pae route
pae route --space alice.mmcp
pae route --dry-run
pae route --message msg-id-123
```

---

### `pae run-rlm`
Launch a recursive investigation on a task or question.

```bash
pae run-rlm --task "Why is CI failing on ingest.spec.ts?"
pae run-rlm --task "Summarize all open tasks for bob.mmcp"
pae run-rlm --thread ci-debug-studio-os-chat
```

---

### `pae agents`
List and inspect the agent registry.

```bash
pae agents                    # list all agents
pae agents --show alice.mmcp  # show full agent card
pae agents --add              # interactive agent creation
```

---

### `pae models`
List the model registry and test capability routing.

```bash
pae models                          # list all models + providers
pae models --route "code-implementation"  # show which model handles this
pae models --cost                   # show cost tier per capability
```

---

### `pae tools`
List available tools and their permission assignments.

```bash
pae tools                           # list all tools
pae tools --agent bob.mmcp          # show tools bob.mmcp can use
pae tools --show github.issue.create
```

---

### `pae doctor`
Validate configuration, API key connectivity, and GitHub ledger access.

```bash
pae doctor
```

Checks:
- GitHub token valid + has write access to ledger repo
- All configured model providers reachable
- All agent inbox/outbox paths exist in GitHub
- Router config schema valid
- No duplicate message IDs in processed store

---

### `pae init`
Initialize a new PAE workspace in the current repo.

```bash
pae init
```

Creates:
- `config/agents.json`
- `config/models.json`
- `config/tools.json`
- `config/policies.json`
- `spaces/` directory structure
- `.github/workflows/mmcp-router.yml`

---

## iOS Shortcuts Integration

These Shortcuts call `pae` via a-Shell or SSH to a local machine:

| Shortcut | Command |
|---|---|
| **Send Task** | `pae send --from studio-os-chat --to bob.mmcp` |
| **Check Status** | `pae status` |
| **Run Router** | `pae route` |
| **Investigate** | `pae run-rlm --task "$input"` |
| **Doctor** | `pae doctor` |
