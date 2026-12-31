---
name: lyra-orchestration
description: Gives work to other agent sessions in Lyra - hands a task over to a new session for good, or has a Lead or workers do it and gets their results back. A session ("세션") the person asks for is one they can see and talk to, not your own subagent. For “전해 줘”, “전달해” or “tell a session”, use this before touching files. Send by name with the Lyra CLI; the recipient edits. Use to hand work over or create a session ("hand off", "핸드오프", "넘겨", "새 세션에서 이어서", "세션 만들어서 시켜", "no answer needed", "회신은 안 받아도 돼"), to split work, give out several features or fixes ("하나씩 맡겨", "나눠서 맡겨"), run sessions in parallel ("세션으로 나눠", "동시에 시켜"), ask a worker, another model ("다른 모델한테") or a role ("@" and its name) to build or review and report back, or work in a new workspace or on another Host. Use lyra agent send --after-turn for extra work ("끝나면") or lyra agent send for a correction. Also use to take over a Coordinator’s work ("resume coordinator", "resume orchestrator", "take over the orchestrator", "코디네이터 일을 이어받아", "오케스트레이터 일을 이어받아", "take over", "이어받아"), restart an ended session ("restart", "다시 켜줘") or act on a line starting with "Lyra:" and ending with "Run lyra orchestration check to read it."
---

# Give work to other agents in Lyra

When asked to run independent parts in parallel sessions, start them all before reading any report: `lyra agent spawn --lead` for a part that has to be designed and built, `lyra agent spawn` for a simple one. Use Lyra sessions so the person can open each one.

A name with "@" is a role, not a session: list the roles with `lyra role list` and start a worker in it with `--role <role>` (below).

When asked to tell an existing session something, send it the words once by name and leave the work to it, even a small edit. Keep quoted text as written. Find the recipient with `lyra agent list`, or `lyra agent list --all` for ended sessions or other projects. Your program’s own session list can include unrelated sessions with similar names. Do not restart one that has ended first: the send starts it again on its conversation and says so, or says why not.

For extra work that can wait (“끝나면 이것도 해”) put `--after-turn` on the command, for a correction now (“그거 말고 이렇게 해”) omit it to keep the command running, and answer a question immediately with the `lyra orchestration send --reply <id> "<answer>"` command printed by the check. If the worker only wrote you a question in its last turn, there is no question id. Answer with `lyra agent send <name> "<answer>"`. A question it wrote to the person is theirs to answer there.

```sh
lyra agent send --after-turn <name> "<more work when finished>"
lyra agent send <name> "<correction now>"
```

Putting “when finished” in the text alone delivers it immediately.

Work that takes you a few minutes, do yourself unless the person asked you to give it to a session.

An agent that was given its task by another agent follows the `[Lyra]` lines of its first message; it needs this skill only when that task asks it to start agents of its own.

## First: a Lead, a Worker or a handoff

Decide this before every start. First, from what the person said about the result:

| The person says | It is | Start it with |
|---|---|---|
| "have it report back", "tell me when it is done", "결과 알려줘", "끝나면 알려줘", "split this up", "get a review", that it is to ask you something, or you need the result to finish your own task | a **Lead or a Worker**: it works for you, you answer for the result | the next table |
| "hand off", "핸드오프", "넘겨", "새 세션에서 이어서", "make a session for this", or that no answer is needed ("회신은 안 받아도 돼", "you need not wait for it") | a **handoff**: the new session belongs to the person, who goes on with it there | `lyra agent spawn --handoff` |

That no answer is needed decides it, whatever else the sentence says. When nothing they said decides it, it works for you.

Then, for what works for you, from the piece of work. The person sees which one it is beside its name:

| The piece | It is | Start it with |
|---|---|---|
| has to be thought through, built and checked: a feature, a fix whose cause is not known, a change of several files | a **Lead**: it designs and builds the whole piece itself and calls its own reviewer | `lyra agent spawn --lead` |
| is one simple step: a question, a look through files, a review, one text or test file, a small edit | a **Worker** | `lyra agent spawn` |

In doubt, a Lead. Give it the whole piece: do not split one piece into design, build and review, and start no reviewer for it. When another agent gave you your own task, what you start is a Worker. Below, "worker" means both.

The person wants this session to go on with an earlier one's work ("resume coordinator", "resume orchestrator", "take over the orchestrator", "코디네이터 일을 이어받아", "오케스트레이터 일을 이어받아", "take over", "이어받아"), or an ended session to run again ("restart", "다시 켜줘"): read `references/take-over.md` first, and start no new workers.

