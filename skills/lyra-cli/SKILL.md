---
name: lyra-cli
description: Drives the Lyra app from the command line with `lyra` - projects, workspaces, agent sessions, terminals, files and Git, the Inbox, Hosts, settings, issues and automations. Use for “이걸 스킬로 만들어 줘” or “make this a skill”, or when the person asks for something in Lyra, such as switching a Host's agents or Profiles on or off, making or removing a workspace, opening or reading a session or terminal, putting one below or beside this session, running something on another Host, reaching a blocked HTTPS destination through the computer, forwarding a port, changing a Lyra setting, looking at or working a web page in a browser tab, or handing an issue to an agent. To hand work over to a new session (핸드오프, 넘겨, 회신 안 받아도 돼), to give work to other agents and get results back, or to go on with the work of an earlier Coordinator session, use lyra-orchestration.
---

# Lyra from the command line

`lyra` talks to the engine of this machine. Every terminal Lyra opens has it on its PATH. If it is missing or cannot reach the engine, show the person the exact error and stop.

- The installed `lyra` decides what exists. Before a command that is not below, run it with `--help`; never guess a flag.
- Lines are tab-separated. A line about a session starts with its name, and its id is only in the command at the end; most other lines start with the id. Add `--json` when you need every field.
- To the person, speak of a session by its name and its work; tell an id only when they ask for it.
- A command that takes a session takes its name too, when only one session has it, and its id always. `lyra agent spawn` also takes a project or workspace by name, and `lyra workspace` a workspace by its name where only one has it; most others take only the id.
- Every command takes `--host <host>` to act on another Host. `lyra host list` prints them.
- Exit 0 worked, 1 failed and says why, 2 was called wrongly, 3 is not known: read the state, do not send it again.

## Which way does the connection go?

- Restricted SSH Host → your computer → HTTPS destination. Use `lyra host egress` on the Host and list the exact destination on the agent's Profile.
- Your computer → service on the SSH Host. Use `lyra host forward` on the computer.

Read `references/hosts.md` for both directions, commands, limits and recovery.

## Make this a skill

If nothing here is worth teaching another session, say so first and stop. Read the project's current rules, skills and scripts. Keep only what they do not already say and what the files still bear out. Leave out names, paths, numbers and secrets specific to this session.

Prefer improving an existing skill. Write the whole proposed folder in a temporary place, with a name and description in the header of `SKILL.md`. Hand it over with `lyra asset draft add <folder> --why "<what this helps with>"`. For a change, add `--changes <skill>`. For a revision, add `--to <draft> --said "<requested change>"`. Tell the person where to read it in Assets or with `lyra asset draft show <draft>`. Leave use and installation to the person.

## Find things

```sh
lyra search <text>
lyra project list
lyra workspace list
lyra workspace list --issue <integration>:<key>
lyra agent list
lyra terminal list
```

These print the rows of every connected Host. `lyra agent list` shows active work in this project, including the description from `agent spawn --description` or the first line of the task. Use `lyra agent list --all` for history and other projects. The last field shows how to send mail. A row of another Host says `host <id>`, and one about a session holds it in its command: give that id with `--host` to every command about that row.

To find the sessions working on an issue, run `lyra issue show <integration> <key>`. Use `--refresh` to read its current state. Use `lyra issue transitions <integration> <key>` for the Jira choices available now. The show command lists each linked workspace and the state of each agent session in it.

## Workspaces

A workspace can have its own worktree or share a folder with other workspaces in a folder group.

```sh
lyra project add <folder>
lyra workspace create <project> <name> --base <branch>
lyra workspace create <project>
lyra workspace create <folder-group> [<name>]
lyra workspace create <project> <name> --parent <workspace>
lyra workspace git <workspace>
lyra workspace memo <workspace>
lyra workspace memo <workspace> --from <new-file> --base <file-as-printed>
lyra workspace remove-check <workspace>
lyra workspace remove <workspace>
lyra workspace remove <workspace> --unlink
```

You know the work, so give the workspace its name: two to four English words in lower case joined by hyphens, first the verb that says what is done, then the thing it is done to: `fix-login-expiry`, `speed-up-search`, `add-order-csv-export`, `review-engine-locks`; not `task-1`, `login` or a sentence. In a repository it is also the branch's name. `workspace create <project>` with no name is for work that is not known yet: it makes the workspace under a temporary name, and Lyra renames it, and its branch if it has one, once, when the first session there has said what the work is. A folder group starts empty and shares its folder across workspaces.

