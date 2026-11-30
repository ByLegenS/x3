# A gate baseline

[The pages](INDEX.md) - [what x3 is](../README.md)

## A gate baseline

**What it catches:** the question *"is this red mine?"*, asked by hand on every
run. Measured in a production repository (2026-09-21): one region verb printed
the same **22 red steps** every time, so the person answering reached for
`git stash` to compare a clean tree — which flips the working tree between two
states and throws the step cache away in both directions. The baseline removes
the reason to touch the tree at all.

The gate reads the same declaration every other subsystem does, so the file
lands beside theirs:

```json
{ "baseline": { "dir": "baselines" } }      # the gate reads baselines/gate.json
```

Declare nothing and **nothing changes**: a gate with no baseline is today's
gate, and every red is red. Adopt one with `x3 gate -update-baseline`, which
writes the red steps standing in the tree right now and never writes growth
afterwards.

A record holds one **finding** of a red step, not the step. A baseline that holds
the whole step cannot see a new red born inside it — measured in a production
repository (2026-10-01): the inline-example step was carried red, four new
examples went red inside it, and the region run said `0 born`; the syntax step,
carried with 104 findings, swallowed two new rule violations the same way. Twice
someone read `0 born` as green.

A finding is a line of the red trial's output that opens with a verdict word
(`BLOCK`, `FAIL`, `ERROR`, `panic:`, `--- FAIL`) or carries a file position
(`path.ext:line`), or opens with the position of a path that has no extension
(`cmd/tool:0:0: `, a finding keyed on a directory, such as a package name),
or `path:line: ` / `path:line (target): ` (`apps/books/core:0 (orders): full_scan`,
the per-package finding of `x3 case`), together with the indented lines under it — the rule's reason,
the text it found. `WARN`, `NOTE`, `HELD`, `SELECTED` and `ALLOW` lines are not
findings, nor are the information lines of `x3 case` (`OPT-IN`, `DEFERRED`,
`UNMEASURED`, `OBSERVED`): a warning born is not a red, and an opt-in example
not asked for is not the finding of a red step. Measured on the pilot: the step
said `1 finding(s)`, showed the declared `OPT-IN` line as that finding, and the
real one (a directory-keyed `full_scan`) was named on no line. The record is keyed by the step's name, the trial
and that text with **every run of digits folded**, so line numbers, times, counts
and temporary directory names do not move it; two findings that fold to the same
text are told apart by how many times it occurs, so a third one is still born. A
step whose tool prints its findings another way names them itself:

```json
{ "name": "lint", "findings": "^\\s+\\d+:\\d+\\s+error", "trials": [ ... ] }
```

```
$ x3 gate                                   # the held step, with one new finding inside
== the inline examples RED (412 ms)
  1 finding(s) born after the baseline, inside a step it holds:
      BLOCK b.txt:1 (no-shouting): forbidden_pattern
-- baseline: 0 red step(s) carried, 1 born after it (1 of them a held step with a new finding inside), 0 record(s) no longer red   (exit 1)
```

**A held finding keeps its measure.** Folding digits keeps an identity still when a
line moves, and folds away the size of the debt with it — measured in a production
repository (2026-10-03): a frozen file grew from 1389 to 1707 lines, its finding
kept the same identity, and the run said `0 born`. A rule that measures something
prints the measure on its own indented line under the finding, and the gate reads
it apart from the identity:

```
BLOCK letter-count: baseline_grew
	"a.txt" counts 1010 and is not in the baseline; above 0 nothing new is allowed
	measure: 1010
```

`freeze` prints the measured count of a grown count (or the gap of a count that
must only rise), `comments` the line count of a long block. The baseline record
keeps the measure (`measure: 1000`); old identities are unchanged, so no record
moves. A larger measure is **born**, named as growth; a smaller one is carried and
said; a record written before measures were kept still holds, and says it is
blind until a refresh measures it:

