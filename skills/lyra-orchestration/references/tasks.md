# A list of tasks that wait for each other

Lyra keeps the list, so it outlives your context and a restart. It starts nothing by itself: you do.

```sh
lyra orchestration task create "<first task>" --goal "<what the whole job is for>"
lyra orchestration task create "<next task>" --after t1
lyra orchestration task create "<question for the person>" --gate --choice yes --choice no
lyra orchestration task list --ready
lyra orchestration task update t1 --state started --agent <agent>
lyra orchestration task update t1 --state done
lyra orchestration task update t1 --state failed --note "<reason>"
lyra orchestration task update --end done --note "<result>"
```

1. Create the tasks, then start a worker for each one `--ready` prints, and mark it started.
2. End your turn. On each report: check the work, mark the task, list `--ready` again, start what is new.
3. A report changes no task. Mark it done only after you checked it.
4. A failed task blocks what comes after it. Set it back with `--state waiting` to try again.
5. A gate is decided by the person: ask, then set it done with the answer as `--note`.

After your context was compacted or you were restarted, run `lyra orchestration task list` and `lyra agent list` first.
