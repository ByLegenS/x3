# Lists that may only shrink

[The pages](INDEX.md) - [what x3 is](../README.md)

## `x3 freeze`

**What it catches:** a list that was only ever allowed to get shorter, growing —
the exported surface of a core package, the symbols a binary needs, the debt
somebody promised to pay down.

```
x3 freeze [-config <file>] [-out <file>] [-update] [dir]
```

```json
{ "freeze": { "baselines": [
    { "name": "core-surface",
      "sources": ["internal/core/**/*.go"], "exclude": ["**/*_test.go"],
      "set": { "from": "go", "select": "exported" },
      "file": "baselines/core-surface.json" } ] } }
```

`set` is the same extractor `consistency` uses — `go`, `json` or `regex` — so a
baseline can freeze anything a set can be read from, and it carries the same
`skip`, `comments` and `syntax` fields. `exclude` is read **first** and held to
the same law as everywhere else (`dead_exclusion`, `empty_scope`, `[]` is exit
`2`). Unlike `arch`, a baseline's exclusions are **not inherited**: baselines in
one file rarely read the same tree, and an inherited pattern would be dead — and
therefore red — for the narrow ones.

### The direction is the whole point

| Measured against the baseline | Result |
|---|---|
| a value that is not frozen | **red** — `baseline_grew`, named |
| a frozen value that is gone | green, counted as **shrunk** |
| nothing measured at all | **red** — `empty_scope` |

`-update` decides **per entry, not per baseline**: every entry that moved the
allowed way is recorded, and every entry that moved the other way is refused by
its own name and **keeps its frozen number**. That refusal is the gate: an update
that accepted growth would zero the baseline on every run. Shrink is recorded,
because punishing somebody for deleting dead code teaches people to keep it, and
a record nothing measures any more is dropped.

```
x3 freeze -config x3.yaml -only document-length -update
REFUSED document-length docs/big.md: the measurement is above the frozen one; a baseline only shrinks
x3 freeze: 1 baseline(s) - 1 entries recorded, 1 refused
```

⛔ One entry's debt does not swallow another's repayment. All-or-nothing writing
left a shrinking file frozen at its **old, higher** number, so that file could
grow back to the old ceiling with the gate seeing nothing — and a dead record
whose own red reads *"refresh with `-update`"* could not be cleaned until an
unrelated growth somewhere else was fixed. Measured 2026-09-22 in a pilot
repository: 5 shrinks and 3 repaid floors were thrown away together with the 11
growths that were rightly refused. A key the baseline has never held is refused
too: a new key is a new debt, not a smaller one. In `seal` mode the same law
reads as "a file whose sealed content changed is refused by name, while a new
file is still sealed" — one broken claim does not stop another from being made.

`-update` then **measures again and reports what is left**, so its exit code
means what a plain run's does. Recording a baseline is not the same as passing:
a document above a `cap` is never written anywhere, so an update had nothing to
refuse and used to exit `0` on a tree the plain run called red. An update keeps
its report off stdout; pass `-out` for the post-update JSON.

A missing baseline file measures against an empty set — red until the first
`-update`. A baseline that cannot be measured is `empty_scope`, not a quiet pass.

### The count mode

**What it catches:** a number growing where freezing the *set* of keys would say
only "this document was already on the list", and 1471 lines turning into 1499
would pass in silence.

```json
{ "freeze": { "baselines": [
    { "name": "document-length", "sources": ["docs/**/*.md"],
      "count": { "of": "lines", "min": 1000, "max": 1500 },
      "file": "baselines/document-length.json" } ] } }
```

A baseline writes `set` or `count`, never both.

| `of` | The key | The number |
|---|---|---|
| `lines` | the file | how many lines it has |
| `matches` | the file | how many times `match` occurs, counting **every line** |
| `files` | the directory | how many files it holds |
| `bytes` | the file | how big it is in bytes |

`min` is where the gate starts looking — without it the baseline would list every
file in the repository. `max` is a **cap that takes no debt**: a key above it is
red whatever the baseline says, and `-update` leaves it out. A cap that could be
frozen would be a request, not a limit. The frozen file carries the numbers, so
a reviewer reads the debt instead of counting it.

| Measured against the baseline | Result |
|---|---|
| a key the baseline does not hold | **red** — `baseline_grew` |
| a number above the frozen one | **red** — `count_grew`, both numbers named |
| a number below the frozen one | green, **shrunk**; `-update` records it |
| a number above `max` | **red** — `above_cap`, never written |
| a key the baseline holds and nothing measures | **red** — `dead_key` |
| nothing measured at all | **red** — `empty_scope` |

The last two are where the modes part: in the set mode a value that is gone *is*
the shrink, but here a key without a number leaves a ceiling standing for a file
that may come back at its old size.

