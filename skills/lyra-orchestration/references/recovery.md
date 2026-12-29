# When a worker stops or a Host is away

Look before you act:

```sh
lyra agent show <agent>
lyra agent read <agent> --conversation --last 1
lyra workspace git <workspace>
```

| What you see | Do |
|---|---|
| `ended`, work not finished, or more work for it | `lyra agent send <agent> "Go on with your task and report when it is done."`: the send starts it again, the same session on its earlier conversation, and the answer says so. When the answer says `started it fresh`, it had no conversation yet and has its first task, when it was given one, again before your words |
| The send says that the person stopped it | Leave it stopped and tell the person, who can start it again. Give its work to a new worker only when they say so |
| The send says that its conversation cannot be continued | `lyra agent restart <agent> --fresh`: it knows nothing of its work. Then send it the task again, tell it to look first at what is already done, and to report at the end with `lyra orchestration send --type done "<what it did>"` |
| It ended again after you started it once more | Stop trying. Keep its workspace, tell the person the end reason and what is already done |
| `ended (start-failed ...)` | Read its screen: `lyra agent read <agent> --screen`. Often a sign-in or a wrong argument; a sign-in is the person's |
| `failed` with no report | The program reported an error, such as a usage limit. Read it; send "Go on" once, or tell the person |
| `not-observed` | Lyra cannot tell its state. Read the screen; do not call it dead |
| Working for a long time | Silence is not failure. Read it once; ask it with `lyra agent send` only when it is clearly stuck |
| Its Host is not connected in `lyra host list` | The worker goes on there, and its report comes when the Host is back. Do not start a second one. Tell the person |

- The session that gave out the work ended, not a worker: a new session goes on in its place with `lyra orchestration take-over`; only when the person wants the old one itself back, restart it.
- When `--last 1` begins with a prompt that is not yours, somebody wrote to the worker after the turn you look for: read `--last 2` or more.
- Never start a replacement while the first may still write to the same workspace. `lyra agent stop <agent>` first, and see that it says `stopped`.
- A send that exits 3 may have arrived: read the agent before you send again.
- A spawn whose answer was lost: run it again with the same `--request-id`. Give one from the start when that matters.
