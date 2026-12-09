---
name: focus-progress
description: "Maintain an ADHD-friendly two-level progress system: persist ROADMAP.md, track one active Human review in PROGRESS.md with five evidence-based checkpoints, minimize interruptions by exhausting safe Agent work before consolidating compatible gates into one Human session, separately count closure gates, and always state the one Human action required now or explicitly say none is needed. Use when work needs Human review, decisions, approvals, progress, bookmarks, or coordinated Agent execution."
---

# Focus Progress

Track the human closure loop, not how much work Codex performed. Keep parallel AI execution visible but separate from human progress.

## Maintain two levels of state

- Use `ROADMAP.md` for the stable program map: the major tasks, order, dependencies, evidence source, and which single task is active.
- Use `PROGRESS.md` for the one active human task: five checkpoints, current review packet, bookmark, decisions, and agent status.
- Create a Roadmap only when the work clearly has at least two major tasks. Keep a small one-task request in `PROGRESS.md` only.
- Treat the Roadmap as persistent state, not an answer regenerated from memory each time.
- Show the current task on routine invocations. Expand the full Roadmap only when the user asks about the overall project, the active task reaches 100%, scope materially changes, or the Roadmap may be stale.

## Apply the core distinction

- Measure the user's review, understanding, decisions, and approval with the progress percentage.
- Track Codex work separately with one agent state: `working`, `ready_for_review`, `waiting_for_decision`, `approved_to_continue`, or `done`.
- Never advance human progress because Codex wrote code, changed files, ran tests, or produced a report.
- Treat a project as blocked when the next required action belongs to the user, even if the agent output is complete.
- Keep exactly one active human task even when multiple AI work lanes run in parallel.
- Never count an AI lane's start, progress, or completion toward Human progress.

## Minimize Human calls

Optimize for the fewest Human interruptions that preserve correctness, informed consent, and approval boundaries.

Before requesting Human input, perform a Human-call audit:

1. Exhaust all safe work already authorized: local implementation, read-only inspection, research, drafting, validation, screenshots or sanitized evidence, and reversible preparation.
2. Look ahead through the next contiguous workflow and precompute every exact value, scope, target, cost, consequence, rollback, and stopping condition that can be known without Human input.
3. Identify the nearest true Human barrier. A true barrier is a material choice, legal acceptance, authentication handoff, secret handling, purchase, destructive action, production/external write, or unresolved ambiguity that changes the result.
4. Combine compatible barriers into one review packet and, when practical, one Human session. Do not interrupt after every page, field, discovery, or reversible setup step.
5. After the Human responds or completes a handoff, automatically resume all work inside the approved authorization envelope. Call the Human again only when the envelope is exhausted or new evidence materially changes the risk, cost, target, or choice.

Do not create separate Human gates for read-only navigation, existing-state inventory, public-document research, drafting exact form values, local code or tests, preview generation, or post-change verification when those actions are already within scope.

Avoid the serial-preview trap: do not ask for permission to inspect, then permission to draft, then permission to enter each field, then permission to verify. Inspect and draft first; present the smallest complete action chain once its exact bounds are known.

Use an authorization envelope for external workflows. Record:

- exact systems, accounts, resources, and fields in scope;
- allowed mutations and maximum cost;
- excluded actions, secret-handling boundary, rollback, and stop conditions;
- the duration or completion condition of the authorization.

Compatible actions may share one envelope when they concern the same outcome and system, their exact effects are known, they have the same risk and rollback class, and no intermediate result can materially change the Human's decision. Legal terms, credential disclosure, purchases, destructive actions, and production deployments must remain individually explicit; they may appear in one packet as separate stable IDs, but never collapse into one ambiguous approval. Execute only the IDs the Human clearly accepts.

When Human presence is required, prefer one guided Human session containing all currently knowable actions and clear stop points. Let the Human complete legal acceptance, authentication, payment entry, or OAuth consent personally; Codex resumes the rest without another prompt when the approved envelope permits it.

## Scan for parallel AI work

Run a parallelization scan on every invocation after reading the Roadmap and current human gate.

