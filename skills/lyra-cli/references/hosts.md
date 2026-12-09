# Other machines

```sh
lyra host list
lyra host connect <host>
lyra --host <host> agent programs
lyra --host <host> project list
lyra --host <host> terminal open --dir <folder>
lyra terminal send-file <terminal> <file> --host <host>
```

- Inside a Host (a WSL distribution or a server) `lyra host list` prints the Hosts of the computer that Host is linked to: the line ending `this Host` is the machine you are on, and `--host computer` is that computer.
- A folder belongs to its Host: give a path as that Host writes it.
- `lyra --host <host> agent spawn` typed in a workspace, with no `--dir`, makes a new workspace of the same project on that Host, from your branch or `--base`, and starts the agent in it. A project that is not there is refused with the `project clone` line that puts it there.
- A login may ask the person for a password or a code. Let them answer in Lyra; never ask for it in the chat.
- `lyra host add ssh` and `lyra host add wsl` install Lyra's engine there. Run them only when the person asked for that machine.
- When a Host is away, its agents and terminals go on there. Do not start them again somewhere else.
- The Lyra skills of a Host: `lyra --host <host> skills list`.
