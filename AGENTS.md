# Strata contributor instructions

These instructions apply throughout the repository. Use only the **Project
Strata** Notion MCP connection for project documentation. Notion governs
scope and decisions, Git records implementation, and test logs and artifacts
establish results.

## Before editing

1. Read the [homepage](https://app.notion.com/p/43854f3ea45680fd9473f989b1c9ef07),
   [AI Contributor Playbook](https://app.notion.com/p/43854f3ea456817ebe90ef6ce8df8663)
   and [live tasks](https://app.notion.com/p/43854f3ea456812597a5c01ef2271cfb).
   Reconcile the homepage against the task records. Resume your Active task
   or take the earliest Ready task. Read its linked specs and confirm every
   dependency is Verified. Set yourself as Owner and move the task to Active
   before editing.
2. Read [Repository and branching](https://app.notion.com/p/43854f3ea45681599b4fe721455aef64),
   [Architecture and contracts](https://app.notion.com/p/43854f3ea4568156917dfb2e65c458a4)
   and the accepted [Decisions](https://app.notion.com/p/43854f3ea456815a9569fa346ff0a470).
   Inspect the remote, default branch, working tree, affected code and tests.
   Preserve unrelated edits. Document discrepancies before changing behavior.
3. Use one branch per task from current `main`, named
   `type/ST-NNN-short-description`. Keep commits focused. Add directories
   only when the current task needs them. Leave future phases untouched.

## Engineering boundaries

- Keep legality, outcomes and replay in one deterministic, headless Rust
  engine. Search and adapters depend on the engine. Keep rendering, network
  access and ML runtimes outside it. Use WebAssembly for the React/TypeScript
  client and PyO3 for Python simulation and PyTorch training.
- Respect the v1 contracts. Use explicit types and validate complete actions
  atomically. Rejections must preserve state and history. Reject unsupported
  versions. Separate the visible player projection from full bot state.
  Include repetition context when reusing history-dependent results.
- Keep components independently testable. Use fixed fixtures, explicit seeds
  and reproducible budgets. Preserve versioned bots for comparison. Verify
  replay parity across bindings as they become available.
- Explain significant trade-offs to Cadence. Record proposed changes,
  alternatives, costs, migration and decision maker in Decisions. Obtain
  explicit approval before changing architecture or contracts. Version
  incompatible changes and link superseded decisions.

## Verification and handoff

- Run the affected [local checks](CONTRIBUTING.md#local-checks) and follow
  the [verification standards](https://app.notion.com/p/43854f3ea45681aebc59e4db02a43349).
  Pin tools and dependencies. Keep failures and skipped checks visible.
- Open a PR to `main` with the ST link and acceptance evidence. Link it back
  in Notion. Move the task to Review with changed files, commit, exact
  commands, results and risks. Resolve feedback and CI failures. Merge only
  after Cadence approves. Never force-push shared history.
- Write a [handoff](https://app.notion.com/p/43854f3ea45681e29ff4e507d3eeff45)
  with task ID, evidence, open questions and next action. After merge, record
  the merge commit, verify all acceptance checks and mark Verified. Promote
  only successors with all dependencies Verified. Refresh the homepage.
- If blocked, record the missing decision and impact. Continue only on
  independent Ready work. Keep credentials and private data out of Git and
  Notion. Get authorization before publishing, spending or submitting jobs.