```
$ x3 gate                                   # the record keeps 1000, the tree counts 1010
  1 finding(s) born after the baseline, inside a step it holds:
      grew 1000 -> 1010: BLOCK letter-count: baseline_grew - "a.txt" counts 1010 ...   (exit 1)
$ x3 gate                                   # the tree counts 990
-- baseline: 1 held finding(s) measure smaller than their record; -update-baseline writes the smaller measure, or the debt grows back to the old one unseen   (exit 0)
$ x3 gate                                   # a record with no measure, the tree counts 1010
-- baseline: 1 held finding(s) say a measure their record does not keep, so their growth stays unseen; -update-baseline writes today's measure once (MEASURED)   (exit 0)
$ x3 gate -update-baseline                  # that record takes today's measure, once
	MEASURED c373a14b1217 red-step a measured step (a measured step): measure 1000
```

**A held finding can say who it is.** Findings that fold to the same text in one
file (three long comment blocks in `a.go`) used to be told apart by their order;
shortening the first under its limit handed its record to the second, and the
second was born as growth — measured in a production repository (2026-10-03):
55 blocks shortened, 31 findings born. A rule that knows its finding's identity
prints it on its own indented line, and the gate keys the finding on it, read as
written:

```
BLOCK a.go:24: block_too_long
	a comment block runs 15 lines, the limit is 10; what needs this many lines belongs in a document
	identity: 3f0c2a91b7de
	measure: 15
```

`comments` prints the identity of the declaration a long block stands on (the
next code line), so a shortened block keeps its record and shrinks, and its own
baseline keys the block the same way, with its line count as the measure. A
record keyed on the old order is taken over once, by the first record in order
whose measure still holds the finding; a finding no such record holds is born:

```
$ x3 gate -only "a held comment step"                      # the middle block shortened under the limit
-- baseline: 1 red step(s) carried, 0 born after it, 0 record(s) no longer red
-- baseline: 1 record(s) are no longer red in step(s) this run measured (a held comment step); the baseline can shrink
$ x3 gate -only "a held comment step" -update-baseline     # an order-keyed baseline moves to the new keys
	REKEYED 7a6eb196ed38 -> d313419f7506 red-step a held comment step (a held comment step)
	DROPPED afb32cec8f17 red-step a held comment step
```

A refresh never writes growth: the record keeps its old measure and the line says
so (`GROWTH <id> ...: measure 1000 -> 1010; the record keeps 1000`) until
`-accept-growth`. All seven arms run in this engine's own gate (`gate finding
measure control experiment`, with directory findings in the last two); under
v0.305.0 six of them are red — growth and the new directory finding were `0 born`.

**A red trial is keyed on how it fell.** Every red trial is itself a finding,
`the trial is red: <say>`, so a trial that turns red with no finding line is still
born. That finding carries the trial's **exit code** on its identity line, read as
written: a held trial that changes how it fails is a born red. Measured in a
production repository: a held trial exited 1 (it measured; its findings were in the
baseline), then started exiting 2 (it refused its own input and measured nothing);
the trial's record held the new failure as the old one, and the region run stayed
green for four days.

```
$ x3 gate -only held                        # the held trial now exits 2
== the held step RED (15 ms)
  the engine judges the architecture     exit=2 (want 0)
      x3 arch: open absent.yaml: The system cannot find the file specified.
```

A record written before the code was kept does not know which code wrote it. It
holds only a trial that measured: exit 1 (it measured and found) or the code the
trial declares (it ran as declared and only its words did not hold). A refresh
rekeys it (`REKEYED b3e844cf8fdc -> 6d6892157161`); no baseline is edited by hand.
Any other code (2: could not measure; none: could not run) is born once against
such a record: at worst one false red, never a failure that measured nothing
carried silently. A finding line's record keeps its identity. Five arms run
in this engine's own gate (`a red trial that changes its exit code is born`); under
the engine before it, the old record held the exit 2 trial: `== the held step held`,
exit 0.

**A finding's place is its own line, outside its identity.** A rule that points its
reader at the lines behind a finding prints them on an indented `at:` line. The gate
keeps that line inside the finding — the `file:line` on it opens no new finding — and
leaves it out of the identity, so a value moving to another line, or a record written
before the place was printed, still holds:

```
BLOCK rule screens-match-routes: set_mismatch
	"a.lost" is on the left and not on the right
	at: screens/a.html:2