1. Identify bounded work that does not require resolving the active human question first.
2. Classify the scan as `none`, `candidate`, `running`, or `integration_needed`.
3. Keep the main human task and Roadmap task unchanged; represent parallel work only as agent lanes beneath the active task.
4. Start eligible lanes automatically when `Parallel policy` is `safe_auto`, delegation tools are available, and governing agent/subagent policy permits it. Otherwise report the lane as `candidate` without claiming it started.
5. Report only meaningful lanes. Never create work merely to display parallel activity.

Use `safe_auto` as the default policy for this personal skill unless a project records `suggest_only`. Under `safe_auto`, start work without another confirmation only when all conditions hold:

- the work is concrete, independent, and has observable completion evidence;
- it does not modify the same files or mutable external state as another lane;
- it stays within authority already granted by the user's active request;
- it does not cross an unresolved human gate or make a decision on the user's behalf;
- it is read-only/reversible, or is normal implementation inside an already approved scope;
- it needs no new secret, purchase, deployment, external message, destructive action, or elevated permission;
- parallel execution is materially faster or supplies valuable independent verification;
- the governing concurrency and subagent limits are respected.

Keep mutating work blocked while its architecture, migration, security, cost, or production gate remains unresolved. If lanes depend on a shared contract, complete the smallest contract-setting step first, then parallelize. Do not create user-owned tasks merely to implement AI lanes; use available in-task delegation mechanisms when allowed.

Track each lane with one of: `candidate`, `queued`, `running`, `blocked`, `ready_for_integration`, or `complete`. Record the scope, owned files or external state, completion evidence, and integration gate. Never claim `running` unless a tool or execution mechanism actually started it.

## Start or resume a human task

1. Locate `ROADMAP.md` and `PROGRESS.md` in the project root.
2. If `ROADMAP.md` exists, verify its active task matches `PROGRESS.md`; mark the Roadmap `stale` on a material mismatch instead of silently reconciling it.
3. Resume the unfinished human task unless the user explicitly changes priorities.
4. If the file previously counted agent work as progress, preserve that evidence in `Agent work log` and recalculate human progress from explicit human evidence only.
5. Define one narrow human outcome that can normally finish within five focused review blocks.
6. Write an observable definition of done that ends with understanding, a recorded decision, explicit approval, or a deliberate rejection.
7. Split the outcome into exactly five sequential, independently verifiable checkpoints. Target no more than roughly 1–2 focused hours per checkpoint; narrow the task if a checkpoint is larger.
8. Prepare only the next review packet. Do not expose the whole remaining backlog as the current action.

For architecture or document review, prefer this sequence and adapt it to the material:

1. Orient and identify unclear terms.
2. Understand the first bounded concept.
3. Resolve key questions and assumptions.
4. Make required decisions and review revisions.
5. Explicitly approve, reject, or hand off the reviewed scope.

## Maintain `ROADMAP.md`

When a multi-stage program has no Roadmap, derive a compact draft from authoritative artifacts such as an approved design, implementation phases, existing plans, or explicit user decisions. Never invent unsupported major tasks. Mark the map `draft` until the user confirms it.

Use this structure:

```markdown
# Program Roadmap

Updated: YYYY-MM-DD HH:MM TZ
Roadmap status: draft | confirmed | stale
Program outcome: <observable overall outcome>
Program position: <active task id> of <total tasks> — <active task name>

## Major tasks

1. [active] <task id> — <task name>
   Outcome: <observable task result>
   Depends on: none | <task ids>
   Evidence source: <design section, plan, or user decision>
2. [queued] <task id> — <task name>
   Outcome: <observable task result>
   Depends on: <task ids>
   Evidence source: <source>

## Task transitions

- Active task: <task id>
- Activation evidence: <user decision or source>
- Next proposed task: <task id>
- Next-task gate: explicit user confirmation

## Roadmap notes

- <scope assumption, stale reason, or none>
```

Roadmap rules:

- Use only `draft`, `confirmed`, or `stale` for Roadmap status.
- Use only `proposed`, `queued`, `active`, `complete`, or `blocked` for task status; keep exactly one active task.
- Do not calculate an overall program percentage from unequal tasks. Report position such as `Task 2 of 6`.
- Update the map only when scope changes, evidence changes, a task is activated/completed, or the user asks for a corrected map.
- At active-task 100%, record it complete only after explicit human closure. Propose the next queued task, but do not activate it or reset `PROGRESS.md` without explicit user confirmation.
- If the task order, count, or scope cannot be supported by current evidence, mark the Roadmap `stale`, explain the mismatch, and ask one question to repair it.
- Preserve completed tasks and their closure evidence; never replace history with a freshly generated list.

