# Go on with an earlier session's work

A session that gave out work was closed, or its conversation was cleared, and its workers may still run. The person's words say which of two things they want:

| The person says | They mean | Do |
|---|---|---|
| "resume coordinator", "take over", "go on with its work", "코디네이터 일을 이어받아", "이어받아", "이어서 해줘" | **this** session goes on in its place; the old one stays as it is | `lyra orchestration take-over` |
| "restart the coordinator", "start it again", "다시 켜줘", "되살려줘" | the **old** session itself runs again; this one takes nothing | find it with `lyra agent list --all`, then `lyra agent restart <agent>` |

The earlier role name means the same thing: "resume orchestrator", "take over the orchestrator" and "오케스트레이터 일을 이어받아" all ask for take-over. "Restart the orchestrator" still asks to restart the earlier session.

The first:

```sh
lyra orchestration take-over
```

The second:

```sh
lyra agent list --all
lyra agent restart <agent>
```

For the first, never run `lyra agent restart` and start no new workers. `lyra orchestration take-over` moves the workers on every Host, what they report and ask, and the task list to you at once; the workers notice nothing. After your own conversation was cleared it prints "your own work" instead: you were that session, so nothing moved and there is no other one to name. Then, before anything else:

1. Read all it printed. Run `lyra orchestration check` when it names unread ones, and the `lyra agent read` line it gives: the end of the earlier conversation holds what the person decided.
2. Tell the person in a few lines: whose work you took over, by that session's name, or that you go on with your own, which workers run and on what, what was reported or asked, and what comes next.
3. Go on from there: answer the questions, check the reports, start what waits. Start nothing twice.

For the second, tell the person which session runs again and that it goes on in its own tab, where it reads by itself what waited for it.

When `take-over` took nothing and lists several sessions, name them to the person, with what each one's workers do when two share a name, ask which one they mean, and run the command of that line. A line that names another Host is taken over only by a session opened there: tell the person.