```

Measured in a production repository (2026-10-03): v0.307.0 wrote the place into the
message (`... (at screens/a.html:2)`); the gate read that line as the head of a new
finding, one step went from 46 findings to 74, and 48 were born against a baseline
that held the old 45. The arms are inline examples of the gate's finding reader:
a v0.306.0 record and a v0.307.1 finding with its `at:` line share one identity; the
v0.307.0 spelling splits in two and does not.

**A baseline written before findings were counted still reads.** Its record holds
the whole step, as it always did, and the run says so instead of keeping quiet:
`-- baseline: N carried step(s) are held whole ...; a finding born inside them
stays unseen until -update-baseline counts them`. The next `-update-baseline`
refines each such record into the findings it was holding (`REFINED`) — the debt
does not grow, it becomes countable. A region verb can do it
(`x3 <region> -update-baseline`): a narrow refresh judges only the steps it
ran and writes every other record back untouched, so one region never empties
another's debt.

**A finding gone from a held step says the baseline can shrink.** A region verb
or `-only` cannot declare a record dead (it did not run every step), but it knows
the steps it measured. A record of one of those steps that this run no longer
finds is named, and the run stays green:

```
$ x3 gate -only "a held step"               # the baseline holds 3 findings, the run finds 2
-- baseline: 1 red step(s) carried, 0 born after it, 0 record(s) no longer red
-- baseline: 1 record(s) are no longer red in step(s) this run measured (a held step); the baseline can shrink: -update-baseline writes it smaller   (exit 0)
$ x3 gate                                   # the unnarrowed run: the same record is dead, red until swept
-- baseline: 1 red step(s) carried, 0 born after it, 1 record(s) no longer red   (exit 1)
```

**An exemption with a reason is not a finding.** A tool that honours
`//x3:allow:<tool>[:<rule>]: <reason>` prints the line it accepted as
`ALLOW <rule> <file>:<line>: <reason>`. That line carries a file position, but the
gate never counts it as a finding: inside a held step it is neither carried nor
born, and the baseline needs no record for it. It does not go quiet either — the
run counts every such line in one summary line:

```
$ x3 gate                                   # a held key, and a second key the source allows
-- baseline: 1 red step(s) carried, 0 born after it, 0 record(s) no longer red
-- 1 allowed: exemption line(s) with a reason, in 1 step(s); not findings, so no baseline holds or counts them   (exit 0)
```

What stays red is what the tool itself reports: remove the exemption line and the
key is born (`BLOCK b.go:4: secret_found`); keep the line after the key is gone and
it is a dead exemption (`BLOCK b.go:5: dead_exemption`); write the line with no
reason and it exempts nothing, so the key is born again. All four arms run in this
engine's own gate (`gate finding baseline control experiment`); the first arm was
red under v0.294.0 (`1 born after it`, exit 1).

**A red step names the findings its printed lines cut off.** The gate prints the
last lines of a red trial; a finding printed higher up (an inline example that
failed, followed by notes and the summary) is named above them:

```
== a held step RED (18 ms)
  the denied word stands in the tree     exit=1 (want 0)
      3 finding(s) above the last lines:
        BLOCK a.txt:1 (no-shouting): forbidden_pattern
        ...
```

**A named finding carries its first indented line.** A finding line often names
only *where* (`engines/engines.go:8: example_failed`); *what* failed is the line
under it (`then[0] ok does not hold`). Wherever the gate names a finding in one
line — above the last lines, or born inside a held step — that line is appended,
shortened to 120 characters:

```
  1 finding(s) born after the baseline, inside a step it holds:
      engines/engines.go:8: example_failed - then[0] ok does not hold
```

This is display only: the finding's identity and the baseline record are still
taken from its whole text, so no record moves. Measured in this engine's own gate
(`gate finding headline control experiment`); with only the first line shown the
arm is red.

Rename a step and its records die with it, which is correct — a step under a new
name is not the step whose debt was taken over.