### A floor under a frozen count

**What it catches:** a rule that punishes **smallness**. *A part carrying one
or two files should be rare* — a project splitting a directory into thirty
folders of two files is exactly as unreviewable as the one hundred-and-sixty
file directory it came from. Everything above freezes a ceiling, so that
sentence had no way of being written: the number is allowed to fall to one, and
falling is what the rule forbids.

```json
{ "freeze": { "baselines": [
    { "name": "small-parts-are-rare",
      "sources": ["**/*.go"], "exclude": ["**/*_test.go"],
      "count": { "of": "files", "below": 3 },
      "file": "baselines/small-parts.json" } ] } }
```

`below` is `min` read from the other side: `min` watches the keys **above** a
number, `below` watches the keys **under** one. Writing it turns the frozen
number from a ceiling into a **floor** — and that is the whole declaration.
The direction is not a separate flag, because *"which side am I looking from"*
and *"which way may this number not move"* are one question, and two fields
would let a settings file answer them differently. `min` and `below` together,
or `max` beside `below`, are configuration errors for the same reason.

| Measured against a frozen floor | Result |
|---|---|
| a key under the floor that the baseline does not hold | **red** — `baseline_grew` |
| a number below the frozen one | **red** — `count_fell`, both numbers named |
| a number above the frozen one | green, **shrunk**; `-update` records it |
| a key that rose out of the window | green, **shrunk** — the debt was paid |
| nothing measured at all | **red** — `empty_scope` |

The fourth row is where the two modes genuinely part, and the control
experiment measures it on one tree: a directory whose count went from the
frozen `3` to `4` is `count_grew` under a ceiling and a **debt repaid** under a
floor. Under a ceiling a key that stops being measured is `dead_key`, because a
file may come back at its old size; under a floor, leaving the window is the
only way the debt can be paid, and calling it dead would put a red on the one
outcome the gate exists to produce.

`-update` follows the direction too: it refuses a number that **fell**, and it
drops the keys that left the window. What the run prints follows it as well —
`SHRUNK … above the frozen baseline`, and a refusal that says *"the measurement
is below the frozen one; a frozen floor only rises"*. A sentence that is true in
one mode and false in the other is worse than no sentence: it sends the reader
looking the wrong way.

**What is not here:** a floor with no baseline. `cap` is the ceiling that
freezes nothing; its mirror — *"this directory must always hold at least three
files, and owes nothing"* — is not built.


### The seal

**What it catches:** a line quietly removed from something already published — a
migration that ran in production, a fixture another team pinned to, a contract
file. `set` and `count` cannot say this, and the reason is that both measure
**loosening**: a value that is gone is a shrink, a number that fell is debt
repaid. For a published file there is no such thing as loosening. Adding a line
and removing one break the same promise, and today removing one is green.

```json
{ "freeze": { "baselines": [
    { "name": "published-migrations-are-sealed",
      "sources": ["migrations/*.sql"],
      "seal": { "of": "content" },
      "file": "baselines/migrations.json" } ] } }
```

The baseline holds a fingerprint per file, and the file it lives in is readable:

```json
{ "name": "published-migrations-are-sealed", "count": 2,
  "seals": { "migrations/001_first.sql": "sha256:519a1e8e…" } }
```

| Measured against the seal | Result |
|---|---|
| a sealed file whose content changed | **red** — `seal_broken`, both fingerprints named |
| a sealed file that is gone | **red** — `dead_key` |
| a file the seal does not hold | green — a new migration is not a broken promise |
| the same, under `"every": true` | **red** — `unsealed`; the class is sealed as a whole |
| the baseline file does not exist | **red** — nothing is sealed yet |
| nothing measured at all | **red** — `empty_scope` |

`-update` **only adds**. It records files the seal does not yet hold, and it
refuses to rewrite a fingerprint that changed or to drop one that vanished — a
seal that rewrites itself seals nothing. Lifting a seal therefore means editing
the baseline file by hand, which is a diff somebody reviews.

**A class sealed as a whole.** Some sets are not a growing list but a closed
class — the files that carry a project's own law, a contract nobody may extend
quietly. There, a file the seal does not hold is the dangerous one: its content
is never measured, so a new file dropped beside the law reads as law and the gate
stays green. `"every": true` makes an unheld file `unsealed` and red. The default
stays `false`, because the common case really is a growing list. `-update` still
only adds, so a legitimate new member of the class costs exactly one reviewed
diff — which is the point: the addition is seen.

The missing-file row is the one that is easy to get wrong. A seal greets an
unknown file with green, so a seal that was never applied would be green
forever; the baseline file's **existence** is the project's statement that it has
sealed something, and its absence is one red until the first `-update`.

