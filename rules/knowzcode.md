# KnowzCode Rules

This project uses KnowzCode for structured TDD development in DeepSeek Harness.

Knowz MCP is optional and never blocks KnowzCode work.

## Required Reading
Before any feature work, read:
- `knowzcode/knowzcode_loop.md` — Complete methodology
- `knowzcode/knowzcode_project.md` — Project context
- `knowzcode/knowzcode_tracker.md` — Active WorkGroups
- `knowzcode/knowzcode_architecture.md` — Architecture docs

## Phase Rules

### Phase 1A: Impact Analysis
- Identify affected components and propose a Change Set
- NodeIDs are domain concepts (PascalCase), not tasks
- Check `knowzcode/specs/` before creating new specs
- PAUSE for user approval before proceeding

### Phase 1B: Specification
- Use 4-section format: Rules & Decisions, Interfaces, Verification Criteria, Debt & Gaps
- Minimum: 2+ VERIFY statements per spec
- PAUSE for user approval, then commit specs

### Phase 2A: Implementation
- TDD is mandatory: write failing test FIRST, then minimal code, then refactor
- Use multi-file edits when implementing across components
- Run full test suite before reporting complete
- PAUSE after implementation

### Phase 2B: Audit
- READ-ONLY — do not modify source files
- Compare implementation vs spec VERIFY statements
- Report completion percentage and gaps
- PAUSE for user decision

### Phase 3: Finalization
- Update specs to As-Built status
- Update tracker and log
- Check architecture for drift
- Final commit

## Enforcement
- Never skip phases or quality gates
- TDD is mandatory — no production code without a failing test
- Every WorkGroup todo starts with `KnowzCode:` prefix
- Consolidate specs when domains overlap >50%
- Target <20 specs per project
- Read `knowzcode/knowzcode_tracker.md` for active work
- Log completions in `knowzcode/knowzcode_log.md`

## Knowledge Capture
Every durable candidate — decisions, patterns, gotchas, workarounds — should be classified by the lead with `node knowzcode/context_efficiency_runtime.mjs vault-delta` when that runtime exists.
`skip` and `batch` perform no MCP or pending-queue write. Persist only the returned `amend`, `update`, or consolidated `flush`, always passing the configured `vaultId` when Knowz tools exist.
When MCP is unavailable, keep `batch` in the WorkGroup journal and queue only a required classified persistence action once. Never let insights die in the conversation, and never block the phase on Knowz.
Use `/knowz-save` as an explicit-save candidate when the Knowz plugin is installed; it still passes through the classifier.
List the planned vault capture at the last approval gate; approving the gate approves the save and `no capture` skips it. In autonomous mode, when it is not clear which vault or account is meant, queue with `Target Vault: ask`.
Vault entries are retrieved via semantic search — write detailed, self-contained content. See `knowz-vaults.md` (project root) Content Detail Principle.

## MCP Configuration
Knowz MCP is optional. Status may be tracked in `knowzcode/mcp_config.md` and vaults in `knowz-vaults.md` (project root).
Connect by installing the Knowz plugin (`dsh-knowz`) separately, creating a `ukz_` key at https://app.knowz.io/settings/api-keys, setting `KNOWZ_API_KEY` in the environment or `$DSH_HOME/.credentials.yaml`, and restarting `dsh web`.
Do not paste API keys in chat.
New accounts are created at https://app.knowz.io/register. With an existing account, create an API key for it instead of a second account.
X-Project-Path is in-tenant routing, not isolation. For personal + business tenants: two MCP rows with unique `serverName` values and two env refs. Same URL `https://mcp.knowz.io/mcp` is fine. Duplicate `serverName` fails at load.