```
$ x3 gate                                   # the frozen red, and one born after it
== the step the baseline froze held (43 ms)
== the step born after the baseline RED (44 ms)
RED: the step born after the baseline
-- baseline: 1 red step(s) carried, 1 born after it, 0 record(s) no longer red   (exit 1)
```

A carried red stays **visible** — it is marked `held`, never hidden. The gate
report is a measurement list, not a findings list: a debt dropped from it could
not be told apart from a step that never ran. When the only red left is carried,
the run exits **0**:

```
$ x3 gate                                   # after the new red is fixed
x3 gate: full band - 2 step(s): 2 ran, 0 skipped, 0 red
-- baseline: 1 red step(s) carried, 0 born after it, 0 record(s) no longer red   (exit 0)
```

A record whose step has turned green is **dead**, and a dead record is red
everywhere in this engine — a stale baseline is how a gate goes blind. It is
printed by name and swept by `-update-baseline`:

```
== the step the baseline froze DEAD (0 ms)
-- baseline: 0 red step(s) carried, 0 born after it, 1 record(s) no longer red   (exit 1)
```

**A narrow run never declares a record dead.** `x3 <region>`, `-only` and any
band below `full` leave most steps unmeasured, and a run that has not measured a
step cannot say its debt is paid; one region verb would otherwise empty the
whole baseline in a single run. The last three counts are the answer to the
question that started this — they stand in the output itself, so nobody has to
reach for the tree to get them.

## The finding baseline

**What it catches:** the thousand findings a new gate produces on its first run,
which get it switched off by the afternoon. The way out is `freeze`'s, one level
up: write down what the tree owes today, and demand that no new debt appear.

```json
{ "baseline": { "dir": "baselines" } }
```

The configuration declares a **directory**; the file name comes from the
command, so `x3 comments` reads `baselines/comments.json` and `x3 secrets` reads
`baselines/secrets.json`. Declare nothing and there is no baseline: every
finding is red.

Seven commands carry one: `arch`, `comments`, `secrets`, `lang`, `syntax`,
`boxes` and `guard`. The first six measure the **state of the tree**, which is
what a debt is. `guard` measures a running system instead, and a red there is a
debt of the same shape: *"this check does not hold today, and no **new** one may
appear"*. `docs` and `scope` read a diff, and a finding there is not debt but
the change in front of you; freezing it would silence the wrong thing.

| Flag | What it does |
|---|---|
| `-baseline <file>` | read this file instead of the derived one |
| `-update-baseline` | drop what the run no longer finds; growth is never written. A finding whose identity changed in the same file under the same rule and name is `REKEYED` (paired one to one with the dead record, so the debt per file and rule never grows). A gate red step is never rekeyed: its rule, path and name are all the step's name and its content is already free of numbers, so a new content is a new finding - a held step whose record died and whose run printed a new red gives `GROWTH b31990988663 red-step a held step`, the dead record `DROPPED`, no `REKEYED` (through v0.294.0 that dead record handed its identity to any new finding of the step; experiment `baseline refresh only shrinks`, tree `held-rekey`); every other new finding is `GROWTH`, printed by name, and the file is not written for it. A baseline never written and a rule the baseline never named are growth too (until v0.293.0 both were written silently as an "opening balance": `ADOPTED`). Same in `lang`, `arch`, `secrets`, `boxes`, `comments`, `syntax`, `guard`, `placement`, `gate` |
| `-accept-growth` | with `-update-baseline` only: write the new findings as well, each printed as `ACCEPTED <id> <rule> <path> (<name>)`. Example: `x3 syntax -update-baseline` → `GROWTH c9662d70ec83 forbidden_pattern src/new.txt (no-word-beta)` and `the baseline was NOT written`; adding `-accept-growth` → `ACCEPTED c9662d70ec83 ...` (experiment `baseline refresh only shrinks`). Also measured in a pilot: syntax -update-baseline refused 48 visible findings, each by its own `GROWTH` line, exit 1, the baseline file untouched (`git status` clean) - where v0.293.0 had written them silently |

