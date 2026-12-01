# Every item in the source, proven after it changed

[The pages](INDEX.md) - [what x3 is](../README.md)

## Every item in the source, proven after it changed

**What it catches:** code that talks to an outside service and was declared
working without ever being tried against it. The test credentials were there,
the provider's test environment was there, and no request was sent: the path was
wrong, and production answered `404` on the first real call. A written rule
("try it on the test environment first") did not hold — measured in a
production repository, it was broken twice in two days, because nothing turned
red when it was.

The question has a shape: *every item the source names must appear in a set of
proofs, and each proof must be younger than the code that names it.* The items
come from the tree, the proofs from a query, the age from git.

```yaml
live:
  guards:
    - name: every-provider-path-was-tried-on-a-test-environment
      kind: sql
      dsnEnv: APP_DB_DSN
      query: >-
        select path, max(seen_at) from provider_requests
        where environment = 'test' and status between 200 and 299 group by path
      proves:
        sources: ['internal/providers/**/*.go']
        match: '"(/v[0-9]+/[a-z0-9_{}/.-]+)"'
        changed: file
        prefix: true
        exempt:
          - value: /v1/payouts
            reason: the provider offers no test environment for payouts
```

| Field | Required | Meaning |
|---|---|---|
| `sources` | yes | the files the items are read from, as globs from the configuration's directory |
| `match` | yes | a pattern with **exactly one** capture group; what it captures is the item. Comments and the engine's own directive lines are not read: a path named in a sentence is not a request |
| `changed` | no | `file` (default): the item changed when its file last changed. `dir`: when any source file in its directory last changed |
| `prefix` | no | a proof row that **begins with** the item proves it — the source holds a path's fixed head, the proof the full template the request was sent to |
| `exempt` | no | one `value` and its `reason` per item that needs no proof; a reason left blank refuses the file |

The query answers with **two columns**: the item, and the time it was proven —
a timestamp, a Unix second or RFC 3339 text. A row that comes back twice keeps
its newest time. What counts as a proof (which environment, which status) is
the query's to say, not the engine's.

### When an item changed

**A file, not a line, by default.** Measured in a production repository: a
provider adapter's path constants were written in one commit; the next commit
changed how the request was built, in the same file, and did not touch the
constants' lines. Asked by line, a proof taken after the first commit stayed
green after the second. Asked by file, it turned red, which is the direction a
check may be wrong in. `dir` goes one step further, for code that builds the
request in a sibling file.

**The commit time, not the author time.** `git commit --amend` keeps the author
time: a change folded into a commit after the proof was taken would look older
than the proof. The commit time moves on every rewrite, so a rebase asks for a
new proof instead of hiding an old one.

**An uncommitted change is now.** No proof recorded so far can be newer than
it. The order this asks for is the honest one: commit, send the real request
from the committed code, then run the gate. A file git does not know at all
counts the same way: when it changed cannot be told, so no proof can be newer.

### What turns it red

```
BLOCK every-path-proven (sql): 1 finding(s): an item with no fresh proof, or an exemption nothing needs
	want: every "\"(/v1/[a-z{}/]+)\"" in src/*.go proven after its file last changed
	got:  2 item(s) in 1 file(s), 1 exempt, 1 proof row(s)
	stale: /v1/orders (src/client.go:4) has uncommitted changes; commit, then prove the committed code
```

| Finding | Meaning |
|---|---|
| `unproven: <item> (<file>:<line>)` | no proof row names it |
| `stale: ... changed <t>, after its newest proof <t>` | proven once, and changed since |
| `stale: ... has uncommitted changes` | the code it was proven on is not the code in the tree |
| `stale: ... has a proof row with no time` | the second column was NULL |
| `dead exemption: <item>` | the exemption names an item no source carries any more; a stale exemption is how a check goes quietly blind |

The names are printed on stderr under the guard's line and carried in the
report as `findings`, capped at twenty with the rest counted.

### What it refuses to call green

- an **empty variable** where the DSN should be: `ERROR ... environment
  variable X is empty; the proofs cannot be read`, exit `2` — the run measured
  nothing, and says so apart from a red it measured;
- `sources` that **match no file**, and a `match` that **finds no item** with
  nothing exempt: a check over an empty set proves nothing;
- a query answering with anything but **two columns**, and a second column that
  is not a time.

### Where it reads

The source files are read through the engine's walk and git through its one
door, so both enter the step's read ledger: a gate step running this guard
declares the regions its `sources` lie in, like any other step.

Control experiments: `proof expectation control experiment` (no database —
the empty variable, the reason left blank) and `proof expectation database
control experiment` (`needs: X3_PG_ADMIN` — proven, unproven, stale, the dead
exemption and the prefix) in this repository's own gate, over
`internal/live/testdata/proof`.

<!-- x3-dist version=v0.394.0 capabilities=6d3e062653c1e99267e9fd8f8a619f361c58117026d070ec16447b11d4f07f65 template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