**What a seal does not measure:** the bytes on disk. It fingerprints the text the
engine reads, with line endings normalised, because a byte-exact seal would turn
red on a CRLF checkout with the content untouched — and a gate that depends on
how the tree was checked out is switched off the first time it fires. A file
whose *only* change is its line endings keeps its seal.

### A cap with no baseline

**What it catches:** a document that must stay short and owes nothing — a status
page, a handover note. With `count` that sentence cannot be written: putting the
cap above `min` freezes every file between the two at today's size.

```json
{ "freeze": { "baselines": [
    { "name": "status-page", "sources": ["docs/status.md"],
      "cap": { "of": "lines", "max": 300 } } ] } }
```

A baseline writes exactly one of `set`, `count` and `cap`. A key at or below
`max` is green and nothing is recorded; above it is `above_cap` with both
numbers named; nothing measured is `empty_scope`. A cap refuses `file` (nothing
is frozen), `min` (it already reports only what is above `max`) and `policy` (a
limit that can be downgraded to a warning is not a limit). **A cap is always
`block`**, and `-update` cannot reach it — but it must not therefore call the
run green, so an update reports a violated cap like any other run.

**A line cap does not see a long line.** A handover note kept to 150 lines can still
grow to hundreds of kilobytes when every line is a paragraph. `of: bytes` counts
the file's size, and the finding names the unit: `"docs/note.md" is 41000 bytes,
above the cap of 40960 bytes; a cap takes no debt`. To hold both, write two caps
on the same file under two names — one `of: lines`, one `of: bytes` — so each
goes red on its own.


### A cap that follows what the file is generated from

**What it catches:** a generated page that outgrew its source. A published page
is written by a run, not by a hand: its length is the length of the source it is
generated from, plus whatever the template adds. A `max` written by hand measures
something else — whether a capability was documented — and the source already
says that. Measured over one night, 2026-09-22: five releases, four of them red
on a page that had grown by exactly the one line a new capability adds, each
raised by hand to the number the release printed.

`follows` replaces the ceiling with an **allowance**: the measurement is the
generated file minus its source, the allowance is frozen, and a frozen number
only shrinks. The cap then grows with the capability list without anyone
touching a number, while a line the generator leaks has nowhere to hide.

```json
{ "freeze": { "baselines": [
    { "name": "every-page-follows-its-source", "file": "pages.yaml",
      "sources": ["publish/docs/*.md"],
      "count": { "of": "lines",
        "follows": { "of": "section", "match": "^## {name}$",
          "until": "^## ", "sources": ["docs/GUIDE.md"], "allowance": 4 } } } ] } }
```

| what moved | the reading |
|---|---|
| the source region grew and the page grew with it | green; the allowance did not move |
| the generator leaked one line | red — `page_outgrew_its_source`, naming the page |
| the source shrank and the page did not | red; the page runs further past its source |
| the allowance shrank | recorded by `-update`; a grown one is refused by name |
| a page the baseline never held, within `allowance` | recorded by the run itself: `RECORDED` |
| the same new page, above `allowance` | red — a new page above the family's share is a new debt |
| the page is generated from no region (`exclude`) | measured by its hand-written `max` |

`allowance` is the **family's** share: the lines the same template adds to every
page it writes. Declare it and a page the baseline has never held is written into
the baseline **by the measuring run**, with the line `RECORDED <page>: a new page
within the family's allowance of N`; above that number the page is a new debt and
the red names both figures. Elsewhere a key the baseline never held is refused,
and rightly — a new thousand-line file is new debt no run may absolve. A share is
not: it is the template's known constant, and refusing it made every newly
documented capability block the release until a hand wrote the number that the
allowance already knew. What is recorded is the page's **measured** share, never
the allowance, so an allowance admits a page once and licenses no growth
afterwards. Without `allowance` the family keeps the stricter reading.

Two measurements. `of: section` reads the region that carries the measured
file's own name: `{name}` in `match` is filled with the file's name, and the
region ends where `until` says the next one begins. `of: matches` counts how
many times `match` is written across the source, which is how a front page or an
index carrying **one line per capability** is measured — there the source is not
a region but the number of them. A followed measurement takes no `min`, `max` or
`below`, because the frozen allowance is the threshold, and it keeps a `file`:
an allowance measured afresh every run forbids nothing. That is why it is
written as `count` and not as `cap` — a cap has no memory. A source that cannot
be found counts zero, so the whole page reads as allowance and the run is red:
a page whose region was deleted is not a page that may stay.

<!-- x3-dist version=v0.398.0 capabilities=2dcff52523f4f68ab6b5854192544c499782f9561976a69496bd3af5d8ef1f75 template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