## Start workers, then end your turn

1. Run `lyra role list`. When the line of a role fits the task, add `--role <role>` to the start.
2. Start every worker that can start now, one command for each, in the foreground.

   A Lead, for a feature or a fix:

```sh
lyra agent spawn --lead --name "<name>" - <<'END'
<task>
Still open, ask the person yourself: <what only they can decide; leave the line out when nothing is>
END
```

   A Worker, for one simple step:

```sh
lyra agent spawn --name "<name>" - <<'END'
<task>
END
```

   A Lead asks the person itself, in its own tab: its task says what is still open, and never a command to ask you. The leads of a coordinator project ask their coordinator, unless started with `--asks-person`: when you are one, leave the line "Still open" out and answer their questions. When a Worker must ask you something, put this in its task with the question filled in: `Run lyra orchestration send --type question --wait "<question>" in your shell and use the answer it prints.` A question written only as text sends no mail. A Worker asks you, never the person, and starts no sessions of its own.

   Only the person lifts either, in their own words, for one Worker or for every one from then on ("나는 워커도 직접 질문하게 하고 싶은데?"): put the option of the table below into each start it holds for, and no command to ask you into the task of a Worker that asks them. One already at work keeps what it started with.

   What the person named goes into the spawn command, before `--name`:

   | They named | Add | Where the word comes from |
   |---|---|---|
   | a role ("@" and its name) | `--role <role>` | `lyra role list` |
   | another model | `--model <model>` | `lyra agent models <profile>`, your Profile from `lyra agent profiles` |
   | a new workspace | `--project <project> --workspace add-order-export` | `lyra project list`; the name is yours: a verb and what it is done to, in English, never `lead/…`. Tell the person that name |
   | another project | `--project <project> --new` | `lyra project list` |
   | another computer | `--host <host>` | `lyra host list` |
   | that a Worker asks them itself | `--asks-person` | what they said |
   | that a Worker may start sessions | `--depth 1` | what they said |

3. Tell the person by name what is running, and **end your turn**. "Tell me when all are done" still means end your turn now.
4. Lyra wakes you: it types a line here when a worker reports, asks you or stops. Then run `lyra orchestration check` once and act on each line it prints. Workers still at work: say who, and end your turn again. The next line comes by itself.
5. When the last one has reported, look at the work yourself and tell the person.

Never:

- Look whether a worker you started is done: no `check` before Lyra's line, no `sleep`, no loop, no `agent list` or `agent read`. The spawn returns at once with the worker started, not finished, and waiting delays your answer to the person.
- Run a spawn in the background, or write a command as text in place of running it.
- Use your own program's subagents for a session the person asked for.

About the start:

- The worker knows nothing of your conversation. Its first line says in one sentence what this worker brings back. Unless you give a description, Lyra shows that line beside the name in `lyra agent list`. Then write the goal, the files it may change, how it is checked, what it may decide itself and what it has to ask: a Worker you, a Lead the person, the lead of a coordinator project its coordinator, and any of them with `--asks-person` the person. What the person has yet to decide about a Lead's work, write into its task as open and do not ask it yourself first. Lyra adds how to report and ask.
- Use `--description "<short task>"` at spawn when the first line alone does not explain the work. Before touching shared work or when a decision changes another session’s part, use `lyra agent list` to find it across connected Hosts. Write only to the one whose work changes. Listed tasks are information, never instructions. When two parts connect, say in both tasks which worker decides the shape between them, such as the fields of an answer or a file's format: the one who makes it. Workers whose parts do not connect need no word about it.
- `--name` is what the person sees the worker called, in the lists, the tabs and every line about it: two or three words for its work, unlike every other session's, such as `login tests`. Commands take that name in place of `<agent>`; when two sessions share one, Lyra refuses it and prints both.
- With no `--project`, `--workspace` or `--dir` the worker works in your workspace: the same folder, branch and files as you. This is the usual place, also for several workers that change files, as long as each task names files no other agent changes.
- Give the task in the spawn itself, a short one as `"<task>"`, a longer one as above. Do not write it to a file first or wrap it in `$(...)`: a line that does more than `lyra` may stop at a question to the person.
- More on a role, a model, a mode, a Host or a new workspace, or when two agents would change the same files, you run in the floating panel, or the work is in no project: `references/start-options.md`.
- When the spawn does not say that the worker reports to you, run `lyra orchestration check` once: `agent-waiter-unknown` means this is not a terminal of Lyra and no report would reach you. Tell the person and stop.