A workspace's memo is one Markdown text a person writes beside the work, in 메모 of the side panel. Read it when the person speaks of the memo, and change it only when they ask. Keep it with `lyra workspace memo <workspace> > <file>` and give that file as `--base`: a memo changed since then is not written over, so read it again and put your change into the new text.

Run `remove-check` first and tell the person what would be lost. `--discard-changes`, `--discard-submodule-commits` and `--delete-branch` delete work: use them only when the person asked for exactly that.

## Agents and Profiles on a Host

To turn an agent or Profile on or off, use the first column of `profiles` on the chosen Host. Each detected program has a built-in Profile. Omit `--host` for this Host. For another Host, use its id from `lyra host list` throughout.

```sh
lyra agent profiles
lyra agent profiles --host <host>
lyra agent switch <profile> off --host <host>
lyra agent switch <profile> on --host <host>
lyra agent set '<json>' --host <host>
lyra agent copy <profile> <name> --host <host>
lyra agent remove <profile> --host <host>
lyra agent mode --host <host>
```

Check the row's `on` or `off` in the result. Switching off prevents new starts. Use `lyra agent stop` only to end a running session. Add `--previous <profile>` to `set` to edit. Removing a built-in Profile restores its defaults.

`mode` shows the Host default for new sessions. Give it a mode to change that default only when asked. Your own grant decides what you can do. `plan` only reads, `ask` waits for the person in the Inbox, and `auto-edit` and `bypass` apply changes directly. See `lyra changes list --host <host>` on the Host you changed.

## Roles

A role is a template for a session, apart from the Profile that runs it: when to use it, its instructions, what it may write and its usual Profile, model and effort. A session starts with a role or without one, and that changes nothing about whether it may start others.

```sh
lyra role list
lyra role set '<json>'
lyra role remove <role>
lyra agent spawn --role <role> --dir <folder> "<task>"
```

Add, change or remove a role only when the person asks.

## Sessions and terminals

```sh
lyra agent spawn --profile <profile> --name "<name>" "<task>"
lyra agent spawn --profile <profile> --project <project> --workspace <name> "<task>"
lyra agent rename <agent> "<name>"
lyra agent read <agent> --conversation --last 1
lyra agent read <agent> --conversation
lyra agent read <agent> --conversation --earlier 1
lyra agent read <agent> --screen
lyra agent send <agent> "<correction now>"
lyra agent send --after-turn <agent> "<more work when finished>"
lyra agent later <agent>
lyra agent later <agent> --minutes 60
lyra agent later <agent> --done
lyra agent later <agent> --off
lyra agent stop <agent>
lyra terminal open --dir <folder>
lyra terminal write <terminal> "<command>" --enter
lyra terminal read <terminal> --screen
lyra terminal close <terminal>
```

`--earlier 1` reads the conversation a session was in before it was cleared. Without `--profile` a spawn from a session runs on that session's own Profile. An agent you spawn from a Lyra session is a worker of yours and reports to you; with `--handoff` the new session belongs to the person and reports to nobody. Which of the two the person wants, lyra-orchestration says: read it before you start one. Type into, stop or close only what you started, unless the person names another.

A long task or message goes through standard input: give `-` in its place.

```sh
lyra agent spawn --profile <profile> --dir <folder> - < task.md
```

## Where it works and where it shows

Two things, asked apart. Where an agent works is its folder: `--project` and `--workspace`, or `--dir`; with none of them it works in your workspace. "The same place", "here", "같은 위치" and "여기서" mean where it works: leave all three out. Where it shows is the screen: with nothing said, a tab behind yours in your own tab group.

Split your pane only when the person says below, beside, to the right or split: "below" is `--beside down`, "beside" or "to the right" is `--beside right`.

```sh
lyra agent spawn --profile <profile> --beside down "<task>"
```

This one call starts the agent in your workspace and splits your own pane: do not look for your pane first. Every spawn says where the agent shows; a `warning:` line means the floating panel or no tab at all: tell the person.

To take a pane out of a split and keep it, `lyra tabs pop` makes it a tab of its own; `lyra tabs close-pane` takes it out of its tab group.

For a shell beside you, split your pane by hand. In `lyra tabs list`, your pane is the line that shows `agent:` or `shell:` with your `LYRA_TERMINAL`; its first three fields are the group, the tab and the pane.

```sh
lyra terminal open
lyra tabs split <group> <tab> <pane> down --shell <terminal>
```

## Room left

```sh
lyra usage
lyra --json usage
lyra status
lyra --json status
lyra status --host <host>
```

