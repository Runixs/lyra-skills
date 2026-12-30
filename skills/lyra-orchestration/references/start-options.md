# Options of a start

Read the line of the option you need; `lyra agent spawn --help` lists them all. An empty `lyra role list`, or one where no role fits, is fine: leave `--role` out, and the worker is an ordinary one.

```sh
lyra role list
lyra agent spawn --role <role> --name "<name>" "<task>"
lyra agent spawn --project <project> --workspace <name> --name "<name>" "<task>"
lyra agent spawn --dir <folder> --name "<name>" "<task>"
```

- Start a worker in a new workspace only when the person asks for one, or when two agents would change the same files or need different branches: `--project <project> --workspace <name>` makes the workspace `<name>`, with its own folder on a new branch of that name, when the project is a Git repository and has none of that name. You know the worker's task, so give the name yourself: two to four English words in lower case joined by hyphens, first the verb that says what is done, then the thing it is done to: `fix-login-expiry`, `speed-up-search`, `add-order-csv-export`; not `worker-2`, `login` or a sentence. `--project <project> --new` is for a task that does not say yet what the work is: it makes one under a temporary name, which Lyra changes once, with its branch, if any, when the work has said it, so reach it with the `its files:` command the spawn prints instead of the name. In a folder group every workspace is the same folder, so a new workspace keeps no files apart there: give the agents different files, or let them work one after the other.
- `--workspace <name>` of a workspace the project already has joins it: the worker works beside whoever works there. Lyra refuses no second agent in a workspace, so run `lyra workspace list` before you choose a name for a new one. The name of the branch the project's own folder is on names that folder.
- `--role <role>` starts the worker with a role of that Host: its instructions, its limits, and the Profile, model, effort and mode it usually runs with. Read each role's line on when to use it and take the one that fits the task. When the person writes `@` and a role's name, start a worker with that role for that part; do not do it yourself. A role the Host does not have is refused. Having a role yourself changes nothing about whom you may start.
- `--profile`, `--model`, `--effort` and `--mode` each replace what the role says, for this worker alone. With another `--profile` the role's model and effort are left out, since they were chosen for its own. With no `--profile` and none in the role, the worker runs on your own Profile; `lyra agent profiles` lists the others.
- For work in no project, or when you run in the floating panel, name a folder with `--dir`: a folder in no project, other than the home folder itself, gives a worker that belongs to no workspace and opens in no tab. Where it works is not where it shows: with no `--beside` it shows as a tab behind yours in your tab group; the spawn says where, and a `warning:` line (the floating panel, no tab) is for the person.
- `--model` takes a name from `lyra agent models <profile>`; another model, such as a reviewer's, is another `--profile` or `--model`.
- `--host <host>` starts it on another Host; `<host>` is its id in `lyra host list`, not its name. From a workspace, with no `--dir`, it gets a new workspace of the same project there, started from your branch: push the branch first, since that Host sees only what was pushed and fetched there, or name another start with `--base`. When Lyra says the project is not on that Host, run the `lyra --host <host> project clone` line it prints, with a folder there, and spawn again; do not ask the person first.
- Leave out `--mode` even for file edits unless the person asked for a specific mode for that worker. Lyra uses the mode the person set in the agent's Profile or, if none is set there, the Host default. Lyra never grants a worker a wider mode than yours.
- If Lyra refuses `--mode` or `--model`, tell the person which setting it refused and why.
- `--keep-open` keeps it after its report, for a follow-up by you or the person.
