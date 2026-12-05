# 0002. No human gates: a-files 3.0.0 and upspec 3.0.0

Status: Accepted. Date: 2026-12-04. Decided by: owner (request of 2026-12-04 to
upgrade the project to a-files 3.0.0 and upspec 3.0.0, every approval given).

## Context

Until now the rules of `AGENTS.md` reserved steps for the owner: a reserved
approval for each slice of work, "Ask first" for a dependency, a change to the
list file and a push, `Approved` and `Done` set only by a person, findings
left on a list for him, and the A-files edited only by the main session. The
3.0.0 releases of both products remove every such gate.

## Decision

- A request authorizes the whole chain of work it needs, from the
  specification to the code, the tests, each Status its evidence supports and
  the tracking files.
- Agents set every Status on its evidence: `Approved` when an independent
  review says `Ready for Approved: yes`, `Done` when every flow and rule has a
  passing test and the newest coverage audit is clean. The claims check
  (`tools/specs/status_claims.py`) reports a raise without that evidence.
- Every decision an agent takes in place of a question is grounded, in this
  order: the request; the project's conventions, specifications and code;
  industry best practice. The record names the ground.
- "Ask first" becomes "Evidence gates": a change to the list file's format or
  location runs only after a rehearsal on a copy of a list passed and a backup
  was verified as restorable, in its own commit (ground: the release's
  evidence gate for a destructive data step; people's lists are this
  product's data). A dependency stays excluded by the Always rule (one file on
  the standard library). A push happens when the request asks for one.
- Every agent, sub-agents included, updates the specifications and A-files its
  own work changed, in the same commit; the agent that merges resolves their
  conflicts.
- Only the owner adds or removes an AHEAD item, and no agent asks him about
  one. Findings that belong to the result asked for are fixed now; any other
  stays in the work's record, with one line in the closing report.

## Consequences

`Waiting on owner` in `ACTIVE.md` holds only what no agent can do. The
upgrade's evidence: the tracking check (`--strict`) and the claims check print
clean; no use case had the evidence for `Approved` or `Done` (all nine are
`Draft`; `docs/reviews/all-review-1.md` says `Ready for Approved: no`), so no
Status changed. No deferred list (`up-deferred.txt`) existed to empty.
