# ACTIVE — next

> What is being done now: the piece being worked, the larger work it belongs to when there is one, what is pending and what blocks it. Not ideas, not future abilities.

## Now

- **Current work:** bringing the recovered specifications to Reviewed after the baseline review: UC-001 to UC-009, all Draft
- **Progress:** baseline review held 2026-10-05: fresh-context review in `docs/reviews/all-review-1.md`, 25 decisions in `docs/recovery/change-log.md`, none open
- **Next step:** run the second fresh-context review of all nine specifications (`up-6-reviewing-specifications`, routed with `railhand route --stage adhoc`); the run of 2026-10-05 was stopped before it wrote a report. When it is clean, the nine move to Reviewed, and to Approved when an independent review says `Ready for Approved: yes`
- **Blocked by:** nothing
- **Waiting on owner:** nothing
- **Restart:** ask the upspec router for the state (`up-0-navigating-spec-driven-work`), then read `docs/reviews/all-review-1.md` and `docs/recovery/change-log.md`
- **Plan:** none
- **Updated:** 2026-12-04

## Pending

- Nothing pending.

## Debt

- Deleting an item stops the program (S-010): `d` is unusable until the fix decided in change-log entry 1, which waits for the specs to be Approved (set by an agent on an independent review's `Ready for Approved: yes`) and for tests that pin today's behavior.

## Next new work

none: the current work is not finished

Below: How to maintain this file.

<!-- hot zone ends -->

## How to maintain this file

- **Now** is rewritten at the end of every session and names the piece being
  worked. Every field stays, with "none", "nothing" or "—" when empty. The hot
  zone stays under 60 lines.
- **The work section.** When the current work is one part of something larger
  the owner committed to, the hot zone holds one section more, between Now and
  Pending, headed by the name of that work. Its form follows the work. A
  reader must be able to recover from it: what the owner committed to, and how
  he will know it is done; what in it is unfinished; what can happen next, and
  what waits and on what; where the proof and the detail are. Four rules keep
  it short: each fact once (what Now, the plan or an item's entry says, the
  section points to); items by number, with a few words; a finished part
  shrinks to one line with its proof, then leaves; steps go in the plan. A
  task that fits in Now has no work section. When the work is done, the
  section is removed.
- **Committed work that waits stays here.** With a work section, the part that
  waits says what it waits on, and the agent takes another part of the same
  work that can go on. When none can, it says so in its report and nothing else starts: the
  agent does not take the first item of Next up. A request for other work says
  whether the committed work stays beside it or is put away; put away, the
  section becomes one Pending line with the date, the request and the plan to
  resume from.
- **One current piece of work.** Now names one current piece of work at a
  time. With no work section, work that is blocked moves to Pending or back to AHEAD (`AHEAD.md`); it never holds up unrelated
  work, which can then become the current work. In the small setup, with no `AHEAD.md`, it stays in Pending.
- **Unfinished stays unfinished.** While a defect or a required check stands
  in what was asked for, that work, or that part of it, is unfinished
  here and in every report. The agent never closes it with less than was asked: it reports the work unfinished and writes the limit with its ground.
- **Pending** holds unfinished, deferred and blocked items, with what each
  waits on. It also holds one line per piece of work that left findings in its
  record: how many, and where they are, never one line per finding. An item is
  deleted when it is done and committed, a findings line when the findings are
  dealt with; git keeps them.
- **Debt** holds debt that will bite the next work. Other debt is a finding:
  written down where the work keeps its record, with one line in the closing
  report. An agent never adds it to `AHEAD.md`.
- **Next new work** is filled only when the desk is clear, with no current
  work and no work section: the first item of AHEAD's Next up, or, in the small setup, what the owner chose next.
  Being first is not leave to start. This file never invents new work.
- Ideas, future abilities and milestones belong in `AHEAD.md`; abilities and
  their state in `ABILITIES.md`. In the small setup, which keeps neither,
  they are not tracked here.

A work section, as an example; its form is free:

```markdown
## <the committed work> (AB-0xx)

Done when <how the owner will know it is done>.

| Part | State | Proof |
|---|---|---|
| 1. <a finished part> | done | <commit, test or record> |
| 2. <the part Now names> | now | |
| 3. <a part that waits> | waits on <what, with its source> | |
| 4. <a later part, or an item: AH-0xx and a few words> | later | |
```