A refresh **does not touch a file whose bytes it would write unchanged**. With
segments a refresh owns several files, and most of them do not move on a given
day; rewriting them anyway turns every refresh into a diff nobody made. Each
untouched file is named, and every written file ends in a single newline:

```text
$ x3 secrets -update-baseline
	UNCHANGED base/secrets.yaml; its bytes are what this run would write, so it was not rewritten
x3 secrets: the baseline base/secrets.yaml now holds 1 finding(s)
```

A file holding the same records but ending in an extra blank line is rewritten
once to the single line end (through v0.302.0 every refresh appended that blank
line, so an unchanged file came back one line longer; experiment `baseline
refresh leaves an unchanged file untouched`). `x3 freeze` writes its files with
the same single line end.

### The identity carries no line number

A baseline keyed by line number moves the day somebody adds an import: the same
finding, the file shifted under it, and a violation nobody introduced. Two of
those and the baseline is refreshed out of irritation. So a finding is
identified by **what it is, where it is, and what it says**:

| Command | A finding is identified by |
|---|---|
| `comments` | the rule and the file |
| `secrets` | the rule, the file, the pattern and the **masked** sample |
| `arch` | the code, the file, and the rule, subject and object; a **package-level** finding (`transitive`, `mustImport`) is keyed on the package directory instead of a file |
| `lang` | the code, the file, and the token with the place it sits in; the **package name** is keyed on the package directory instead of a file |
| `syntax` | the code, the file and the name of the check; the record keeps **how many** findings that triple has (`measure`) |
| `guard` | the guard's name, the kind of red, and the **expectation** |

```json
{ "version": 1, "command": "comments", "count": 2,
  "findings": [ { "id": "4ace75caf575", "rule": "block_too_long", "path": "a.go" } ] }
```

The **digest**, not the text, is what the run compares — a baseline storing the
matched text would put the very value `secrets` masks into a file the repository
keeps.

A package-level finding has no file of its own: a reach or a missing import
belongs to the package. Until v0.302.0 it was keyed on the package's
alphabetically first file, so adding a file that sorts before the others killed
the record and gave birth to the same debt under a new identity. It is now keyed
on the package directory. A record written under the old, file-bound identity is
still held (any file of the package is tried as the old key), and the next
`-update-baseline` moves it by name - no red in between, no growth:

```text
$ x3 arch -update-baseline
	REKEYED 1bc60ba7ba16 -> f0a1c5a88e50 missing_import cmd/bare (entry-embeds-zone-data)
```

Experiment `deps must import control experiment` (arms `held` and `legacy`).

`lang` reads the package name the same way: the name belongs to the package,
not to the file that repeats it. Until v0.303.0 it was one finding per file, so
a package whose name is not in the dictionary could not take a new file - a
fixture carved out of a test file, say - without the baseline growing by the
very debt it already held. It is now **one** finding per package directory, the
external test package (`<name>_test`) included, shown as `cart:0:0`:

```text
$ x3 lang .
cart:0:0: not_in_dictionary: shopcart (package)
x3 lang: 2 file(s) - 1 finding(s) - dictionary "en"
```

Every old file-bound record of that name is held by the one package record
(none is left to die), and the next `-update-baseline` joins them by name, one
`REKEYED` line each:

```text
$ x3 lang -update-baseline .
	REKEYED bc0c1ae698e2 -> 8ad07914b49a not_in_dictionary cart (shopcart)
	REKEYED 51d74aaf1496 -> 8ad07914b49a not_in_dictionary cart (shopcart)
x3 lang: the baseline base/lang.yaml now holds 1 finding(s)
```

The same name in another directory is another package and another finding.
Identifiers, strings, field names and file names keep their file-bound
identity. Experiment `lang package name control experiment`.

`guard` has no file to key on, and what it observed is the one thing that cannot
be part of the identity: a row count, a status code, a version string - it moves
between runs, and a debt keyed on it would die on its first flutter, shouting a
new finding and a `dead_baseline` in the same breath. The expectation is the
opposite case: it **is** in the identity, so quietly rewriting one does not
inherit the frozen record - the old debt dies loudly and somebody reads it
again.

### A syntax record counts what it holds

