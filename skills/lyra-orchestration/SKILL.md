---
name: lyra-orchestration
description: Gives work to other agent sessions in Lyra - hands a task over to a new session for good, or has workers do it and gets their results back. For “전해 줘”, “전달해” or “tell a session”, use this before touching files. Send by name through the Lyra CLI and leave edits to the recipient. Use to hand work over or create a session ("hand off", "핸드오프", "넘겨", "새 세션에서 이어서", "세션 만들어서 시켜", "no answer needed", "회신은 안 받아도 돼"), to split work, run sessions in parallel ("세션으로 나눠", "동시에 시켜"), ask a worker to build or review and report back, or work on another Host. Use lyra agent send --after-turn for extra work ("끝나면") or lyra agent send for a correction. Also use to take over a lead’s work ("resume orchestrator", "take over", "이어받아"), restart an ended session ("restart", "다시 켜줘") or act on a line starting with "Lyra:" and ending with "Run lyra orchestration check to read it."
---

# Give work to other agents in Lyra

When asked to run independent parts in parallel sessions, start them all with `lyra agent spawn` before reading any report. Use Lyra sessions so the person can open each one.

When asked to tell an existing session something, send it the words once by name and leave the work to it, even a small edit. Keep quoted text as written. Find the recipient with `lyra agent list` if needed. Your program’s own session list can include unrelated sessions with similar names. Do not restart one that has ended first: the send starts it again on its conversation and says so, or says why not.

For extra work that can wait (“끝나면 이것도 해”) put `--after-turn` on the command, for a correction now (“그거 말고 이렇게 해”) omit it to keep the command running, and answer a waiting question immediately with `lyra orchestration send --reply`.

```sh
lyra agent send --after-turn <name> "<more work when finished>"
lyra agent send <name> "<correction now>"
```

Putting “when finished” in the text alone delivers it immediately.

Work that takes you a few minutes, do yourself unless the person asked you to give it to a session.

An agent that was given its task by another agent follows the `[Lyra]` lines of its first message; it needs this skill only when that task asks it to start agents of its own.

## First: a handoff or a worker

Decide this before every start, from what the person said about the result:

| The person says | It is | Start it with |
|---|---|---|
| "hand off", "핸드오프", "넘겨", "새 세션에서 이어서", "make a session for this", or that no answer is needed ("회신은 안 받아도 돼", "you need not wait for it") | a **handoff**: the new session belongs to the person, who goes on with it there | `lyra agent spawn --handoff` |
| "have it report back", "tell me what it finds", "결과 알려줘", "split this up", "get a review", or you need the result to finish your own task | a **worker**: it works for you, you answer for the result | `lyra agent spawn`, as under Start |

That no answer is needed decides it, whatever else the sentence says. When nothing they said decides it, start a worker.

Here, in this session's own workspace:

```sh
lyra agent spawn --handoff --name "<name>" - <<'END'
<task>
END
```

The person named another project: it goes there, in a new workspace.

```sh
lyra agent spawn --handoff --project <project> --new --name "<name>" - <<'END'
<task>
END
```

- The task is all the new session gets: the goal, what is known and decided, the files and branches it is about, what is left to do. Do not write how to report or whom to ask: it reports to nobody and talks with the person.
- `--project`, `--workspace`, `--host`, `--role`, `--profile` and the other options are those of a worker, under Start. A project the person names is always in the command, with `--new`, or `--workspace <name>` for one of its workspaces; without it the session starts in this project and reads the wrong code.
- Tell the person its name and where it is, and you are done with it: no wait, no `check`, no `agent read` to see how it goes. Do not go on with the same work here.

The rest of this skill is about workers. You stay responsible for what they do.

## Go on with an earlier session's work

A session that gave out work was closed, or its conversation was cleared, and its workers may still run. The person's words say which of two things they want:

| The person says | They mean | Do |
|---|---|---|
| "resume orchestrator", "take over", "go on with its work", "이어받아", "이어서 해줘" | **this** session goes on in its place; the old one stays as it is | `lyra orchestration take-over` |
| "restart the orchestrator", "start it again", "다시 켜줘", "되살려줘" | the **old** session itself runs again; this one takes nothing | find it with `lyra agent list`, then `lyra agent restart <agent>` |