`lyra status` prints each Host's sessions by state, memory, processor, disks, workspace sizes and each agent program's 5-hour and weekly use per account. A limit that could not be read says why and has no number; do not guess one. For limits alone use `lyra usage`. Where a plugin offers usage, it replaces the programs' limits. A Host asks the person's computer for the shared budget. Read `usedUsd`, `limitUsd`, `leftUsd`, `usedPercent` and `atMs` in `lyra --json usage` or under `budget` in the status report. Count it once. If stale, check the reason before relying on it. An absent limit or a disconnected computer gives no balance. Before starting several sessions, pick the Host and program with room. `lyra mcp-server` offers the same as the read-only MCP tool `lyra_status`, for a program that reads tools rather than commands.

## What waits for the person

```sh
lyra inbox list
lyra notice list
```

Show the person what is asked. Only the person answers it, in the Inbox: `lyra inbox answer`, `lyra automation run-answer` and keys typed into a session that waits are refused from an agent, inside Lyra or outside, also when they told you the answer.

## Settings

```sh
lyra settings list
lyra settings set <key> <value>
lyra settings suggestions
lyra changes list
lyra problem list
lyra doctor
lyra doctor --host <host>
```

`lyra doctor` runs the environment checks the plugins list (a company build's), on this computer or the named Host, and prints each with what it saw.

`lyra plugin list` prints each plugin with where its program is and the commands it adds; a failed one with why and its last lines. A command a plugin added is typed after `lyra` by its name, `lyra plugin value <plugin>` prints what its program published last, and `lyra plugin reload <plugin>` starts its program again.

A change may wait for the person's yes in the Inbox. `lyra changes undo` takes one back.

`lyra problem` reads the problems the screen showed on this computer; `lyra problem show <number>` prints one with the engine's log lines before it; `lyra problem draft <number>` prints what a report would send, masked, and sends nothing.

## Assets

```sh
lyra asset list
lyra asset found
lyra asset import <folder>
lyra asset import <folder> --move
lyra asset import <file.md>
lyra asset import <settings.json>
lyra asset assign <name> --global
lyra asset assign <name> --this-host
lyra asset assign <name> --project <project> --chosen
lyra asset unassign <name> --project <project>
lyra asset check
lyra asset files <name>
lyra asset file <name> <path>
lyra asset check <name>
lyra asset checked <name>
lyra asset changes <name>
lyra asset update <name>
lyra asset copy <name> --to <host>
lyra asset copy <name> --from <host> --replace
lyra agent spawn --profile <profile> --asset <name> "<task>"
```

An asset is a skill Lyra keeps for agents on a Host, with where it came from and what it needs in its `lyra-asset.json`. `found` lists the skills in the agent programs' own folders that the list does not hold; `import` copies one in, and `--move` removes the original once the copy is whole. Ask the person before `--move`. An instruction is a `.md` file, named by the file; an MCP settings file (`.json` holding `mcpServers`) brings in each server as an asset of its own, leaving behind the values of its variables and headers, of its address's sign-in and query, and of a flag named like a token, key or secret, and naming each as a variable the Host must set; other arguments are kept as written. `--asset` gives an asset of the Host's list (a skill, an MCP server or an instruction) to a new session at start: Claude Code and OpenCode take every kind (OpenCode then starts on a private server of its own), Codex MCP servers and instructions; Antigravity takes every kind only after the person agrees, with `agree antigravity` (`--off` takes it back and removes the folder), that Lyra writes one folder of its own in its settings folder; ask the person before `agree`. Other programs, and Codex given a skill, refuse it. An assigned asset reaches every new session where it is assigned of a program that takes it, unless `--chosen`; the narrower assignment wins. `check` shows, a row per need, what each asset needs on the Host; a session is not started with an asset named at the spawn whose need is missing, and an assigned one is left out; `checked` prints the checks the Host kept of an asset, newest first. A skill brought in from a folder follows it: `list` says (newer) when the folder changed, `changes` lists the files that differ, and `update` takes them, keeping the asset's files before in its backup folder; ask the person before `update`. `copy` copies an asset from one Host's list into another's (this computer when `--from` or `--to` is left out); a different asset of the same name there is replaced only with `--replace`, which keeps the one there in its backup folder. Ask the person before `--replace`.

## More

- Issues, pull requests and automations: `references/issues-and-automations.md`
- Other machines: `references/hosts.md`
- A view of the Projects list arranged the person's way: `references/explorers.md`
- Looking at and working a web page in a browser tab: `references/browser.md`
