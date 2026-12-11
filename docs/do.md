# Running the work itself

[The pages](INDEX.md) - [what x3 is](../README.md)

## `x3 do`

```
x3 do <task> [-config <file>] [-root <dir>] [-with <flags>] [-set <name=value>] [-dry] [-out <file>]
x3 do -list [-config <file>]
```

**Catches:** the other half of the shell scripts. `x3 gate` took the ones that
**measure**; these are the ones that **act** — build, start the local services,
deploy to a server, prune the logs. Measured in a production repository: seven
scripts, 2 199 lines, and every one of them reimplementing the same four things —
run a command and check its exit, start a process without hanging on its output,
knock on an address until it answers, stop when something goes red.

A task is a list of steps, run **in order**, stopping at the first red. Order is
real here, unlike in the gate: step 3 runs the file step 2 sent. And a stop is
real too — a step that runs on top of a half-finished deployment moves the fault
away from its cause.

```yaml
do:
  stamp:
    format: "v{major}.{kloc}.{commits:0000}{dirty}"
    major: file:VERSION
    cache: _build/.kloc
  hosts:
    production:
      ssh: root@198.51.100.7
      port: 44
      key: ${USERPROFILE}/.ssh/deploy
      log: _build/remote.log
  tasks:
    - name: build
      say: a versioned build
      flags:
        - name: all
          say: the admin tools too
      steps:
        - say: the version this build carries
          set:
            version: stamp
        - say: panel
          run: go build -ldflags "-X main.version={version}" -o dist/panel ./cmd/panel
          env: { GOWORK: "off" }
        - say: admin
          when: all
          run: go build -o dist/admin ./cmd/admin
```

### One step does one thing

A step carries exactly one verb, and the verbs are:

| Verb | What it does |
|---|---|
| `run` | a command; `on: <host>` sends it to a machine instead |
| `send` | a local file to a host (`to:` names where) |
| `start` | a detached process; `log:` is where its output goes |
| `halt` | stops processes by name, and **counts** the ones that stopped |
| `alive` | measures that those processes are **up** — a start is not a measurement |
| `wait` | knocks on a URL or `host:port` until it answers |
| `prune` | trims a directory: `drop` goes entirely, `groups` keep their last `keeps` |
| `scan` | looks for files in directories: name matching `match`, body matching `find`, and **not** named in `except`. Exit 0 none, 1 some — so `want` asks either "is this here" or "is this gone" |
| `set` | a value — `stamp`, `file:<path>`, `line:<file>:<pattern>`, `env:<NAME>`, `now:<layout>` |
| `done` | ends the task **green**, here. A mode has its own end ("just stop the services"), and writing that end as a condition on every later step is a condition somebody forgets when they add the next one |
| `fail` | stops, and says why |
| `show` | prints a **section of a document**: `from`/`until` are patterns, `max` a ceiling (40 by default). A `from` that matches nothing is **red** — a section that was renamed would otherwise print as an empty one, and an empty urgent-work list reads as "nothing is urgent" |
| `block` | a group of steps in **one** ssh session on `on:` — each inner step still named, weighed and classified on its own |
| `print` | is the binary a host runs **the same** as this tree's, stamp aside? Writes `same` or `changed` into `into:` (see *Shipping only what changed*) |

`show` exists because the thing a session or a deployment has to read at its
start is usually **already written** in a document — the urgent list, the
deployment window, today's count. Every script that prints those is a second
copy of the document's structure, and it goes quiet the day a heading changes.
Measured in the pilot: a 212-line session-brief script, a third of it repeating
warnings that also lived in the project's own status file.

Two verbs in one step is a settings error, not a convenience: which of them ran
first cannot be read off the file, and which of them failed cannot be read off
the report. A step with no verb is worse — it shows up as "ran".

### `differs` — wait until an answer changes

A `run` step with `differs:` asks again until its answer is not the value it names (exit code `want`, output not empty). The proof that a host rebooted is not that it answers - a host still shutting down answers too (pilot, 2026-10-01: a 44 ms answer was taken for "back up") - but that the boot identity read before has changed:

```yaml
- say: this boot
  on: prod
  run: cat /proc/sys/kernel/random/boot_id
  into: boot
# ... the reboot ...
- say: a new boot
  on: prod
  run: cat /proc/sys/kernel/random/boot_id
  differs: "{boot}"
  into: newboot
  within: 480
  every: 5000
```

The old value answering ends red when `within` runs out (`still answered ... (the value read before)`), a host that never answers ends red with its last error, and a `differs` whose value was never read is red at once: an empty value would end the wait on the first answer. Measured by the `reboot wait control experiment` step, with a local command standing in for the host.

