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
- `lyra --host <host> agent spawn` typed in a workspace, with no `--dir`, opens the same workspace name and branch in that project on the other Host. A new branch starts from `--base` or the branch fetched from `origin`. Uncommitted changes stay on their Host. A project that is not there is refused with the `project clone` line that puts it there.
- A login may ask the person for a password or a code. Let them answer in Lyra; never ask for it in the chat.
- `lyra host add ssh` and `lyra host add wsl` install Lyra's engine there. Run them only when the person asked for that machine.
- On a Windows PC with a WSL Host, `lyra host add ssh` adds the Host to the computer with the Windows SSH configuration, also when typed inside the distribution. `ssh <name>` inside reads the distribution's own configuration: `lyra host ssh-share` lists the Windows names it lacks, and `--write` writes them there (names only, no keys) only when the person asked.
- When a Host is away, its agents and terminals go on there. Do not start them again somewhere else.
- The Lyra skills of a Host: `lyra --host <host> skills list`.

## Reaching out from a restricted Host through your computer (egress)

Suppose an agent on the Ubuntu SSH Host `docker2` needs an HTTPS gateway only the Windows computer can reach. Windows must have connected to that Host in Lyra. The last computer to connect supplies the route. Keep the real HTTPS URL and certificate checks.

Run on the SSH Host. Replace `build` with the first column of the intended Profile and use the exact destination the person requested.

```sh
lyra host list
lyra agent profiles
lyra host egress
lyra host egress add build gateway.example:443
lyra host egress
```

From Windows, prefix each Profile or egress command with the Host selection, for example `lyra --host docker2 host egress add build gateway.example:443` if `docker2` is its id. From the Host, `lyra --host computer host egress` shows what the computer serves. Keep edits on the SSH Host.

- Check `listed` for the Profile and destination and wait for `state ready`. This confirms the route. Verify the actual request in a newly launched Lyra agent of that Profile. A running process cannot gain proxy variables. A reconnect alone needs no restart.
- Use one exact host and port per add, without a scheme, path or wildcard. A Profile with its own HTTPS proxy variable conflicts. Undo with `lyra host egress remove build gateway.example:443`. An empty list disables egress for that Profile.
- Lyra sets `HTTPS_PROXY` and `https_proxy` for these agents, and `NO_PROXY` and `no_proxy` to `127.0.0.1,localhost,::1`. Never print or copy the proxy URL. A plain shell, a Profile's shell shortcut and an unsaved trial get no route.
- The client must use authenticated HTTP CONNECT, for example a proxy-aware HTTPS client or Git over HTTPS. Git over SSH, plain HTTP requests and raw TCP do not use this route automatically. Other CONNECT destinations follow the Host engine's usual network settings.

Read the reason and recent `refused` rows with `lyra host egress`. For 503, reconnect from the computer (`computer-not-connected`), check SSH forwarding permission (`egress-forward-refused`) or update the computer's engine (`computer-update-needed`). For 407 check that the client uses the agent's proxy credentials. For 502 check destination access from the machine making the connection.

## Opening a Host's port on your computer (forward)

To visit a service listening on the SSH Host's loopback port 3000 at 127.0.0.1:8080 on Windows, run these on the computer. A remote Host cannot change forwards with `--host computer`. The forward survives reconnects. To undo it, give the original Host port.

```sh
lyra host forward docker2 3000 --local 8080
lyra host forwards docker2
lyra host unforward docker2 3000
```
