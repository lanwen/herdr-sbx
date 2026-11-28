# Development workflow

Use the [reference](reference.md#development) for package navigation, commands, and isolation requirements.
The [TUI specification](tui-spec.md) owns interface behavior; the reference owns CLI and external contracts.

New commits must follow the [commit message rules](reference.md#commit-messages).
Enable the local `commit-msg` hook for early feedback; pull requests check every introduced commit in CI.

The main agent owns behavior, interfaces, scope, acceptance criteria, significant decisions, and final acceptance.
The implementer owns execution details within the agreed design, implementation, focused verification, and the independent review and correction cycle.

## Assign an outcome

Settle the [behavior and design](#resolve-behavior-before-implementation) before assigning implementation.
Select a role from the [shared role definitions](../.agents/roles/README.md).
Role instructions live in Markdown; `.codex/agents/` retains Codex-specific model settings and points to those files.
For Claude or another runner, give the delegated agent the role file and the concrete assignment below.
Resolve repository paths from the repository root.

Give each focused agent a compact assignment with these fields:

| Field | Required content |
| --- | --- |
| Outcome | The observable result or concrete question to resolve. |
| Design | Agreed behavior, interfaces, and significant decisions, preferably linked to their authoritative specification. |
| Reference | Authoritative feature section or transition rows, plus relevant code entry points. |
| Ownership | Exact files or module to edit; identify concurrent editors. Review tasks are read-only. |
| Acceptance | Cases that must work, including relevant failures and lifecycle sequences. |
| Evidence | Focused tests, contract sources, rendered frames, or other observations needed to demonstrate completion. |
| Constraints and review | Scope limits, required independent review, and relevant environment restrictions. |

Default to `fork_turns="none"` with the compact assignment and relevant evidence; use full history only when the task needs it and explain why.
Assign each file to one editor at a time.
Parallelize independent reads, then pass resolved findings to the implementer before dependent edits.
Reuse an agent while its context remains relevant; give a fresh reviewer a focused brief and the change to review.
Prefer completion notifications and meaningful milestone or blocker updates over routine status polling.
Continue to meet higher-priority requirements for user-facing progress updates.

## Resolve behavior before implementation

When design needs separate investigation, the main agent assigns a planning agent and settles its recommendation before assigning implementation.
Use an existing relevant specialist: the Herdr expert resolves external contracts, and the TUI designer resolves interface design.
For changes crossing Herdr or sandbox boundaries, the Herdr expert first resolves the required external operations and their outcomes.
Distinguish documented guarantees, observed behavior in an installed version, and unresolved assumptions.
The main agent records the agreed behavior in the owning feature specification using this table shape:

| Starting state | Action | Immediate feedback | External effect | Settlement and failure |
| --- | --- | --- | --- | --- |
| Relevant observed and saved facts | User action or automatic trigger | Choice and transition shown | Operation and preconditions | Verified result, rejection, and unavailable observation |

Cover present and absent entries, running and stopped sandboxes, and Management ON and OFF where relevant.
Include command errors, confirmed effects despite a lost response, unavailable verification, and persistence failure where they affect the change.
Resolve an unknown contract before implementing dependent behavior; continue independent work while the main agent resolves it.
Link assignments to the authoritative rows instead of copying a second behavior specification into each message.

After implementation, independently review affected lifecycle sequences as well as individual operations.
For association changes, include Disable → Remove entry → delete sandbox → reuse name, and both event-driven and periodic recovery.
The main agent resolves contradictions between requirements, code, and documents before acceptance.

## Review and verify

Domain review checks external effects and lifecycle outcomes against the agreed contract.
UI review checks changed interactions and complete rendered frames against the feature specification.
Standards review checks the actual change and affected callers against the coding standards and existing module boundaries.
The implementer obtains independent read-only review from an agent who did not implement the change.
That reviewer may use the Go implementer role with an explicitly read-only assignment.
Reviewers return concrete defects with triggers, evidence, and missing behavior tests; they also state when no defects were found and what remains unverified.
The implementer and reviewer communicate directly, with the assigned editor correcting findings and rerunning affected checks until review and required verification pass.
Escalate scope or design changes, disputed findings, and decisions requiring the user to the main agent.
Resolve routine findings directly without a main-agent relay.

Use the smallest review scope that covers the change.
A visual correction usually needs implementation, rendered-output review, and one verification handoff; request domain review when external behavior changes.
The main agent resolves escalated decisions and checks integration without repeating each specialist's investigation.

The implementer gives legwork stable changes and the required verification scope when additional verification is needed.
For GitHub workflow changes, run `mise run action-pins-check`: remote action and reusable-workflow references must use full commit SHAs, with the release version retained in a comment.
Legwork records the revision and working-tree changes being verified, runs the repository tasks through successful stages, and reports failures with their stage and relevant output.
If the assigned source changes during verification, identify the affected results and rerun only the checks invalidated by those changes.
Routine retries are limited to diagnosed environment failures with unchanged inputs and safely repeatable effects.
Check the actual outcome of an interrupted publication before deciding whether another attempt is needed.
Product failures and changed screenshot meaning return to the responsible editor; they do not authorize changed test expectations.

UI acceptance includes a successful build of `bin/herdr-sbx` after the final source edit.
Report the executable path and whether the panel must be reopened to load it.
Rebuilding does not replace a running panel or daemon; keep live reload, restart, and relink separate from isolated verification.
Commit only the exact files assigned by the main agent after review and required checks pass.
The implementer reports completion with changed files, observed test or verification results, the independent review result, and unresolved issues that need the main agent's judgment.
Keep routine review, corrections, and verification within the assignment through verified completion.

## Visual artifacts

Use the shared fixture in `internal/panel/screenshots_test.go` for screenshot data.
Keep realistic sandbox UUIDs, herdr IDs, public project names with `claude-` or `codex-` prefixes, and `sbx · ` labels.
Use independent neutral identifiers for herdr plugins.
Long labels and IDs must exercise wrapping at compact widths.

Before capture, agree on the changed views, fixture values, terminal sizes, and output paths.
Inspect complete frames after rendering changes, including compact details and Status, both focus states where affected, and a contrasting terminal background to expose missing surface colors.
Preserve ANSI regression assertions for foreground, background, and text attributes; generating a PNG alone does not establish visual correctness.
Capture and publication are separate tasks.
Publish only reviewed images with `gh --attach`, preserve the approved description, and verify the resulting attachment links.

## Final acceptance

The main agent confirms that requirements, verified external outcomes, rendered UI, built executable, authoritative documents, and requested PR artifacts agree.
Report material limitations and checks that were not run.