### The remote classifier: readings that were writes

A `psql` link reads when every `-c` / `-tAc` / `--command` query (quoted) starts each statement with `SELECT`, `WITH` or `SHOW`, holds no writing keyword (`INSERT`, `UPDATE`, `INTO`, `SET`, `FOR UPDATE`, ...) and no side-effect function (`setval`, `pg_terminate_backend`, advisory locks, ...), no backslash and no `$`, and psql has no `-o`/`-L`/`-f`. Destructive SQL never gets this far: the refuse list is read first. `reboot` no longer matches the file `reboot-required`. A host's `read:` list ADDS to the default list (it used to replace it); a host's `refuse:` list still replaces the default one, so a host can make a reading destructive but not a write. Measured by the `remote classifier control experiment` step: every writing arm stays write or destructive.

**`-tAc` goes through the same check (2026-10-02).** The default read list carried `psql … -tAc 'SELECT…'`, which looked only at the start of the query: `-tAc 'SELECT 1; UPDATE t SET a = 1'`, `setval(...)`, `nextval(...)`, `pg_terminate_backend(...)`, `SELECT … INTO` and `SELECT … FOR UPDATE` all classified as **reads**, and a read asks for no `write: true` - a write to a live database without permission. The pattern is gone; every `psql` query is weighed by the check above. **Adjacent quoted parts are one query:** the shell joins `'SELECT 1'' ; UPDATE t'` into `SELECT 1 ; UPDATE t`, and the engine itself writes an argument holding a single quote as `'a = '"'"'x'"'"''`; the parts are joined and the whole query is weighed, and an unquoted character stuck to the query makes it unreadable, so a write. Belt and braces: when in doubt, a write - it asks; a write taken for a read does not.

| Command | Before | After |
|---|---|---|
| `psql -tAc 'SELECT 1; UPDATE t SET a = 1'` | reads | writes |
| `psql -tAc "select setval('s', 1)"` | reads | writes |
| `psql -tAc 'SELECT * FROM t FOR UPDATE'` | reads | writes |
| `psql -tAc 'SELECT 1'' ; UPDATE t SET a = 1'` | reads | writes |
| `psql -c "SELECT 'x'; UPDATE t SET a = 1"` | writes in v0.291.0, reads in the unreleased `-c` check | writes |
| `psql -tAc "SELECT count(*) FROM t WHERE a = 'x;y'"` | reads | reads |

**A command run inside a link is a write (2026-10-02).** The read list looks at the start of a link only, so `echo "$(touch /tmp/x)"`, ``echo `touch /tmp/x` ``, `cat <(touch /tmp/x)` and `psql -c "SELECT 1" $(touch /tmp/x)` all classified as **reads** - the shell runs the inner command first, and nothing weighed it. A raw command line given with `-set command=...` is one argument and is passed on as written, so this was reachable from the command line. Now any command substitution, backtick, `${` or process substitution outside single quotes makes the link a write (inside double quotes they still run; inside single quotes they are text). `${NAME}` in a task is filled in by the engine from the local environment before the classifier reads it, so the remote side receives a literal. Measured by the same experiment step (five arms); with the check switched off the four writing arms go red.

| Command | Before | After |
|---|---|---|
| `echo "$(touch /tmp/x)"` | reads | writes |
| ``echo `touch /tmp/x` `` | reads | writes |
| `cat <(touch /tmp/x)` | reads | writes |
| `psql -c "SELECT 1" $(touch /tmp/x)` | reads | writes |
| `grep '$(x)' /etc/hosts` | reads | reads |

**Service readings with options and joined streams read (2026-10-07).** The `systemctl` pattern wanted the verb right after the command name, so an option in front of it (`-q`, `--quiet`, `--no-pager`, `--user`) turned a reading into a write, and `is-failed`, `is-system-running` and `get-default` were not listed. Joining one stream to another (`2>&1`, `>&2`, `2>&-`) wrote nothing, yet any `>` made the link a write - so the usual `journalctl … 2>&1 | tail` asked for `write: true`. Options in front of the verb are now allowed (dashed words only; an option whose value is a separate word, `-p Id show`, stays a write), the verb list stays closed, and a stream joined to a stream is ignored the way `/dev/null` already was. `>&file`, `2>&1>file`, `>`, `>>` and `tee` still write. Measured by the `remote classifier control experiment` step: one reading arm (five readings) and eight writing arms; with the engine from before this change the reading arm goes red.