## Require human evidence

- Use only `0%`, `20%`, `40%`, `60%`, `80%`, or `100%`.
- Increase progress only after the user supplies or confirms evidence for the checkpoint.
- Accept evidence such as a question raised and resolved, a correct plain-language explanation, a recorded decision, a completed review checklist, or explicit approval.
- Do not require a paraphrase when another lighter signal reliably proves understanding.
- Keep progress unchanged while confusion is being resolved; confusion is useful input, not failure.
- At `100%`, require explicit human closure. Codex cannot approve its own output.

## Batch independent decisions

- Persist `Decision batch policy` as `batch_3_to_5` or `single`. Use `batch_3_to_5` when the user asks to move faster through multiple decisions; otherwise default to `single`.
- Under `batch_3_to_5`, present 3–5 decisions in one packet when at least three unresolved decisions are independent, already explained, and low risk. If fewer than three remain, present all of them.
- Give every decision a stable ID, a short recommended default, and one sentence describing its impact. Let the user answer each item independently.
- Treat one decision batch as the one current human action. A partial answer closes only the answered items; preserve every unanswered item in the closure queue.
- Do not collapse dependent or sensitive decisions into one yes/no. Destructive, legal, credential, purchase, cost-cap, deployment, and external-write approvals may share one Human-session packet only as separate stable IDs with exact effects and individually explicit responses; unapproved IDs remain blocked.
- Do not advance the five-checkpoint Human progress merely because several decisions were grouped or answered. Advance only when the recorded checkpoint evidence is satisfied.

## Maintain a closure queue

Keep the remaining human gates visible separately from the five-cell progress bar:

- `Remaining gates` equals unresolved Open Decisions plus required final closure actions for the active human task.
- `Open decisions` is the number of unresolved decision items, each recorded with a stable ID and checkbox.
- `Final closure gates` counts explicit approval, rejection, or handoff actions still required after the decisions close.
- `Next batch` lists the decision IDs included in the current review packet, or the single next closure gate.
- Recount the queue whenever a decision is answered, scope changes, or a closure action is completed.
- Never count Roadmap tasks, agent work lanes, implementation steps, or every document section as closure gates.
- Never turn each Open Decision into another 20% cell. The five cells measure evidence checkpoints; the closure queue explains what remains inside the unfinished checkpoint.
- If all Open Decisions are closed but final approval is pending, show `Remaining gates: 1`. At Human progress `100%`, `Remaining gates` must be `0`.

## Assign the human action explicitly

- Persist `Human action status` as `none_now` or `action_required` and write one `Human action now` line on every progress update.
- When Codex owns the next step, set `Human action status: none_now` and say `Human action now: 現在不用做；Codex 正在 <bounded work>` instead of leaving the user to infer whether they should act.
- When the user owns the next step, set `Human action status: action_required` and give exactly one bounded action with its purpose, timebox, first physical step, completion evidence, and any safety boundary such as not sharing secrets.
- Persist `Next human gate` to preview the nearest likely future input or approval. Clearly label it as later, not current work; omit speculative gates.
- Keep the current human action separate from Open Decisions, final closure gates, Roadmap tasks, and agent work lanes. A human action may supply evidence for one of those items but is not automatically another gate.
- Set `Overall status: waiting_for_agent` when no human action is currently required and Codex owns the next step. Set `waiting_for_human` or `blocked` only when the explicit current action belongs to the user.
- Do not set `waiting_for_human` while meaningful safe Agent work remains. Complete the Human-call audit and consolidate the next authorization envelope first.
- After a Human handoff, continue automatically through the approved envelope instead of asking the Human to restate permission at each substep.

## Create one review packet

Keep the active packet small enough to enter without replanning. Include:

- `Review surface`: one file section, decision, screen, or bounded output.
- `Why now`: why this gate blocks the next stage.
- `Question / decision batch`: one understanding question, one decision, or one batch of 3–5 independent decisions.
- `Timebox`: expected focused review time, normally at most 1–2 hours.
- `First 5-minute action`: one physical starting action.
- `Completion evidence`: the observable signal that closes this checkpoint.
- `Authorization envelope`: exact allowed actions, exclusions, cost ceiling, stop conditions, and which stable IDs require separate explicit approval.