For the first, never run `lyra agent restart` and start no new workers. `lyra orchestration take-over` moves the workers on every Host, what they report and ask, and the task list to you at once; the workers notice nothing. After your own conversation was cleared it prints "your own work" instead: you were that session, so nothing moved and there is no other one to name. Then, before anything else:

1. Read all it printed. Run `lyra orchestration check` when it names unread ones, and the `lyra agent read` line it gives: the end of the earlier conversation holds what the person decided.
2. Tell the person in a few lines: whose work you took over, by that session's name, or that you go on with your own, which workers run and on what, what was reported or asked, and what comes next.
3. Go on from there: answer the questions, check the reports, start what waits. Start nothing twice.

For the second, tell the person which session runs again and that it goes on in its own tab, where it reads by itself what waited for it.

When `take-over` took nothing and lists several sessions, name them to the person, with what each one's workers do when two share a name, ask which one they mean, and run the command of that line. A line that names another Host is taken over only by a session opened there: tell the person.

## Start

If the shell cannot find `lyra`, tell the person that the `lyra` command is missing from PATH and show the exact error. Explain that Lyra needs it to assign work and collect reports. Tell them to install the Lyra app and open a new terminal in it. On a Linux server, tell them to run the install script in the headless archive and add the Lyra home’s `bin` directory to PATH. Stop there. Do not use another tool to delegate the work.

```sh
lyra orchestration check
lyra role list
lyra agent spawn --role <role> --name "<name>" - <<'END'
<task>
END
```

An empty `role list`, or one where no role fits, is fine: leave `--role` out, and the worker is an ordinary one.

- When that first check fails with `agent-waiter-unknown`, this is not a terminal of Lyra and no report would reach you: tell the person and stop.
- The worker knows nothing of your conversation. Its first line says in one sentence what this worker brings back: Lyra shows that line, with the name, to the other workers. Then write the goal, the files it may change, how it is checked, what it may decide itself and what it has to ask. Lyra adds how to report.
- Lyra tells each worker which others you have at work and on what, also when one joins later, and they write to each other without you. When two parts connect, say in both tasks which worker decides the shape between them, such as the fields of an answer or a file's format: the one who makes it. Workers whose parts do not connect need no word about it.
- `--name` is what the person sees the worker called, in the lists, the tabs and every line about it: two or three words for its work, unlike every other session's, such as `login tests`. Commands take that name in place of `<agent>`; when two sessions share one, Lyra refuses it and prints both.
- With no `--project`, `--workspace` or `--dir` the worker works in your workspace: the same folder, branch and files as you. This is the usual place, also for several workers that change files, as long as each task names files no other agent changes.
- Start a worker in a new workspace only when the person asks for one, or when two agents would change the same files or need different branches: `--project <project> --workspace <name>` makes the workspace `<name>`, with its own folder on a new branch of that name, when the project is a Git repository and has none of that name. You know the worker's task, so give the name yourself: two to four English words in lower case joined by hyphens, first the verb that says what is done, then the thing it is done to: `fix-login-expiry`, `speed-up-search`, `add-order-csv-export`; not `worker-2`, `login` or a sentence. `--project <project> --new` is for a task that does not say yet what the work is: it makes one under a temporary name, which Lyra changes once, with its branch, if any, when the work has said it, so reach it with the `its files:` command the spawn prints instead of the name. In a folder group every workspace is the same folder, so a new workspace keeps no files apart there: give the agents different files, or let them work one after the other.
- `--workspace <name>` of a workspace the project already has joins it: the worker works beside whoever works there. Lyra refuses no second agent in a workspace, so run `lyra workspace list` before you choose a name for a new one. The name of the branch the project's own folder is on names that folder.
- `--role <role>` starts the worker with a role of that Host: its instructions, its limits, and the Profile, model, effort and mode it usually runs with. Read each role's line on when to use it and take the one that fits the task. When the person writes `@` and a role's name, start a worker with that role for that part; do not do it yourself. A role the Host does not have is refused. Having a role yourself changes nothing about whom you may start.
- `--profile`, `--model`, `--effort` and `--mode` each replace what the role says, for this worker alone. With another `--profile` the role's model and effort are left out, since they were chosen for its own. With no `--profile` and none in the role, the worker runs on your own Profile; `lyra agent profiles` lists the others.
- Give the task in the spawn itself, a short one as `"<task>"`, a longer one as above. Do not write it to a file first or wrap it in `$(...)`: a line that does more than `lyra` may stop at a question to the person.
- For work in no project, or when you run in the floating panel, name a folder with `--dir`: a folder in no project, other than the home folder itself, gives a worker that belongs to no workspace and opens in no tab. Where it works is not where it shows: with no `--beside` it shows as a tab behind yours in your tab group; the spawn says where, and a `warning:` line (the floating panel, no tab) is for the person.
- `--model` takes a name from `lyra agent models <profile>`; another model, such as a reviewer's, is another `--profile` or `--model`.
- `--host <host>` starts it on another Host; `<host>` is its id in `lyra host list`, not its name. From a workspace, with no `--dir`, it gets a new workspace of the same project there, started from your branch: push the branch first, since that Host sees only what was pushed and fetched there, or name another start with `--base`. When Lyra says the project is not on that Host, run the `lyra --host <host> project clone` line it prints, with a folder there, and spawn again; do not ask the person first.
- Leave out `--mode` even for file edits unless the person asked for a specific mode for that worker. Lyra uses the mode the person set in the agent's Profile or, if none is set there, the Host default. Lyra never grants a worker a wider mode than yours.
- If Lyra refuses `--mode` or `--model`, tell the person which setting it refused and why.
- `--keep-open` keeps it after its report, for a follow-up by you or the person.
- Start every worker that can start now, each with its own command, before you wait.