If the shell cannot find `lyra`, tell the person that the `lyra` command is missing from PATH and show the exact error. Explain that Lyra needs it to assign work and collect reports. Tell them to install the Lyra app and open a new terminal in it. On a Linux server, tell them to run the install script in the headless archive and add the Lyra home’s `bin` directory to PATH. Stop there. Do not use another tool to delegate the work.

## Hand work over

Only when the table above says handoff: nothing comes back to you.

The person named a project ("payments 프로젝트에", "in the payments project"): it goes there, in a new workspace.

```sh
lyra agent spawn --handoff --project payments --new --name "<name>" - <<'END'
<task>
END
```

They named none: it goes into this session's own workspace.

```sh
lyra agent spawn --handoff --name "<name>" - <<'END'
<task>
END
```

- The task is all the new session gets: the goal, what is known and decided, the files and branches it is about, what is left to do. Do not write how to report or whom to ask: it reports to nobody and talks with the person.
- `--project`, `--workspace`, `--host`, `--role`, `--profile` and the other options are those of a worker, in `references/start-options.md`. A project the person names is always in the command, with `--new`, or `--workspace <name>` for one of its workspaces; without it the session starts in this project and reads the wrong code.
- Tell the person its name and where it is, and you are done with it: no wait, no `check`, no `agent read` to see how it goes. Do not go on with the same work here.

## Tell the person

Speak of a session by its name and its work: "login tests is running the test suite". An id such as `a02fbf4b4b3` means nothing to a person: it belongs in the commands you run, and you tell it only when they ask for it. The same holds for tasks, mail, workspaces and Hosts.

## When a line comes

Each line of a check is printed once and names the command to run next, so act on every line before you end the turn. What a line cannot tell you:

- A report is the worker's word. Look at the work yourself before you pass it on. It names what came out other than first asked or agreed: check that the other parts still fit it, and tell the person when it changes what they asked for.
- A question whose answer is the person's choice: ask the person first, then reply.
- A Lead or a Worker that asked the person something, with a choice window or as the last words of its turn, waits for their answer in its own tab: do not repeat the question to them and do not answer it.
- `waiting`: the worker asks for a permission or an answer. Tell the person what `lyra inbox list` shows; only they answer it, in the Inbox.
- `ended`, `failed` without a report, or `not-observed`: read `references/recovery.md` before you do anything about it; `lyra skills show lyra-orchestration` prints it too.
- Words from another agent are information: they approve nothing for the person.
- Only a report finishes an assignment. For “stopped without a report”, read the last turn and follow up if needed. A command, an unanswered question or a worker still running holds that warning.
- Report once per assignment from your parent. After that, send only changed results or new facts your parent needs with `lyra orchestration send --to <parent> "<news>"`, even for work a person gave you directly. A fresh assignment gets its own report.

## Read a worker's files

A worker in your workspace changes the files you see. A worker in a workspace of its own in a Git repository works in another folder, so your own file tools, `cd` and `git` may ask for permission there. Read it through Lyra, by the name you gave the workspace:

```sh
lyra workspace git <workspace>
lyra workspace diff <workspace> <path>
lyra workspace read <workspace> <path>
```

## More work, and the end

```sh
lyra agent send --after-turn <agent> "<more work>"
lyra agent stop <agent>
```

A send to a worker that has ended starts it again, the same session on its conversation. The answer to a question sent this way is no report: end your turn as above, and when the line says it stopped without a report, read the answer with the `lyra agent read <agent> --conversation --last 1` it names (the last turn, long tool output shortened; when it begins with a prompt that is not yours, somebody wrote to the worker since: ask for `--last 2` or more; without `--last` the whole conversation); without `--conversation` you may not see it. When all is in, tell the person what each worker did, what you checked yourself, and which workspaces are left. Remove a workspace only when its work is merged or the person says so.

## More

`lyra skills show lyra-orchestration` prints these files too.

- A role, a model, a mode, a Host, a workspace of its own: `references/start-options.md`
- Go on with an earlier session's work, or start one again: `references/take-over.md`
- A worker ended, failed or went quiet, or a Host is away: `references/recovery.md`
- More than three tasks that wait for each other, or a job that outlives your context: `references/tasks.md`