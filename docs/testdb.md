# A fresh database for this run

[The pages](INDEX.md) - [what x3 is](../README.md)

## `x3 testdb`

**What it catches:** tests that serialise on one shared database, and tests that
pay for the migrations every time. `x3 testdb` gives a run its own PostgreSQL
database by **cloning a prepared template**, hands the command a DSN through the
environment, and drops the database when the command is done.

```
x3 testdb create [-config <file>] [-show-dsn]
x3 testdb drop   [-config <file>] (-name <database> | -stale)
x3 testdb list   [-config <file>] [-stale]
x3 testdb prune  [-config <file>]
x3 testdb run    [-config <file>] [-keep] -- <command> [args...]
```

`create` prints the **name** of the copy on stdout, one line and nothing else,
and on stderr the variable a run would fill - never the connection string. That
string carries the admin password, and a command run by an agent lands in the
agent's transcript word for word. `-show-dsn` prints it in place of the name,
for the one who asks by name:

```
$ x3 testdb create
apptest_tmpsxi_539fcd30
x3 testdb: created apptest_tmpsxi_539fcd30 in 243ms; its connection string is not shown - `x3 testdb run -- <command>` starts a program with it in X3_TESTDB_DSN, -show-dsn prints it
```

`run` is the shape most projects want - and the way to start a server against a
copy: one process, a fresh database, the DSN handed over in the environment and
printed nowhere, automatic cleanup; `-keep` leaves it behind, for the sweep to
collect.

`run` returns the command's own exit code, with one exception: a runner that
announces it found nothing to run does not make a green. The sentences and the
command lines they are looked for in are the `live.blind` block `x3 guard`
documents, read from the same configuration file, and the reason is the same - `go test -run <pattern>` exits **0** when the pattern
matches nothing.

**Every `create` and `run` sweeps first.** The leak is not in the cleanup a run
does — it is where that cleanup never happens: a killed process (a cancelled
gate, a closed worker tree) says nothing more, and only the *next* run can see
what it left. So the next run drops everything past `maxAgeMinutes` and prints
how many. There is no switch: a sweep that can be turned off goes back to piling
up on the day it is. It costs one `pg_database` query, about 50 ms against the
~3 s a create takes.

**A database a session holds is retried, named, and stepped past.** `DROP
DATABASE ... WITH (FORCE)` ends every session on the database — but a role that
is not a superuser (nor a member of `pg_signal_backend`) cannot end a
superuser's session, and the server's own autovacuum worker runs as one. A
freshly cloned database being vacuumed for a moment was enough to answer
`permission denied to terminate process (SQLSTATE 42501)`. On 42501 the drop is
tried again **without** `FORCE`, which lets the server cancel its autovacuum
itself, and both are repeated with a growing pause (0.5 s, doubling, five tries).
A database still held after that is reported with **who holds it**, and the
sweep goes on to the rest instead of stopping at the first one:

```text
x3 testdb: dropped apptest_toijq5_cccc0003 (age 3h1m34s)
x3 testdb: cannot drop apptest_toijq5_bbbb0002 after 5 tries, a session held it (SQLSTATE 42501 or 55006): ... (SQLSTATE 55006); connected now: pid 179240 postgres (-, psql)
```

The exit code stays 2 when anything could not be dropped; the role and kind of
each connected session come from `pg_stat_activity` (a kind the admin role may not
read prints `-`). Whether the role should be allowed to end other roles' sessions
is the project's decision, not the engine's: `GRANT pg_signal_backend` makes the
first `FORCE` succeed.

**The cleanup belongs to the run, not to one exit path.** Once the database is
up, every way out carries it: the command passed, the command failed, the
command never started at all. Written per path, the obligation is forgotten by
the path added next — and the database that stays is invisible until someone
looks. The line the run prints is not read off the error either, because a run
can report a failure and still have closed cleanly:

| The run says | What happened |
|---|---|
| `created and dropped` | the database is gone, whatever the command's exit code was |
| `kept` | `-keep` was given, and `drop -stale` collects it later |
| `left behind` | the drop itself failed — this one really is still on the server |

`list` without `-stale` shows **every** database carrying the prefix, with its
age, so a leftover is visible immediately; `maxAgeMinutes` only decides which of
them `-stale` will collect.

### Two invariants

**Speed.** Measured on PostgreSQL 18.2 over loopback, five runs of a 40-table,
40-index schema: **238–263 ms** to clone the template against **275–292 ms** to
create an empty database and replay the same DDL; end to end `x3 testdb create`
took **409 ms**. The gap widens with the schema — cloning is one directory copy
whatever the migration count.

