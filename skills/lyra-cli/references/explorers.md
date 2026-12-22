# Explorers: one more view of the Projects list

When the person asks for their workspaces "grouped by", "only those with", "sorted by" or "as a list of", write a definition file and add it. The Projects list's switch then offers it on every open screen.

```sh
lyra explorer list
lyra explorer show <explorer>
lyra explorer add <file> --name <name> --icon <icon>
lyra explorer replace <explorer> <file>
lyra explorer remove <explorer>
```

The file is one JSON object. Every part may be left out.

For example, workspaces that have an issue, grouped by issue and then project: `{"levels": ["issue", "project"], "filter": {"withIssue": true}, "order": "urgent", "fields": ["branch", "pull"], "children": true}`

- `levels`: the grouping from the outside in, at most three of `host`, `project`, `issue`, `state` (the most urgent state among a workspace's sessions), `pull` (the state of the branch's pull request). None gives one flat list of workspaces.
- `filter`: `projects` and `hosts` by id or name; `withIssue` and `withSessions` take `true` (only those with) or `false` (only those without); a session a reboot cut off counts as one.
- `order`: `own` (the order the person gave the list), `name`, `recent` or `urgent` (what waits for the person first).
- `fields`: what each workspace's row shows beside its name: `branch`, `issue`, `pull`, `host`, `project`.
- `children`: `true` draws a worktree under the folder group's workspace it was made from.
- `sessions`: `false` leaves the sessions out.

The explorers are kept by the person's computer: inside another Host (a WSL distribution or a server), add `--host computer` to each of these commands.

A word Lyra does not know is refused and nothing is kept: fix the file and add it again. To change an explorer, print it with `show`, edit the file and `replace` it. Remove one only when the person asked.