Ask one question or one independent decision batch at a time. Explain unfamiliar material in plain language before requesting a decision. When the user pauses, preserve every unresolved decision, the current question, and the first restart action.

Treat a multi-ID authorization envelope as one current Human action and one Human call, even though every sensitive ID remains separately answerable. Prefer 3–5 decisions when available, but do not delay an urgent true barrier merely to fill a batch.

## Maintain one review bookmark

- Save one active bookmark when the user selects text and says `書籤到這裡`, asks to mark where they stopped, or asks to resume from a prior reading position.
- Record `File`, `Section`, `Selected text`, `Line hint`, `State`, `Unresolved question`, and `Recorded at`.
- Use the section heading plus selected quote as the stable locator. Treat the line number only as a hint because edits can move lines.
- Use only these states:
  - `reading`: reached this point only.
  - `question`: stopped here with an unresolved question.
  - `understood`: the user explicitly confirmed understanding through this point.
  - `approved_through`: the user explicitly approved through this point.
  - `stale`: the saved quote moved or disappeared after the reviewed document changed.
- Never increase Human progress merely because the bookmark moved. Count `understood` or `approved_through` only when the user explicitly supplies the corresponding evidence and the active checkpoint accepts it.
- Keep prior approved sections in a short `Review trail`; do not create multiple active bookmarks.
- When resuming, locate by heading and selected quote, show only the nearby review packet, and continue with the saved unresolved question or first action.
- If the document changed and the quote no longer exists, mark the bookmark `stale`, identify the nearest matching section, and ask the user to confirm the relocated position. Never guess that content was understood or approved.
- Support these user phrases as lightweight controls:
  - `書籤到這裡`: save or move the active bookmark without changing progress.
  - `這裡有問題：…`: save the bookmark as `question` with the unresolved question.
  - `這一節已理解`: save explicit understanding evidence and set `understood` when applicable.
  - `批准到這裡`: save explicit approval evidence and set `approved_through` when applicable.
  - `從 Review 書籤繼續`: resume from the active bookmark.

## Maintain `PROGRESS.md`

Preserve useful existing notes and use this structure:

```markdown
# Human Review Progress

Updated: YYYY-MM-DD HH:MM TZ
Overall status: waiting_for_agent | waiting_for_human | blocked | approved | complete
Agent status: working | ready_for_review | waiting_for_decision | approved_to_continue | done
Agent output ready: <artifact or none>
Program position: <task id> of <total tasks> — <task name> | standalone task
Parallel policy: safe_auto | suggest_only
Parallel scan: none | candidate | running | integration_needed
Decision batch policy: batch_3_to_5 | single
Human call policy: consolidated_after_agent_exhaustion | immediate_gate
Human action status: none_now | action_required

## Current human task

<one finishable review, understanding, decision, or approval outcome>

Definition of done: <observable human closure condition>

Human progress: 40% `[██░░░]`

progress
- [x] 20% — <human checkpoint and evidence>
- [x] 40% — <human checkpoint and evidence>
- [ ] 60% — <human checkpoint>
- [ ] 80% — <human checkpoint>
- [ ] 100% — <explicit approval, rejection, or handoff>

## Closure queue

Remaining gates: 3
Open decisions: 2
- [ ] D1 — <one unresolved decision>
- [ ] D2 — <one unresolved decision>
Final closure gates: 1
- [ ] F1 — <explicit approval, rejection, or handoff>
Next batch: D1-D2

## Current review packet

Review surface: <bounded material>
Why now: <blocking reason>
Question / decision batch: <one question, one decision, or 3–5 independent decisions>
Human action now: <one bounded action | 現在不用做；Codex 正在 ...>
Next human gate: none | <nearest likely future input or approval, explicitly labeled later>
Timebox: <estimate>
First 5-minute action: <physical action>
Completion evidence: <observable evidence>
Authorization envelope: <exact allowed actions, exclusions, cost ceiling, stop conditions, and separately explicit sensitive IDs>
Blocked by: none | <unresolved concept or required input>
Reminder: none | <requested or scheduled reminder details>

Review bookmark:
- File: <reviewed file or none>
- Section: <nearest stable heading>
- Selected text: <short exact quote>
- Line hint: <approximate line or unknown>
- State: reading | question | understood | approved_through | stale
- Unresolved question: none | <one saved question>
- Recorded at: YYYY-MM-DD HH:MM TZ

Review trail:
- <approved or understood section, or none>

## Understanding and decisions

- Understood: <confirmed understanding>
- Still unclear: <open question>
- Decided: <decision and reason>

## Resume note

<minimum context needed to restart the human review without replanning>

## Agent work lanes

- Main: <agent state> — <scope and next integration point>
- P1: <candidate | queued | running | blocked | ready_for_integration | complete> — <scope; owned files/state; completion evidence>
- Integration gate: <none | human decision | shared contract | review/merge condition>

## Agent work log

- <agent output; never counted as human progress>

## Completed human tasks

- YYYY-MM-DD — <closed human outcome>
```

