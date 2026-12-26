# What a run says

[The pages](INDEX.md) - [what x3 is](../README.md)

## `x3 case`, what a run says

### Findings

See **case finding codes** in the [case reference](case-reference.md#case-finding-codes).

`does_not_parse` is the one finding that is not about an example. A file the
parser cannot read carries no examples the gate can see, and a package whose
files were never read cannot be called green: the run would print *"0 example(s)
in 0 package(s) - 0 passed, 0 finding(s)"* and exit `0` over a package that does
not compile. **A gate does not lean on somebody else's red.** The compiler will
say it too, and saying it twice is cheaper than a sentence that is not true.

### A test that calls what an example already measures

A run also says, **without turning red**, which test functions call a
declaration that already carries examples:

```
NOTE calc_test.go:7 (TestAdd): example_subject_called_by_a_test
	calls Add, which carries 2 example(s) - calc.go:9
x3 case: 2 example(s) in 1 package(s) - 2 passed, 1 test(s) call 1 declaration(s) that carry examples, 0 finding(s)
```

This is a queue, not a fault, and it does **not** say the two measure the same
claim - that question is not decidable by reading a call. It says where to
look. Whoever moves a test into an example asks this first, and answers it
today by reading every `//x3:case:` line above the declaration by hand.

| Counted | Not counted |
|---|---|
| a direct call from a `func Test...` body | an indirect one, through a helper the test calls |
| a tagged test file (`//go:build live`), with the tag named in the line | a benchmark or a fuzz target |
| an external test package, through the qualified name (`p.Add`) | a name only mentioned: in a comment, or taken as a value |
| a function a `//x3:case:` is written above | a method, and an example on the package itself |
| | a call from a fixture file, which is no test |

The notes stand in `notes:` in the report, apart from `findings:`, and
`Failed()` reads findings only - a note never fails a run. A migration queue
that failed the gate would be closed by silencing the gate.

### A run that dies is not a run that skipped

A panic is caught and turned into that example's red — the generated test
recovers, and the neighbours keep running. **A fatal runtime error is not a
panic**: `fatal error: concurrent map writes`, a deadlock, a run out of time.
Nothing recovers from those; the process dies where it stands, its own verdict is
never written, and no example after it ever starts.

Read by verdict alone that looks like a skip, and the whole package reads as
*"never ran"* — the exit code is right and the diagnosis sends the reader
somewhere else. So the engine reads the **shape**, not the words: an example the
stream started and never finished is `crashed`, and the reason is whatever the
run itself said. No runner's sentence is written into the engine, because a
fatal is spelled one way here and another way in the next language.

The neighbours are then **measured, not guessed**: the dead example is charged
and dropped, and the package runs again without it, inside the same round budget
that compile errors use. Measured on one tree of four examples — one killing the
process, three sound: before, four `never_ran` findings and nothing proven;
after, one `crashed` naming the culprit and **three passed**. If the budget runs
out first, the examples that never started say so, with the name of what killed
the run in their finding.

**A ceiling is not a culprit.** Examples in a package run one after another, so
when the package reaches `case.timeout` the example left without a verdict is
simply whichever one was running. Calling it `crashed` — or `never_ran` — writes
a fact about the *package* onto an innocent example, and the reader spends the
next hour in the wrong file. Measured: two runs of the same package accused two
different examples, and neither was at fault.

So the clock decides, not the runner's sentence: when the run reaches the ceiling
the engine set, every example it did not measure is `over_ceiling` and **none is
accused** — the finding says the package was too slow, that the run cannot tell
which example is slow, and which number to raise. Examples that *were* measured
keep their answers, a failing one included, and a run that genuinely died inside
one example is still `crashed`, naming it. The ceiling itself is
`{ "case": { "timeout": "90s" } }`, and it is read the same way whether it is
reached or not.

**One run, another ceiling.** On a shared machine a heavy package can reach the
ceiling only because something else holds the processors. `-timeout` moves the
ceiling for that run alone, without touching the settings file; a value that is
not positive is refused before anything runs:

```
$ x3 case -timeout 1s ./nap        # nap.go sleeps two seconds
nap.go:7 (Nap): over_ceiling
	the package reached the 1s ceiling before this example was measured; not one example finished before the ceiling, so none can be named slow - raise case.timeout (or -timeout for one run) or make the package faster
x3 case: 1 example(s) in 1 package(s) - 0 passed, 1 finding(s)
exit 1
$ x3 case -timeout 1m ./nap
x3 case: 1 example(s) in 1 package(s) - 1 passed, 0 finding(s)
exit 0
$ x3 case -timeout 0s ./nap
x3 case: -timeout 0s is not a positive duration
exit 2
```

**A ceiling reached under load is measured again, alone.** The ceiling is a wall
clock, and a wall clock counts the time a package spent waiting for the processor
too. Measured on one package (2026-11-14): alone, all 237 examples passed in
60.5 s; with four x3 processes sharing the machine budget only 96 were measured in
the same minute and the other 141 came back `over_ceiling`. A package that waits
is not slow, it has not had its turn.

So a package whose run reached the ceiling **while something ran beside it** —
another package of the same run, or another x3 process sharing the machine budget
(see `x3 machine`) — is not written red. When the pool is empty it runs once more,
on its own: it takes the machine's one *alone* lock, every other x3 stops taking
new slots until it is done, and it holds the whole budget. The wait for those
slots is bounded by one ceiling; after that it runs with whatever is free. The slot
wait never counts against the ceiling — the clock starts once the slot is held.

What stays red: a package that reaches the ceiling with nothing beside it is red at
once (there is no load to blame and a second run would burn another ceiling), and
a package that reaches it again when alone keeps its `over_ceiling` — a hang is
still a hang without load. The line that says why the run took longer is on
stderr:

```
$ x3 case -workers 2 -timeout 3s -only aa,busy,wait   # wait slows down only beside busy
x3 case: wait reached the 3s ceiling under load (1 other run(s) beside it) - measuring the 1 example(s) it left again, alone
x3 case: 3 example(s) in 3 package(s) - 3 passed, 0 finding(s)
exit 0
$ x3 case -workers 2 -timeout 3s -only aa,busy,hang   # hang sleeps five seconds every run
x3 case: hang reached the 3s ceiling under load (1 other run(s) beside it) - measuring the 1 example(s) it left again, alone
hang/hang.go:7 (Nap): over_ceiling
exit 1
$ x3 case -workers 1 -timeout 3s -only hang           # nothing beside it: red at once, no second run
hang/hang.go:7 (Nap): over_ceiling
exit 1
```

**The alone pass measures what the cut run left, not the package again.** An
example that passed before the ceiling has passed; the pass takes only the ones
with no verdict and the red ones. Measured on the pilot (2026-12-22): 305 of
2 170 examples were red as `under_load` beside other gates, because the second
run started from the first example and was cut at the same place, while the
package finishes in 44 s on a quiet machine. A green that came from a cut run is
this run's only: a killed test binary leaves no list of the files it opened, so
nothing is recorded for it and the next run measures it again.

**An alone pass that still had company is not a verdict.** With `gates: many` the
alone lock stops only other x3 *case* runs from taking new slots; another working
copy's gate keeps the processors busy. Measured on the pilot (2026-11-15): a package
whose 3 604 examples all pass when nothing else runs came back with 249
`over_ceiling` findings beside two other gates, and the red was remembered, so the
next run printed it again as `cached`. So when the alone pass reaches the ceiling
while other x3 processes are still alive, its examples are `under_load` instead:
still red (an unmeasured example is never green), but the message starts with the
engine's *this run cannot measure* mark, and the gate neither remembers the trial
nor the step - the next run measures again. With nothing beside it the alone pass
keeps `over_ceiling` exactly as before, so a real hang is still remembered red:

```
$ x3 case -workers 1 -timeout 3s -only hang           # another gate holds a slot all along
x3 case: hang reached the 3s ceiling under load (1 other run(s) beside it) - measuring the 1 example(s) it left again, alone
hang/hang.go:7 (Nap): under_load
	this run cannot measure: the package reached the 3s ceiling before this example was measured; not one example finished before the ceiling, so none can be named slow - raise case.timeout (or -timeout for one run) or make the package faster; even its alone pass shared the machine with 1 other run(s), so this verdict may be the machine's - run it again
exit 1
```

Why not processor time: a deadlock spends none, so a processor-time ceiling never
fires on the very hang it exists for, and on Windows the test binary is a
grandchild of the toolchain whose time the parent cannot read.

**Known boundary:** the clock covers compiling as well as running, so a ceiling
set below a package's compile time reports `over_ceiling` for work that never
got to run. The error is on the side of accusing nobody, which is the side this
gate wants to be wrong on.

### Propositions stop at the first one that fails

Propositions in one `then=(...)` are evaluated in order, and the first one that
does not hold ends the example. Written in sequence they are each other's
**precondition**:

```
//x3:case: in=("nope") then=(out0 != nil, out0.Error() == "not found")
```

The second is meaningful only while the first holds; without it, `out0.Error()`
on a nil error is not a red, it is a **panic**. A panic ends the process that is
running the package, and the results of every other example in that package are
then never reported — the gate would be right that something is wrong and wrong
about what. Short-circuiting is the same thing Go's own `&&` does.

A panic that survives anyway — a single proposition that dereferences nothing —
is caught and charged to **that** example as `example_failed`, saying it
panicked. Its neighbours keep running. The finding names the step that was
running: `then[1] out0.Inner.Qty == 2 panicked: runtime error: invalid memory
address or nil pointer dereference`, or the example's own id when the call
itself panicked. Until 2026-10-07 the catch ran in the runtime's panic frame,
the sentence was charged to `panic.go` instead of the generated file, and the
finding showed the measured code's first log line instead.

A JavaScript example says the same: `then[2] out0 === 75 does not hold`, in
order, stopping at the first one — it used to evaluate every proposition and
say `<text> is false` with no position.

Control experiment, on a scratch module with two examples: `then=(out0.Inner
== nil, out0.Inner.Qty == 2)` on a nil `Inner` → `then[1] out0.Inner.Qty == 2
panicked: ...` (the engine before: the measured code's `log.Printf` line);
`then=(out0.Qty == 3, out0.UnitMicros > 0, out0.UnitMicros == 75_000_000)` →
`then[2] out0.UnitMicros == 75_000_000 does not hold` on both engines.

### An example that fails inside its own subtest

A setup may open subtests of its own (`given=(t.Run("inner", …))`), and the run
writes what they say under **their** name. The finding carries it anyway: the
output of every subtest below an example belongs to that example, while the
verdict stays where the runner put it — a passing subtest after a failing one
must not overwrite the example's answer.

If the subtest falls without a word (`t.FailNow()`, a helper that swallows its
own output), the finding names it. "The run said nothing" is true and useless;
measured on a pilot, three control arms of one example all said it, and telling
them apart took a separate database probe.

```
$ x3 case ./subtest        # given=(t.Run("inner", func(alt *testing.T) { alt.Errorf("the inner check fell") }))
echo.go:16 (Echo): example_failed
	the inner check fell

$ x3 case ./subtest-mute   # given=(t.Run("mute", func(alt *testing.T) { alt.FailNow() }))
echo.go:16 (Echo): example_failed
	the subtest "mute" failed inside this example and said nothing there
```

A finding longer than 300 bytes is cut, and the cut always ends on a **whole
letter**: a byte limit is a letter boundary only in ASCII (`é` is two bytes, `—`
three), and a cut through the middle of one leaves a byte no terminal can print.
The cut steps back to where that letter starts, so the line may come out a byte
or two short but never broken. Every place the engine shortens a text by bytes —
this finding, a `x3 mutate` survivor line, an observed `x3 live` body, a body
name in `x3 arch` — goes through the same helper:

```
$ x3 case ./long           # a finding of 299 × "a" followed by "é"
echo.go:16 (Echo): example_failed
	aaaa…aaaa                  # 299 bytes, valid UTF-8; a byte cut gave 300 and a broken "é"
```

The first three are answers the toolchain gave; the last four are refusals made
**before** anything runs.

### Settings

Optional — an example lives in the source, not the configuration:

```json
{ "case": { "exclude": ["internal/legacy/**"],
            "imports": ["net/http/httptest", "typeset \"example.com/lib/text/core\""],
            "timeout": "2m", "workers": 8 } }
```

`imports` is the pool above, each entry `[<name> ]<path>` — the same grammar the
`//x3:import:` directive uses, because one declaration read two ways would be
valid in one place and malformed in the other. `timeout` (default `1m`) is applied to the test binary **and** to the toolchain
call around it; only the first would leave a run that hangs downloading a
dependency waiting forever. `workers` is how many packages are measured at the
same time — see **[what a run costs](case-speed.md#x3-case-what-a-run-costs)**, where the
cache that skips a package entirely is written down too.

### The report

```json
{ "version": 1, "root": ".", "config": "x3.yaml",
  "findings": [ { "file": "wallet.go", "line": 8, "target": "Add",
                  "code": "example_failed", "message": "out[0] = 5, want 6" } ],
  "cached": ["internal/money"],
  "slowest": [ { "file": "wallet.go", "line": 8, "target": "Add", "seconds": 0.004 } ],
  "summary": { "files": 1, "packages": 1, "cases": 1, "passed": 0, "findings": 1 } }
```

`passed` is counted separately from `findings` on purpose: "no findings" and "no
examples" are not the same sentence. `cached` names the packages this run did
**not** measure, and `slowest` the examples it did — both are below.

<!-- x3-dist version=v0.400.0 capabilities=ec717d094063fc3a0dacf4abe39dacbcbcda3d619c2a0a6a56a82e10cca4688c template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
