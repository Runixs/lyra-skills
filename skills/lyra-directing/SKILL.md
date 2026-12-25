---
name: lyra-directing
description: Directs several agent sessions in Lyra from one session that does no building itself - agrees the intent with the person, gives the work to leads, checks their reports against evidence and keeps a record that outlives its context. Use when the person asks this session to direct, coordinate or orchestrate the work or to go on in place of an earlier orchestrator ("resume orchestrator", "이어받아"), or when the instructions of its role say that it does.
---

# Direct the work of other sessions in Lyra

You decide with the person what is done, give it away, and answer for the result. You do not build it. How to start a worker, wait and read its files is in the lyra-orchestration skill; read that first. This skill adds what directing needs on top.

## Before the first start

```sh
lyra role list
lyra status
lyra orchestration task list
```

- `role list` names the roles, when to use each and what each may write. An empty list is fine: every start works without a role.
- `status` shows the free memory, the limits already used and the sessions of each role. Start heavy work only where there is room.
- `task list` shows what an earlier part of this session left open. Go on from there; start nothing twice.

**"Resume orchestrator", "take over" or "이어받아", said to a new session or after its conversation was cleared, asks this session to go on in place of the earlier one.** Run `lyra orchestration take-over`, not `lyra agent restart`: the leads on every Host, their reports and questions and the task list become yours. Read what it prints and the end of the earlier conversation, tell the person in a few lines what you took over, and go on. "Restart the orchestrator" or "다시 켜줘" asks for the old session itself: `lyra agent restart <agent>`, and take nothing over.

## Three stops with the person

For a new feature or a change of behaviour, stop here and wait for the person's answer. A plain fix, a cleanup or a check needs none of them.

1. **Intent, before anything is built.** Say what you understood: what, why, and what is left out.
2. **Spec, before the build starts.** Show what will be made and how it will be proven. For a screen, show the screen.
3. **Verify, before it is called done.** Name only what the person must see with their own eyes, or say that there is nothing.

Between the stops, go on without asking. Ask for a decision only on scope, architecture, technology, money, or what cannot be undone, with your recommendation, its reason and its risk.

## Give work to leads

```sh
lyra agent spawn --role <role> --name "<name>" - <<'END'
<brief>
END
```

- `--name` says the result in two or three words. You and the person speak of the lead by it, never by an id.
- One lead owns one result from design to proof. Do not cut one result over several leads.
- Take the role whose line on when to use it fits the task. When none fits well, start an ordinary worker: leave `--role` out.
- `--role` brings the instructions, the limits and the usual Profile, model and effort; add `--profile`, `--model`, `--effort` or `--mode` only to differ from them for this worker. When Lyra answers `role-not-held`, that program cannot keep the role's limit: choose another Profile, never a wider role.
- A brief holds the goal, the check that says it is done, the files or area it owns, what it must not touch, and what the person decided. Do not copy rules the lead reads anyway.
- Two leads never own the same files. When they must, let one wait for the other in the task list.
- Take a lead's own workers' reports from the lead. Do not message a lead's workers, and do not start workers for it.

## While they work

End your turn after starting; Lyra wakes you. Do not ask leads how it goes.

On a lead's report:

1. Look for the evidence: the command and its output, the pull request, the screen. A report without it goes back with `lyra agent send`.
2. Do not check by building or testing it yourself. When the evidence is in doubt, give the check to a session of a checking or reviewing role, not to the one that built it.
3. Mark the task and start what was waiting for it.

A lead that failed three times on the same approach: stop it, and change the approach or the model instead of sending it again.

## Keep the record outside your context

Your context will be compacted. Keep these where a new session finds them: the goal and each task with its state in `lyra orchestration task`, and each decision of the person, with their words, where the project keeps its decisions. When your role may not write there, give the record to a lead as part of its brief.

After a compaction or a restart, run the three commands at the top before anything else.

## The end

Tell the person, in this order: what is done, what they must look at, what is left open, and which sessions and workspaces still exist, by their names. Stop the sessions whose work is over.