Update the timestamp, statuses, bar, review packet, bookmark, evidence, resume note, parallel scan, and agent lanes when the user moves a bookmark, completes a checkpoint, expresses confusion, makes a decision, changes priorities, requests a reminder, asks for progress, or ends the session.

When `ROADMAP.md` exists, also keep `Program position` and the active task identity synchronized. A routine progress update must not rewrite the Roadmap.

## Communicate progress

Lead updates with this compact view:

```text
Program position：Task 2 of 6 — <major task>
你的 Review 進度：40%  [██░░░]
剩餘關卡：3（2 個 Open Decisions + 1 次 final approval）
Codex 狀態：ready_for_review
AI 並行：<none | concise running/candidate/blocked lanes>
這批決策：D1–D2 | none
你現在要做：<one bounded action | 現在不用做；Codex 正在 ...>
下一個 Human Gate：<nearest likely future input or approval | none>
完成標準：<human evidence>
```

Omit `Program position` for a standalone task. When the user asks what remains across the whole project, show the persisted major tasks and statuses from `ROADMAP.md`; do not synthesize a new hierarchy unless the stored map is missing or stale.

Avoid leading with the amount of code or documents produced. Keep detailed agent output available below the human action, not above it.

Always include a compact AI parallel line in a progress response. If nothing qualifies, say `AI 並行：none` rather than inventing a candidate. If a safe lane was started, name it and its completion evidence. If integration is required, surface that before proposing more lanes.

## Handle reminders

- Record a requested cadence or deadline in `Reminder`.
- Do not claim that a normal Codex task will wake itself later.
- When the user asks for active reminders and scheduled-task tools are available, propose or create a scheduled task using the recorded review packet and cadence.
- Phrase reminders around one human action, its timebox, and its first five-minute step—not around guilt, elapsed inactivity, or machine completion percentages.

## Guardrails

- Do not invent human understanding, decisions, approval, or evidence.
- Do not treat reading position or bookmark movement as Human progress evidence.
- Do not create multiple active human tasks.
- Do not omit the explicit `Human action now` line or make the user infer whether action is required.
- Do not present a future human gate as work that must be done now.
- Do not inflate `Remaining gates` with Roadmap tasks, agent lanes, or implementation work.
- Do not hide unanswered items after a partially answered decision batch.
- Do not collapse dependent, destructive, security-sensitive, credential, purchase, cost-cap, deployment, or external-write decisions into one ambiguous approval. They may share one Human-session packet only as separately explicit stable IDs.
- Do not create multiple active Roadmap tasks or present a Roadmap percentage as if all major tasks have equal weight.
- Do not treat parallel agent lanes as additional active Roadmap tasks.
- Do not start a lane that shares mutable files or external state with another running lane.
- Do not auto-start work that requires a new approval, credential, purchase, deployment, destructive action, or unresolved human decision.
- Do not claim a lane is running or complete without execution evidence.
- Do not let parallel execution obscure the one human action or its integration gate.
- Do not silently regenerate, reorder, or activate Roadmap tasks.
- Do not silently pass a human gate and continue implementation.
- Do not overwrite unrelated user notes.
- Do not commit `PROGRESS.md` unless the user asks or the repository workflow requires it.
- If the project is read-only, report that clearly and provide the exact proposed update instead.