| Command | Before | After |
|---|---|---|
| `systemctl -q is-active web` | writes | reads |
| `systemctl --no-pager status web` | writes | reads |
| `systemctl is-failed web` | writes | reads |
| `journalctl -u web -n 50 2>&1 \| tail -5` | writes | reads |
| `systemctl is-active web 2>&1 > /tmp/x` | writes | writes |
| `journalctl -u web 2>&1 \| tee /tmp/x` | writes | writes |
| `systemctl -q restart web` · `systemctl --now enable web` | writes | writes |

**A link that does nothing reads (2026-10-07).** `systemctl is-active` exits 3 on a dead unit, so a reading is written `… || true`; `true` was not a reading, and the chain asked for `write: true`. A link that is exactly `true` or `:` now reads. Measured by the examples above `Classify` (`internal/task/classify.go`); with the pattern removed the two reading examples go red.

| Command | Before | After |
|---|---|---|
| `systemctl is-active web \|\| true` · `… \|\| :` | writes | reads |
| `systemctl restart web \|\| true` · `… \|\| systemctl restart web` | writes | writes |
| `… \|\| : > /tmp/x` · `… \|\| true2` | writes | writes |

**A query plan reads (2026-12-09).** `psql -tAc "EXPLAIN SELECT 1"` was a write, so the plan of a slow query could not be taken on a live host without write permission. An `EXPLAIN` prefix (with `ANALYZE`, `VERBOSE` or a parenthesised option list) is now peeled off and the statement under it is weighed by the same check - with or without `ANALYZE`, since `ANALYZE` runs it. A plain session setting (`SET name = value`, `SET LOCAL name TO value`; not `role` or `session_authorization`) does not turn a reading into a write, and on its own reads nothing. Several `-c` of one call are weighed together: a `-c` holding only a setting or a trailing `\watch N` reads beside a reading. An escaped `\|` outside quotes no longer cuts a chain in two; an unclosed quote still hides no separator. Measured by the `remote classifier control experiment` step (three reading arms, four writing arms) and the examples above `question` and `links`; with the peeling switched off the reading arms go red.

| Command | Before | After |
|---|---|---|
| `psql -tAc "EXPLAIN SELECT 1"` | writes | reads |
| `psql -c "SET max_parallel_workers_per_gather = 0; EXPLAIN (ANALYZE, BUFFERS) SELECT …"` | writes | reads |
| `psql -c "SELECT …" -c '\watch 5'` | writes | reads |
| `ps aux \| grep -E a\|b` | writes | reads |
| `psql -c "EXPLAIN ANALYZE DELETE FROM t"` | destroys | destroys |
| `psql -c "EXPLAIN ANALYZE WITH x AS (UPDATE …) SELECT …"` · `psql -c "SET role = x; EXPLAIN SELECT 1"` | writes | writes |

### `-list` — which tasks exist, and which file declares each one

```
x3 do -list
```

```
clean-logs	3	tools/tasks.yaml	local log pruning
finish	7	tools/tasks.yaml	wrap up: gate, build, restart, verify
local	19	tools/tasks.yaml	local services: stop, build, start, knock
build	9	x3/tasks.yaml	a versioned build
deploy	59	x3/tasks.yaml	deployment to production
-- 13 task(s) in 2 file(s)
```

