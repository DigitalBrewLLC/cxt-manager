# Future Vision: Where cxt-manager Was Heading

**This document captures the direction cxt-manager was taking before the pause.** These ideas aren't abandoned—they're documented here for when the time is right to revisit them.

---

## The Direction: MCP and Agent Integration

The next phase of cxt-manager was integration with the Model Context Protocol (MCP) and AI agent workflows. The architecture was already well-suited for this:

- **File-based structure** mapped naturally to MCP resources
- **Git integration** provided history and conflict handling for multi-agent scenarios
- **Validation engine** could prevent bad updates from any source (human or AI)
- **Branch awareness** supported parallel agent workflows

The goal was to make `.cxt/` files not just readable by AI, but actively managed by AI agents through a standardized protocol.

---

## Why MCP Was the Next Step

cxt-manager's three-file architecture (`context.md`, `plan.md`, `guardrail.md`) was designed to be simple and portable. MCP would have extended this by:

1. **Exposing context as resources** — AI tools could discover and read context files through `cxt://` URIs instead of manual file references
2. **Providing tools for updates** — Agents could update context files through validated, audited operations
3. **Enabling prompts** — Pre-built templates for common context update patterns

The file-based approach wasn't a limitation—it was a feature that made MCP integration straightforward.

---

## Planned Packages

### `@cxtmanager/mcp-server`

An MCP server that would expose cxt-manager functionality:

**Resources:**
- `cxt://context.md` — Project context (stable truth)
- `cxt://plan.md` — Current plan (branch-specific)
- `cxt://guardrail.md` — Constraints and rules
- `cxt://status` — Validation status and health
- `cxt://history` — Context file change history

**Tools:**
- `cxt_read_file` — Read any context file
- `cxt_update_file` — Update with validation
- `cxt_validate` — Check alignment and health
- `cxt_sync_plan` — Sync plan.md for current branch
- `cxt_commit` — Commit changes with attribution

**Prompts:**
- `update_context` — Template for updating context.md
- `update_plan` — Template for updating plan.md
- `update_guardrail` — Template for updating guardrail.md

### `@cxtmanager/agent-sdk`

A lightweight wrapper for agent workflows:

```typescript
// Conceptual API
const agent = new CxtManagerAgent();

// Read full context
const context = await agent.getContext();
// { context: {...}, plan: {...}, guardrails: {...} }

// Update plan with attribution
await agent.updatePlan(updates, {
  author: 'planning-agent',
  source: 'feature-breakdown-workflow'
});

// Validate before committing
const health = await agent.validate();
if (health.overall === 'healthy') {
  await agent.commit('Updated plan with feature breakdown');
}
```

---

## Agent Workflow Vision

### Single Agent Flow

```
1. Agent reads .cxt/context.md    → Understands project
2. Agent reads .cxt/plan.md       → Understands current work
3. Agent reads .cxt/guardrail.md  → Understands constraints
4. Agent performs work            → Makes changes
5. Agent updates .cxt/plan.md     → Records progress
6. Agent validates alignment      → Ensures consistency
7. Agent commits with attribution → Creates audit trail
```

### Multi-Agent Scenarios

The architecture supported multiple agents working on the same codebase:

- **Shared context** — All agents read from the same `context.md` and `guardrail.md`
- **Branch isolation** — Each agent's branch has its own `plan.md`
- **Conflict detection** — Validation catches misalignment between agents
- **Attribution tracking** — Commit history shows which agent made which changes

### Attribution

Every context update would include:

```typescript
interface AttributionInfo {
  type: 'ai' | 'human' | 'code-triggered' | 'external';
  author: string;      // Agent ID or human name
  timestamp: Date;
  source?: string;     // Workflow or tool that triggered the update
}
```

This was already partially implemented in the type system—it just needed to be wired up to MCP tools.

---

## What Made This Feasible

The existing codebase was already positioned for this:

| Existing | Extension Needed |
|----------|------------------|
| `ContextManager.getContextFiles()` | Expose as MCP resources |
| `ContextManager.validate()` | Expose as MCP tool |
| `ContextManager.syncPlan()` | Expose as MCP tool |
| `GitRepository.addAndCommit()` | Add attribution metadata |
| `ValidationEngine.checkHealth()` | Return structured errors for agents |

The core library was framework-agnostic by design—adding MCP would have been a new package, not a rewrite.

---

## Open Questions

These are the problems I was still thinking through:

**Write conflicts in real-time:**
Git handles conflicts well for async workflows, but what about multiple agents updating simultaneously? Would we need a lock mechanism, or is eventual consistency enough?

**Validation timing:**
When should validation run? Pre-commit hooks work for humans, but agents might need immediate feedback. Auto-validate on every update? That could get noisy.

**Context granularity:**
Three files worked well for human workflows. Would agents benefit from more granular resources? Section-level addressing? Or would that overcomplicate things?

**Trust boundaries:**
If an agent can update `guardrail.md`, it can change its own constraints. Should some files be read-only for agents? Who decides?

---

## Why This Still Matters

Even though AI tools are solving the context problem at the platform level, these questions don't go away:

- **Portability** — Platform solutions are platform-locked. MCP offers a standard.
- **Attribution** — As AI does more, knowing *who* (or *what*) made a change matters.
- **Multi-agent coordination** — The single-agent case is getting solved. Multi-agent is still open.
- **Human oversight** — Where do humans fit when AI tools coordinate context automatically?

The infrastructure is changing, but the problems are evolving, not disappearing.

---

## Related Files (For Reference)

If you want to understand the existing architecture:

- `core/src/types.ts` — Type definitions including attribution structures
- `core/src/context-manager.ts` — Main API (`getContextFiles`, `status`, `validate`, `syncPlan`)
- `core/src/git-repository.ts` — Git operations with attribution support
- `core/src/validation-engine.ts` — Health checks and content quality
- `examples/config-examples.md` — Configuration options including MCP placeholders

---

*This document is part of the cxt-manager archive. See [README.md](README.md) for project status.*