One record per code, file and check meant the record held *every* finding of
that check in that file. A file with one baselined bare `<select>` took a
second one, and a stylesheet with one raw colour took a second rule with
another: same identity, gate green (measured in a pilot, 2026-11-29). The record
now keeps the run's count as its `measure`, the way `comments` keeps a block's
length:

```yaml
  - id: 9abe259247a0
    rule: forbidden_pattern
    path: a.html
    note: bare
    measure: 2
```

| The run counts, for that record | Result |
|---|---|
| the same | held, green |
| more | **red** - every finding of the triple is shown (the count cannot tell which one is new), each saying `the baseline holds 2 of "bare" in this file and this run counts 3` |
| fewer | held, and the run says `-- baseline: 1 held record(s) count fewer findings than they keep`; `-update-baseline` writes the smaller count (`SHRANK`) |

A record written before counts were kept is still held; the run says how many
such records it saw, and the first `-update-baseline` writes today's count once
(`MEASURED`) - from there a larger count is growth, refused like any other.
Examples on `held` in `internal/syntax/syntax.go` (more, same, fewer and an
uncounted record; with the count switched off the first and third go red).

### The direction is the whole point

| Measured against the baseline | Result |
|---|---|
| a finding the baseline holds | green, counted in `baselined` |
| a finding the baseline does not hold | **red** — this is the gate |
| a baseline entry the run no longer produces | **red** — `dead_baseline` |

`-update-baseline` **refuses to write a set that grew**, naming every finding
that blocked it; without that refusal the flag would turn any red run green. A
missing baseline file measures against an empty set; a file that exists and
holds nothing is a project declaring it owes nothing, and can only shrink. **An
empty file is a statement, a missing file is a beginning.**

### The two directions are refreshed separately

Growth and shrink are not two halves of one decision, and joining them punishes
the wrong person. A tree usually carries both at once: a file that owed
something was deleted, and somewhere else a new finding appeared.

| In one run | What `-update-baseline` does |
|---|---|
| a finding the baseline does not hold | never written — naming it, `GROWTH <id>` |
| an entry the run no longer produces | **always dropped** — naming it, `DROPPED <id>` |
| a finding of a rule the baseline never names | **adopted** — naming it, `ADOPTED <n> of "<rule>"` |
| both at once | the drop lands, the growth stays out, the run still exits `1` |

### A new rule gets the same beginning

The opening balance is **per rule**, for the same reason a missing file is a
beginning: a project that adds a rule to an engine it already uses had no way to
freeze that rule's current violations — they counted as growth, growth is never
written, and the rule was born permanently red. Measured consequence: moving a
check into the engine looked *more expensive* than leaving it in a hand-written
script with its own debt file, which is the opposite of what the baseline is
for.

So a finding whose **rule name has never appeared in the baseline** is adopted
on the next refresh, and said out loud — `ADOPTED 7 finding(s) of "…"`. A rule
the baseline already names cannot grow, exactly as before. Renaming a rule is
not a way around it: the old name's entries go `dead_baseline` red in the same
run.

Dropping an entry can only make the gate **stricter** — the debt it excused is
gone, so nothing can hide behind it — which is why it needs no permission from
the other direction. Joined, the opposite happened: one unrelated finding froze
the whole file, every deleted file left a permanent `dead_baseline` red, and the
only way out was editing the JSON by hand.

`count` is **derived** and a file disagreeing with its own list is refused with
exit `2`; see [A baseline two branches write](baseline-parallel.md#a-baseline-two-branches-write).

### What can never enter a baseline

- **Warnings** — an observation is not a debt, and freezing one turns into a
  `dead_baseline` red the moment somebody fixes it.
- **Scope-integrity findings** — `empty_scope` says the rule measured nothing;
  freezing it paints a gate that checks nothing green.
- **Dead markers** — `dead_exemption`, `dead_exclusion`, an uninstalled parser.
  They belong to the gate's own health, not to the source.

<!-- x3-dist version=v0.391.0 capabilities=f9bd2f837231445fa1865e895f944029bfc23bbc3e02fe1d2620165dbe0c7d70 template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