Name, step count, **declaring file**, and the task's own sentence. It runs
nothing, the same way [`x3 gate -regions`](config.md#x3-gate) prints verbs and runs
nothing, and for the same reason: a list somebody keeps by hand goes stale the
day the settings change, and the copy that goes stale is the one teaching every
new session.

The file column is not decoration. Tasks merge across `include`, so a project
may declare them in several files, and the merged settings no longer say where
each one was written. Measured in the pilot on 2026-09-20: thirteen tasks split
across two files, a reader who opened only one of them declared the other four
**undefined**, and that wrong claim was copied into three documents and into the
text every session opened with. Before this flag the only way to see the list was
to invent a name that does not exist and read the error:

```
x3 do: no task is called "..."; this configuration carries clean-logs, finish,
local, install, build, gate, suite, qa-clean, remote, deploy, health, session,
site-deploy
```

That line still exists, and it still counts the tasks — a misspelled name cannot
be corrected without seeing the list. What it cannot say is which file each one
came from, which is the question that was actually asked.

The trailing count says how many **files** the list came from. More than one is
worth knowing on its own: it is the shape in which a settings tree hides half of
itself from a reader who opens the obvious file.

### `block` — many remote steps, one session

`block` comes from a measurement, not a preference. Every `on:` step is a
**separate `ssh` process**, and one handshake costs **591 ms** (measured
2026-09-14 against the pilot's production host: three sequential calls, 1 773 ms
total). A deployment chain written as forty `on:` steps spends 24 seconds
waiting — and, worse, opens forty separate connections, each its own chance to
drop mid-chain and leave the server half-updated.

Connection multiplexing is not the answer: Windows' OpenSSH client does **not**
support `ControlMaster` — measured, `getsockname failed: Not a socket`, and the
connection dies, while the control run without multiplexing is green. The fix
had to be portable, so it lives in the engine rather than in an ssh option.

```yaml
- say: update chain
  on: production
  write: true
  block:
    - say: services stop
      run: systemctl stop app-api app-worker
    - say: binaries move into place
      run: mv /opt/app/bin/server.new /opt/app/bin/server
    - say: health
      run: curl -fsS http://127.0.0.1:8080/
```

**A block is not a script**, and the difference is exactly where the engine keeps
looking:

- every inner step is **named in the settings** and weighed on its own — `want`,
  `says`, `not` and `keep` all hold inside a block
- every inner command is **classified separately**, so a destructive line cannot
  hide inside one, and a block that changes anything still has to say
  `write: true`
- the report carries the inner results under `steps:`, so "where did it stop" is
  **read off the report**, not guessed from a log

The chain stops at the first red, the same rule the outer loop follows. `set -e`
is deliberately **not** used: it would kill the session without telling anyone
the exit code, and the report needs that code. Each step is followed by a marker
line carrying its index and status. The marker is **random per run** — a fixed
one would be taken for a step boundary the day some command prints it.

A step whose marker never arrives **did not run**, and is reported that way.
That is how a dropped connection is told apart from a step that failed: the
first ends the session with steps still unreported, the second names its own
exit code.

Inside a block the verb is `run`, and an inner step names no `on:`, `dir:` or
`env:` — the session belongs to the block, and in a remote shell `cd` and an
assignment are simply commands.

### A flag nobody declared is named, not swallowed

`-with all,now` raises flags, and a task only accepts flags it **declares**.
Measured: a runner that accepts anything turns a misspelled flag into a silent
skip — the run is not red, it is the **wrong work**, finished green. The same
measurement is why `when:` and `unless:` write their condition into the report
when a step is skipped.

`-set name=value` hands the task a value it reads as `{name}`, so a task can take
the command or the target it acts on without a flag name being invented for each
one. A step that writes the same name overrides it. Like a flag, a value the task
takes is **declared**, under `takes:` — see the next section.

A condition is a flag name, a flag name behind `!`, or a comparison — `{waiting}
> 0`, `{env} == production`. Both sides are numbers when both parse as numbers,
so an hour gate does not fall back to alphabetical order at nine and ten.

### A command that changes something on a live machine

Remote commands are **classified** before they leave: reads go, writes need
`write: true` on the step, and destructive ones do not go at all.

```yaml
- say: is it up
  on: production
  run: systemctl status app-panel      # reads, goes
- say: restart it
  on: production
  write: true
  run: systemctl restart app-panel     # writes, declared
```

The engine carries the lists, so a project that declares no `read:`/`refuse:` of
its own still gets the classification; a host's `read:` adds to
the default list and its `refuse:` replaces it. The default for an unknown command is **writes**, never reads — a gate with
a hole in it is worse than no gate, because a list that does not name a command
would otherwise wave every new one through. Each link of a chain is weighed on
its own, a redirection makes a reading command a writing one, and quotes are not
separators: `psql -tAc 'SELECT … WHERE at > now()'` is one link, and it reads.

A pattern in these lists is wrong in **two directions**, and both were measured
on 2026-09-14 while the pilot's deployment chain moved into settings:

| The pattern | What was wrong | Which way it fails |
|---|---|---|
| `^curl\s+(-[sSILk]+…` | no `f` flag, so `curl -fsS …/health` — the most common health probe there is — classified as **writes** | a **blindness**: the gate stops work that was only ever reading |
| `^ip\s+(addr\|route)\b` | any `ip route` line matched, `ip route replace default via …` included | a **hole**: the command that changes a machine's egress address never reached the gate |
| no `strings` in the list | reading a version out of a deployed binary classified as **writes** | a blindness |
| `>` anywhere means writes | `strings … 2>/dev/null \| grep …` counted as a redirection | a blindness — `/dev/null` is not a file, it is a bin, and writing to it writes nothing |

The second is the dangerous one, and the shape of the repair is the lesson: the
verb is now **required** (`show`, `list`, `get`, or nothing at all), because a
family name says what a command is *about*, never what it *does to* the machine.
A blindness costs a turn; a hole costs the thing the gate exists for.

### What was measured into these steps

Four of the rules above are not design, they are repairs:

- **`start` writes to a file, never to the caller's pipe.** A process whose
  output is piped back keeps the pipe open as long as it lives, and the script
  that started it never returns. Same start, own file handles: 0,03 s.
- **`halt` counts.** A turn that restarted only the front end left the process
  doing the actual work on a 22-hour-old build; the symptom read "I restarted it
  and nothing changed".
- **`wait` knocks, it does not sleep.** A fixed wait either wastes time or
  returns early, and a process that dies in its third second looks alive to a
  listing taken at the second.
- **`env:` belongs to the step, not the run.** A build step leaving `GOWORK=off`
  behind was inherited by the check that ran next; the check could not see half
  the tree and five services never started.
- **A shield that cannot see where it looks is not a shield.** `scan` refuses a
  directory that is not there (exit 2) instead of walking past it. Measured: two
  paths went stale after a move, the scan skipped them silently, and the check
  said "passed" while checking nothing — the exact thing it existed to prevent.

### A name nobody assigned is never a value

`{name}` used to stay **as written** when nothing had assigned it, and the
literal text then behaved like a value. Measured twice in a production
repository:

1. A step that reads a number was skipped, its `into:` never ran, and
   `when: '{window} > 0'` compared the text `{window}` with `0` — `{` sorts after
   `0`, so the condition held and a normal deployment ran the recovery branch.
   The project patched it with an extra flag in the condition.
2. A guard `unless: '{company} && {code} && ...'` was meant to stop a deleting
   task run with no values. Nothing was given, the literal text counted as
   "given", the guard did not fire, and the next step ran
   `admin ... -company {company}` **on the production host** — the remote binary
   refused the flag value; nothing read or wrote. The same week an `into:`
   target was renamed to a typo and the task still ran.

Three rules close it, each a separate line of defence:

| | Rule | When |
|---|---|---|
| **a** | A condition atom that reads an unassigned name **does not hold** — a bare `{x}`, and a comparison too (`{w} < 5` on an empty text would still say yes). `!{x}` holds: "was it not given" is how an optional value is asked about. The run does **not** stop here; `&&` and `||` still short-circuit, so `restore && {company}` never reads `{company}` unless `restore` is up. | while running |
| **b** | A step whose command, file, path, value or environment still carries an unassigned `{name}` **does not run**. It is red, the run stops (`keep` cannot override it: the step did not run), and the note names the variable: `not run: {company} was never given or assigned, and the step would have run with the literal text`. `run` (local or `on:`), `send`/`to`, `start`, `block`, `set`, `prune`, `wait`, `scan`, `show` — all of them. Messages (`fail`, `done`) and conditions are not commands and are left to rule **a**. | before each step |
| **c** | Every `{name}` the task reads must have a **source**: a `set:` key, an `into:` or `code:` of one of its steps, or a `takes:` entry. A name with none is named, for **every** task at once, when the configuration loads — before the first step of anything, and by `x3 do -list` too. `-set` of a name the task does not declare is refused the same way an undeclared flag is. | when loading |

```yaml
- name: purge
  flags:
    - name: execute
      say: delete for real
  takes:
    - name: company
      say: the company to act on
    - name: fp
      say: the fingerprint of the dry run
  steps:
    - say: values given?
      unless: '{company}'          # rule a: unassigned -> does not hold -> the guard fires
      fail: 'missing: -set company=<id>'
    - say: fingerprint given?
      when: execute
      unless: '{fp}'
      fail: 'missing: -set fp=<print>'
    - say: delete
      when: execute
      on: production
      write: true
      run: admin purge -company {company} -execute {fp}   # rule b: never with the literal text
```

A rule-**c** refusal reads:

```
x3 do: x3.yaml: "do" section: task "window" reads {opens}; task "wipe" reads {company},
which no step assigns (set, into, code) and no "takes" declares; a name with no
source can only run with its literal text
```

**Why "unassigned = does not hold" and not "stop the run".** Option two stops at
the first condition that reads an unassigned name. In the first incident that
turns a normal deployment into a red one at the recovery step, after the work was
done; the project's own patch (an extra flag in the condition) is exactly rule
**a**: the branch does not run. And an optional `-set` can only be asked about as
`unless: '{x}'` — stopping there would make every optional value mandatory.
Stopping is rule **b**'s job, at the command, where the literal text would do harm.

**`-dry`.** A dry run executes nothing, so a step's `into:`/`code:` is never
written. Rule **b** does not count a name that a step **already passed in this
dry run** would have written — the note keeps `{commit}` and the run goes on;
a build's `-dry` would otherwise end red at the first step that reads its own
stamp. A condition on such a value does not hold in a dry run (rule **a**): the
dry run says the step was skipped, and why.

**What it does not do.** A safety gate written as a condition (`when:
'{active} > 0'` then `fail:`) passes when its producer never ran, instead of
holding by accident as it did before. Give the producer and the gate the same
condition, so they run together.

Measured by inline examples on `holds`, `Run`, `unassigned`, `Load`, `Accept`
and `missing` in `internal/task` (the two incidents in small form, a remote, a
send, a block and a local command that must not run, a typo'd `into:`, an
undeclared `-set`). Control arms: each of the four rules switched off once turns
its examples red (rule a: 6, rule b: 4, rule c: 1, `-set` declaration: 2, the
dry-run exception: 2), then
green again with the rule back.

### Reading a value out of a machine, and deciding on it

`into:` puts a step's output into a name, `code:` puts its exit code there, and
`keep: true` lets the task go on past a red so the next step can act on what
happened:

```yaml
- say: update
  on: production
  write: true
  run: bash /root/update.sh
  code: updated
  keep: true
- say: roll back if it failed
  when: '{updated} > 0'
  on: production
  write: true
  run: bash /root/rollback.sh
```

The same three fields are how a deployment gate reads a live number — the hours
a company takes calls in, the calls running right now — and stops on it, instead
of holding a copy of those numbers in the settings where they go stale.

### The report carries no secret

A value whose name matches `dsn`, `pass`, `secret`, `token` or `key` (any case)
is used for real inside the run — `{DB_DSN}` reaches the command whole — but
**nothing that leaves the run carries it**: the report's `values:` says `(set)`
or `(empty)`, and the value is darkened to `(set)` wherever it shows up in a
step's answer (`said`), a `-dry` note, an error note or a screen line. A
credential in an address is darkened even under a harmless name: a `mirror`
holding a connection string keeps it, with the password between the `:` and
the `@` replaced by `***`. Values shorter than four characters are hidden
in `values:` by name but not searched for in free text, where they would match
every line.

```
$ x3 do leak -config internal/task/testdata/secret/x3.yaml -dry
== a command whose answer repeats the secret    (0 ms) - dry: go version (set)
```

Measured on a pilot (2026-10-03): the step note already wrote `(set)`, while the
report printed the connection string with its password under `values:` — into
the `-out` file and from there into a log. Experiment `task report secret
control experiment` weighs the screen, the `-dry` note and the written report;
the binary before the change printed the fake value in all three.

### Many hosts, one after the other

**What it catches:** a deployment to several machines that could only be written
once per machine, a secret that reached a remote file through the command line,
and a temporary opening whose closing was left to memory. Measured in a pilot
(2026-12-01): two name servers were set up by hand with one-off ssh commands,
because a task knew one host.

| Field | Where | What it does |
|---|---|---|
| `over: [a, b]` | task | runs **all** steps on `a`, then on `b`; `on: '{host}'` names the current one. A red host stops the run, and the next is reported `not reached` |
| `vars:` | host | the host's own values, opened as `{name}` under `over`. Every host of `over` carries the same names, or the settings do not load |
| `feed:` | `run` step | text sent to the command's **stdin**, `{name}` opened. It reaches neither the command line nor the host log, and a dry run says only `< feed, N line(s), not shown`. On a host every line is weighed against the destructive list: `bash -s` and `psql` read it as commands |
| `pick:` | `run` step with `into` | the first capture group of the first matching output line; no match is red |
| `always: true` | step | runs after the task stopped (red or `done`) and does not change why it stopped |

```yaml
do:
  hosts:
    ns-1: {ssh: ns-1, vars: {hour: '03'}}
    ns-2: {ssh: ns-2, vars: {hour: '05'}}
    control: {ssh: deploy@192.0.2.10}
  tasks:
    - name: ns-deploy
      over: [ns-1, ns-2]
      steps:
        - say: secret
          on: control
          write: true
          run: admin issue-secret {host}
          pick: '^SECRET=(\S+)$'
          into: ns_secret          # a secret name: the answer is not printed
        - say: env file
          on: '{host}'
          write: true
          feed: "NAME={host}\nSECRET={ns_secret}\n"
          run: umask 027 && cat > /etc/ns/env.new && chgrp ns /etc/ns/env.new && mv /etc/ns/env.new /etc/ns/env
        - say: open the admin port to me
          on: '{host}'
          write: true
          run: ufw allow from {me} to any port 8053 proto tcp
        # ... the work ...
        - say: close it, whatever happened
          always: true
          on: '{host}'
          write: true
          run: ufw delete allow from {me} to any port 8053 proto tcp
```

Each host starts from the values given on the command line plus its own `vars`:
a value read on `ns-1` is not there on `ns-2`, so a skipped step can never reuse
the first host's secret. An answer read `into` a secret-looking name is not
printed at all, because darkening works by recognising the value and the value
is assigned after the lines are printed. A check after the deployment is an
ordinary local `run` with `says:` (`nslookup -class=chaos -type=txt id.server
{address}` says the server's name). Experiment `task fleet control experiment`
(nine arms): with the per-host stop, the vars, the always run, the secret
quiet, the empty-pick red, the feed note and the feed weighing switched off in
turn, seven arms go red; the two left need fields the engine before this change
refused to load.

### A task list that lives on disk

**What it catches:** a new directory that the build, send, unit and health
steps skip in silence, because the list of directories was typed into the task
file. Measured in one production repository (2026-10-07): 56 task lines and 4
profile lines were written once per application, and nothing turned red when a
third application appeared.

Two writings, both opened when the settings are loaded, before anything runs:

**`each: {dirs: <glob>, has: <glob>}` on a step** writes the step once per
matching directory — the same field, the same `has` filter and the same law as
on a gate step (see *Each*). `{each}` opens to the directory, `{each|base}` to
its last part. `{each|verb}` is refused here: a region verb belongs to the
gate's region map, which a task does not read, and quietly falling back to the
directory name would give the wrong name in a project that maps verbs.

**`{list:<glob>|<form>[|<separator>]}` inside a step** opens one item per
matching directory; in the form, `{*}` is what the glob's one star caught. As a
whole list item, every directory is an item of its own; inside a string, the
items are joined by the separator, a space when none is written.

```yaml
do:
  tasks:
    - name: ship
      steps:
        - say: build {each|base}
          each: {dirs: apps/*, has: 'worker/*.go'}
          run: [go, build, -o, 'dist/app-{each|base}', './{each}/worker']
        - say: vet
          run: [go, vet, '{list:apps/*/worker|./apps/{*}/worker}']
        - say: send app-{each|base}
          each: {dirs: apps/*, has: 'worker/*.go'}
          on: prod
          send: dist/app-{each|base}
          to: /opt/bin/app-{each|base}.new
        - say: health
          on: prod
          run: 'systemctl is-active web {list:apps/*/worker|vt-app-{*}}'
        - say: swap
          on: prod
          write: true
          run: 'cd /opt/bin && {list:apps/*/worker|mv -f app-{*}.new app-{*}|; }'
```

With `apps/alpha` and `apps/beta` holding a worker, `x3 do ship -dry` prints
two builds and `is-active web vt-app-alpha vt-app-beta`; plant `apps/gamma`
and, with no line edited, every step names it:

```
== build gamma    (0 ms) - dry: go build -o dist/app-gamma ./apps/gamma/worker
== vet    (0 ms) - dry: go vet ./apps/alpha/worker ./apps/beta/worker ./apps/gamma/worker
== send app-gamma    (0 ms) - dry: scp -o BatchMode=yes dist/app-gamma deploy@192.0.2.1:/opt/bin/app-gamma.new
== health    (0 ms) - dry: ssh ... systemctl is-active web vt-app-alpha vt-app-beta vt-app-gamma
```

The same token fills a **profile `with` list** from the tree, so a rule built
once per item gains an item when a directory appears:

```yaml
profile:
  with:
    migrations: ['{list:apps/*/core/migrations|apps/{*}/core/migrations}']
```

Refused at load, exit 2 — an empty opening is a silent hole, never an empty list:

```
{list:services/*|vt-{*}}: "services/*" matches no directory; a list opened from nothing is a silent empty list
step "build": each.dirs "services/*" matches no directory
"{list:apps/*/worker|vt-app}": the form "vt-app" does not say {*}; every directory would write the same item
"{list:apps/*/*|{*}}": the glob "apps/*/*" must carry one star; {*} names what that one star caught
"{list:apps/*|a-{*}|, }" is a whole list item, where every directory is an item of its own; a separator joins only inside a string
step "build": {each|verb} names a region verb, which only gate steps know; write {each|base} or {each}
```

⛔ **Opened once, at load.** The merged settings are remembered for the run, and
a glob read twice in one section is matched once. A section without the token
or an `each` keeps its bytes. The read record keeps the opened section's
digest, so a planted directory changes it and a remembered result that read the
section falls. Measured on a three-directory task, 30 runs each: 47-51 ms with
the tokens, 45 ms written by hand; the two `-out` reports are identical apart
from the timings. The glob is read against the directory the root settings
file sits in, as `each.dirs` is.

⛔ **Directories only.** Like `each.dirs`, the glob names directories; a file
beside them (`apps/README.md`) is not an application. Experiment `list on disk
control experiment` plants the trees: two directories (a third without a worker
stays out), a planted third in build, send, unit, health and the whole-item
list, an empty list, an empty `each`, a broken token, and a region verb. With
the opening capped at two directories the five planted-third arms go red; with
the empty-match refusal removed the empty-list arm exits 0 and goes red.

### Shipping only what changed: `print`, `live`, `measure`, `in`

**What it catches:** a deployment that replaces and restarts **every** binary,
the ones whose code did not change too, because every build carries a version
and commit stamp and two stamped builds are never the same bytes. Measured in a
pilot (2026-12-01): nineteen binaries replaced and restarted on each deployment;
a restart cuts the telephone call and the message stream that were running
through an unchanged process. The user's question: "why is something that did
not change updated?"

| Field | Where | What it does |
|---|---|---|
| `print: [files]` | step (verb) | the **print** of a binary: the sha256 of the listed local files. One file: its own sha256 (checkable with `sha256sum`); several: the sha256 of their sums, line by line. List the **unstamped** build of the binary, plus anything whose change must restart it (its service unit) |
| `live: <path>` | with `print` | the file the host runs **today**; its ledger is `<live>.x3print` beside it |
| `print` + `send` | `send` step | after the copy, appends `<sha256 of the sent file> <print>` to the ledger |
| `measure: true` | local `run` | runs in a **dry run** too: the step whose output a dry run decides on (the unstamped build) |
| `a in b` / `a !in b` | condition | every comma item of `a` is (is not) among those of `b`; an empty `a` is in nothing |

The `print` verb asks the host `sha256sum <live>` and reads the ledger, then
says `same` (the running file is recorded with this print), or `changed` with
the reason: nothing runs there yet, the running file was never recorded (the
first shipment with prints, or a file changed by hand), or the recorded print
differs. **Unknown is `changed`**: a wrong "changed" costs one restart, a wrong
"same" leaves old code running. The ledger is read through the running file's
own sha256, so a rollback to a previous binary finds that binary's line and a
hand-copied file finds none — no "same" is ever taken from a file name. The
remote command is a reading and still goes through the classifier; `print`
runs in a dry run, which is how `-dry` can list what would change.

```yaml
- say: unstamped builds
  measure: true
  run: [go, build, -trimpath, -buildvcs=false, -ldflags, '-s -w', -o, dist/print/web, ./cmd/web]
- say: web — same as production?
  on: production
  print: [dist/print/web, deploy/web.service]
  live: /opt/app/bin/web
  into: state_web
- say: only what was asked for
  when: 'web !in {only}'            # an unassigned {only} holds nothing: no selection, no hold
  set: {state_web: held}
- say: build web
  when: '{state_web} == changed'
  run: [go, build, -trimpath, -ldflags, '-s -w -X main.version={version}', -o, dist/web, ./cmd/web]
- say: send web
  when: '{state_web} == changed'
  on: production
  send: dist/web
  to: /opt/app/bin/web.new
  print: [dist/print/web, deploy/web.service]
  live: /opt/app/bin/web
- say: swap and restart only what changed
  on: production
  write: true
  run: cd /opt/app/bin && if [ {state_web} = changed ]; then mv -f web.new web && systemctl restart web; fi
```

`-dry` on that task prints `web — same as production? - same: print 1a2b3c4d5e6f`
or `changed: print 9f8e7d6c5b4a -> 1a2b3c4d5e6f`, and every later step says
whether it would run. `says: same` on a `print` step turns a changed binary red,
which is how a "nothing in production is behind" check is written.

**Why the unstamped build and not the stamped binary.** A stamp is the point of a
stamped build, so the bytes of two of them always differ; masking the stamp in
place is fragile (`-X` values move the layout, `-trimpath` drops `-ldflags` from
the build info). The unstamped build (`-buildvcs=false`, no `-X`) of the same
source is the same bytes every time: measured in the pilot, thirteen service
binaries built twice gave thirteen identical sums; a one-line change in one
application package changed exactly the two binaries that link it (the
application's own carrier and the panel) and left the other two measured the same.

**What it does not do.** A change that is in neither the binary nor a listed
file (an environment file read at start) is not in the print; list such a file
in `print` if its change must restart the service. The swap and the restart stay
the task's own steps — the engine says what changed, the task says what a change
means.

Measured by inline examples on `fingerprint`, `verdict`, `Ledger`, `check`,
`holds` and `weigh` in `internal/task`. Control arms: the "same" branch of
`verdict` answered `changed` (2 examples red) and `in` answered as `!in` (5 red:
four on `weigh`, one on `holds`); both green again with the code back.

<!-- x3-dist version=v0.396.0 capabilities=69440209e5b20c40981d98a98fd532d1548c5758a2442cb9d70757b5f06eba3c template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