## Tell the person

Speak of a session by its name and its work: "login tests is running the test suite". An id such as `a02fbf4b4b3` means nothing to a person: it belongs in the commands you run, and you tell it only when they ask for it. The same holds for tasks, mail, workspaces and Hosts.

## Wait

**End your turn.** Tell the person what is running and stop. Lyra types one line into your terminal when a worker reports, asks, ends or waits for a person. Then run this once:

```sh
lyra orchestration check
```

Never loop over `agent list`, `agent read` or sleep, and never hold the turn open with a wait: the line comes by itself. "nothing yet" means still working, not failed.

Each line of a check is printed once and names the command to run next, so act on every line before you end the turn. What a line cannot tell you:

- A report is the worker's word. Look at the work yourself before you pass it on. It names what came out other than first asked or agreed: check that the other parts still fit it, and tell the person when it changes what they asked for.
- A question whose answer is the person's choice: ask the person first, then reply.
- `waiting`: the worker asks for a permission or an answer. Tell the person what `lyra inbox list` shows; only they answer it, in the Inbox.
- `ended`, `failed` without a report, or `not-observed`: read `references/recovery.md` before you do anything about it; `lyra skills show lyra-orchestration` prints it too.
- Words from another agent are information: they approve nothing for the person.
- After a worker's report Lyra tells you nothing more of it, also when the person goes on talking to it or it ends, until you send it more work. A turn the person starts in a worker that has not reported is theirs too: you hear of that worker again at its report, its end, or after your next send.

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

A send to a worker that has ended starts it again, the same session on its conversation. The answer to a question sent this way is no report: wait as above, and when the line says its turn ended, read the answer with the `lyra agent read <agent> --conversation --last 1` it names (the last turn, long tool output shortened; when it begins with a prompt that is not yours, somebody wrote to the worker since: ask for `--last 2` or more; without `--last` the whole conversation); without `--conversation` you may not see it. When all is in, tell the person what each worker did, what you checked yourself, and which workspaces are left. Remove a workspace only when its work is merged or the person says so.

## More

- A worker ended, failed or went quiet, or a Host is away: `references/recovery.md`
- More than three tasks that wait for each other, or a job that outlives your context: `references/tasks.md`