**Safety.** Every name this command touches has to be one x3 made, checked
before a byte reaches the server: the name matches `^[a-z_][a-z0-9_]{0,62}$`
(`CREATE DATABASE` takes no bound parameters, so this is the injection gate, not
a style rule), and it carries the configured `prefix` **and** the creation stamp
x3 writes into it. A name that fails either rule exits **1** — the gate refused
it — while a name that passes and then cannot be reached exits **2**. That
difference is what makes the gate observable from outside. The stamp is weighed
too: base36 accepts letters, so a hand-written `apptest_backup_v2` would read as
born in 1970 and look infinitely stale. A stamp outside **2025-01-01 … now +
24 h** is not a stamp, and the name is not ours.

**`x3 boxes` makes its copy only when it asks.** When the wrapped command is
`x3 boxes` (and `-keep` is not given), `run` makes no copy: the command gets
the copy's variables **empty** (`dsnEnv` and every `runEnv` name), the settings
file in `X3_TESTDB_DEFER`, and the hand-off file of `X3_TESTDB_ADOPT`. The
first `sql` criterion that is not recalled clones the copy, hands its name back
and points its own variables at it; `run` drops every copy handed back. A run
whose `sql` answers all come from the record clones nothing (`x3 testdb: the
copy was deferred; the command made 0`). Any other wrapped command finds the
copy ready, as before. The variables are emptied rather than left alone on
purpose: a path that does not know the protocol goes blind ("environment
variable ... is empty") instead of quietly asking the development database.
Measured on the pilot (2026-11-15): cloning and dropping the copy cost about 1.5 s on a
quiet machine and more than 10 s while other suites used the same server.

"The engine's own `boxes`" means the name `x3` **or this very binary** under any
name: the gate measures a binary called `x3-gate.exe`, and until v0.382.0 a
wrapped `x3-gate.exe boxes` was not recognised and made its copy up front.

**The environment contract does not count the copy's variables missing.** The
deferred run lists the names it emptied in `X3_TESTDB_PROMISED`; a project whose
`"x3".environment.require` names the copy's DSN for `boxes` would otherwise
refuse every deferred run before the first question (measured on the pilot,
2026-11-15: `APP_DB_DSN is not written in this shell` on every run, and since an
environment error is never recorded the step re-ran on every gate). The names
are exempt only inside a deferred run; a bare `x3 boxes` with the variable empty
is still refused, and a copy that cannot be made leaves its `sql` criterion
blind with its own cause.

```
x3 case -only internal/testdb    # Deferrable: only x3 boxes defers (by name or
                                 # by being this binary); Promised: the exempt names
x3 gate -only "testdb deferred copy environment"   # needs X3_PG_ADMIN
# made 1 · made 0 (recalled) · unproven red · no server red with its cause ·
# bare boxes refused by the contract · template pruned
```

**Concurrent runs share one template safely.** The template lock is a Postgres
advisory lock held on one session (`*sql.Conn`), never on the pool. A run that
clones holds it *shared* until its clone exists; a run that builds holds it
*exclusive*; the sweep that every setup command runs first asks for it with
`pg_try_advisory_lock` and leaves a held template — or a held `<name>_building`
— standing ("is in use, left standing"). Measured: a setup step that runs
`x3 testdb prune` while its own template is being built made the builder fail
with `database "x3race_tpl_…_building" does not exist`; with the lock consulted
both runs are green (fixture `internal/testdb/testdata/race/`, `build.yaml` +
`sweep.yaml`).

**A sweep inside another run's copy keeps the lock too.** `runEnv` points the
admin variable at the copy (`ADMIN_DSN: x3:dsn`), so an x3 started by
`x3 testdb run -- x3 case` used to take the template lock *inside that copy*.
A Postgres advisory lock belongs to one database: a lock taken in the copy never
sees the builder's lock in the admin database, and the inner sweep dropped
another git checkout's `<name>_building` as idle. The builder then said
`the template ..._building under construction was removed by another run`.
Now `x3 testdb run` hands the real admin DSN to its command in
`X3_TESTDB_ADMIN`, and an x3 whose admin variable names one of its own copies
uses that DSN instead. The sweep also reads the server-wide `pg_locks` table
before it drops a template, so a builder connected to a different database
(two shells whose admin variables point at two databases) is seen as well.
Measured on the pilot: six checkouts ran `x3 testdb run -- x3 case` at once and
the builders lost their `_building` template; in a sandbox the nested sweep
dropped it with the previous binary (`pruned template x3exp_tpl_…_building`)
and left it with this one (`is in use, left standing`), and a sweep whose admin
DSN named another database did the same, red then green.

```
x3 gate -only "testdb nested sweep template race control experiment"   # needs X3_PG_ADMIN
# fixture internal/testdb/testdata/race/nested.yaml + nested-sweep.yaml
```

**A red born of the environment says so.** When the admin DSN variable is empty,
the server cannot be reached (the admin connection is pinged when it opens), or
the template under construction was removed by another run, the error starts
with `this run cannot measure:` — the engine's own marker — so the gate counts
the red as the machine's and does not cache it:

```text
x3 testdb: this run cannot measure: the database server behind X3_PG_ADMIN cannot be reached: … connection refused
```

A clone the server refuses because another session is connected to the template
(SQLSTATE `55006`, "being accessed by other users") says the same: that is the
machine's state at that moment, not the project's setup. Any driver that reports
its error code through `SQLState()` is recognised.

Both are measured in this engine's own gate. `testdb template build race control
experiment` (needs `X3_PG_ADMIN`) forces the race above and is red without the
lock. `testdb unavailable control experiment` points two steps at a server that
refuses: sound settings are re-measured on the next run, broken settings
(`prefix: x3 refused`) are answered from the cache, and the password in the DSN
never appears in the output.

### `testdb` in `x3.yaml`

```json
{ "testdb": { "adminDsnEnv": "APP_ADMIN_DSN",
    "template": { "name": "app_test_template", "from": ["migrations/**"] },
    "prefix": "apptest_", "dsnEnv": "APP_TEST_DSN", "maxAgeMinutes": 120,
    "setup": [{ "command": "./migrate", "args": ["up"], "timeoutMs": 60000 }] } }
```

See **testdb settings** in the [testdb reference](testdb-reference.md#testdb-settings).

The DSN handed to the command is the maintenance DSN with **only the database
name changed**, so credentials and options carry over; both PostgreSQL spellings
are understood. **The creation time is in the name** — PostgreSQL does not record
it — which is what lets `-stale` work on any server with no extra table and no
privileges, and it is also why a database x3 did not name has no age and is
never touched. **If a setup step fails, the database is dropped**: a half-built
schema is worse than none.

### The setup runs once, not once per database

Measured in a production application (2026-09-15): five gate steps each built
their own throwaway database, and **26.7 s of every one of them** was the same
migration applied again — around 130 s of work to produce one schema five times.

```json
{ "testdb": { "template": { "name": "app_test_template", "from": ["migrations/**"] } } }
```

With a template, the setup steps run **into the template**, once, and every
database after that is `CREATE DATABASE ... TEMPLATE` — a copy, not a migration.

**Freshness is in the name, not in a stamp table.** The template's real name
carries a digest of the files `from` names (`app_test_template_a1b2c3d4`). A
changed migration changes the name, so the next run builds a new template, and the
old one is pruned. A stamp table would put the question "is this template stale?"
*inside* the template — and answering it would mean connecting, while a database
with an open connection cannot be cloned.

⛔ **The digest covers `from` and nothing else.** It used to cover every file
under the settings file's directory: measured 2026-09-22, rebuilding one
unrelated file next to the settings changed the digest, so **every commit** gave
birth to a template. Nothing dropped the old one, because a template's name
carries a digest and not a timestamp while the sweep goes by age - so in one
production application `x3 testdb list` printed **1 database** while the server
held **222 templates of the same family and 3 569 MB**, none of them connected,
none of them on any list. Templates are counted, named and pruned on their own
terms now:

```
x3 testdb list
app_tpl_1a589839	template, current
app_tpl_aef6d399	template, stale
x3 testdb: 2 template(s), 1 stale

x3 testdb prune
x3 testdb: pruned template app_tpl_aef6d399
x3 testdb: 1 template(s) pruned, 1 standing
```

When the sources have moved and nothing has been built yet, the line names what
is wanted, so "everything is stale" is not the end of the answer:

```
x3 testdb list -stale
app_tpl_1a589839	template, stale
x3 testdb: no template carries today's digest; the sources want app_tpl_191d2503
x3 testdb: 1 stale template(s)
```

`list` counts templates on a **line of their own** - added to the clone count,
"1 database(s)" would have looked right for that server too - and says which one
carries today's digest. When none does, it prints the name the sources want,
because "everything is stale" leaves the reader with a question only a digest
could answer. `-stale` narrows both the lines and the count.

**`prune` and the `stale` lines share one decision, and `create`, `run` and `fan`
sweep templates exactly where they sweep clones** - first thing, out loud, and a
failure there never changes the command's exit code. `keep` (inside `template`,
default 1) is how many of the family may stand. The current one's slot is
reserved even before it is built, because the sweep runs *ahead* of the build:
without the reservation that slot goes to the template the build is about to
replace, and `keep: 1` leaves two behind (measured as a red arm, 2026-09-22). A
stale template is never cloned again, so holding one saves no setup - `keep: 2`
is for the repository that flips a migration back and forth.

⛔ **A template with an open connection is left standing, and named.** No
`FORCE` here, unlike a clone: the one connection a template can have is the run
cloning it right now, and a list is a photograph of a moment ago. The server has
the last word, and a refusal reads better than a cut-off run.

⛔ **The template name must start with `prefix`.** The prefix is this
package's whole authority - what it may list, and what it may drop. A template
outside it is swept by nothing, which is where the 222 came from.

⛔ **`from` is required.** A template with no declared sources cannot be known to
be fresh: the day a migration changes it would quietly hand out the old schema,
and every test would pass against the wrong database.

⛔ **Two steps racing to build it is normal, and it is settled in the database.**
The gate runs its steps in parallel, so several can see "no template" at once. A
PostgreSQL advisory lock keyed on the template name makes one build it while the
others wait — a file lock would only work on one machine, and nothing else in the
engine assumes there is only one. The build lands under a temporary name and is
renamed only when the setup finished: a half-built template standing under the
real name would be cloned as if it were ready.

### A failed setup binds the step to the setup program

When the database cannot be built, the wrapped command never runs, and the
gate's record of the step would hold only the settings: the program that failed
is not something the engine opened. Measured in the pilot (2026-11-15): the setup
was `go run ./cmd/panel -migrate`, the binary checked an embedded design file at
start and refused; the file was fixed and committed, and three steps answered
"cached: nothing this step reads has changed" with the old red.

When `x3 testdb run` ends non-zero because the wrapped command never ran (the database could not be built, or the command could not start) it now also tells the gate what the setup program reads, so a red step is never held by settings alone; a red step bound too widely only re-runs sooner. A command that started and went red **by itself** binds nothing of the setup: the setup succeeded, and its source no more answers that red than a green one. Measured on a pilot: a trial that exits `1` on purpose bound every Go file of the setup program by its bytes, and the step re-ran on every comment. Control experiment: `testdb setup binding control experiment` (needs `X3_PG_ADMIN`) — a comment in the setup program after the wrapped red answers `skipped: cached`; a fallen setup is red and, fixed, is measured again. Built before this, the comment arm is `never said "== the wrapped red  (skipped: cached ...)"`. In the deferred mode the command builds the copy itself and the old binding stays. For a
Go program (`go run` or `go build` with a package) that is every Go file and
every `//go:embed` file of the module packages it builds (`go list -deps`); for
any other program it cannot be known and the whole root is bound (a step bound
too widely re-runs for nothing; one bound too narrowly repeats a stale answer).
Control experiment: the `goInputs` examples in internal/inputs/inputs.go
(`testdata/setupgo`: the embedded file and the imported package's source are
listed, a file that is not embedded is not, and `go vet` or a non-Go program
lists nothing); with embedded files left out the first example goes red.

### One database per item, not one per suite

```
x3 testdb fan -list "go list ./..." -- go test {item} -v -count=1
```

`fan` runs a **list command**, takes each output line as an item, and gives every
item its own database — items in parallel, output written one block per item.

Measured in a production application (2026-09-15): a suite of 111 packages shared
a single throwaway database. The packages ran in parallel, saw each other's rows,
and five of the ten red steps were that contamination. Putting the packages in a
line would have fixed it by making the suite single-file. Giving each one its own
database costs, with a template, about a second and a half — which is what makes
isolation affordable in the first place. The same suite: **98 s → 66 s**, and the
contamination is gone.

**The engine knows neither `go test` nor packages.** The items come from whatever
command is given, and `{item}` in the command line is replaced with each one; the
same mechanism serves another language's suite, or a sequence of migrations.
Where the placeholder is absent the item is appended, which is the common case.

⛔ **Blindness is asked of the run, not of the item.** A package with no test
files measures nothing, and that is normal; a *run* that measured nothing is not.
Asked per item, one empty package would turn the whole suite red — measured, it
did, on the first package of the 111. The count is still reported (`0 red,
65 measured nothing`), because the number itself says where the suite is not
looking.

⛔ **The default worker count is `GOMAXPROCS`, not the processor count.**
Measured: a suite that `fan` finished in 66 s on its own took **193 s** inside a
gate running 24 steps at the same time — two layers of parallelism again, 24
steps each fanning 32 items across 32 processors. A step's share is already
written in the gate's environment (`gate.env`, `{cores}`); `fan` reads it instead
of inventing a number, and a step that deserves more says so in its own `env`.
Outside a gate `GOMAXPROCS` is the processor count, so a suite run on its own
loses nothing.

**The template is built once, before the fan opens.** Otherwise the whole first
wave of workers finds no template, one builds it and the rest wait on the lock —
the parallelism would be spent waiting.

### Secrets and errors

The maintenance DSN is named by environment variable only, and its value is
stripped out of every error message before it is printed. The DSN of the
*created* database is deliberately printed by `create` — that is the point of the
subcommand — but under `run` it is never printed, only passed through the
environment.

<!-- x3-dist version=v0.395.0 capabilities=758e3aec73a7ea2ae01b20bc14ee5e87fbfbd3ee10401eab2c082bf1673e52dc template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
