# x3 documentation

One page per capability: the directive line, what it catches, a red and a green
example, the settings it reads - all generated with the binaries, in one run.

[What x3 is](../README.md) - [the lookup tables](../REFERENCE.md)

**Current version: `v0.393.0`**

| Page | What it covers |
|---|---|
| [Directives in the source](scan.md) | the `//x3:` dictionary, the scopes a directive may sit in, the report and its expectations |
| [Where a directive may sit](layout.md) | the placement the Go formatter writes, measured by the engine itself, so that a formatting run cannot move a directive behind your back |
| [Where a pattern binds](patterns.md) | how `^` and `$` are read against a file, and where a line ends |
| [Inline examples that run](case.md) | an example that calls the declaration it sits on, with a state given to it and an aspect of the result asserted |
| [An example on the package itself](case-package.md) | a package whose only work is a registration side effect, the claim its import list makes, and the proposition that dies with a deleted line |
| [The names an example may reach](case-imports.md) | a package no source file can import, a package its path cannot spell, and the two places a declaration may be written |
| [The type an example declares](case-types.md) | a fake with methods, written in a comment and alive only inside the generated test, next to the declaration that serves nothing |
| [The setup every example in a package shares](case-fixture.md) | a file neither the product nor a test, built only for the examples, and the declarations it may not hide |
| [Examples behind a build tag](case-tags.md) | the tag a package must be built with, the run that carries it, the examples a run refuses to pass over in silence, and the ones only a person asks for |
| [What a run says](case-findings.md) | the finding codes, propositions that stop at the first failure, the settings and the report |
| [What a run costs, and what it does not pay twice](case-speed.md) | packages measured beside each other, a package not measured again, and the time each example costs |
| [A run narrowed to one file or one example](case-only.md) | the target that names a file or a line, the block a line belongs to, and the verdict a narrowed run is not allowed to store |
| [JavaScript examples](case-js.md) | the same example line above an exported function of an ES module, run by node in one process, cached by every file the module imports, and red when the module needs a browser |
| [Dart examples](case-dart.md) | the same example line above a top-level Dart declaration, compiled into one generated program and run by dart in one process, cached by every file the library imports, red when the library needs Flutter |
| [One language outside comments](lang.md) | the dictionary run in reverse: the allowed language, and every token outside it |
| [The words a language reserves](lang-keywords.md) | the keywords of the language being read, which no dictionary carries and which arrive as a finding at every occurrence |
| [The three scopes of a language run](lang-scope.md) | which files are read, whether their strings are read at all, and the names of files and directories that no file's content ever carries |
| [The field name written inside a string](lang-fields.md) | the keys of a structured log line, read as identifiers even where a project has declared its strings free |
| [Names in every layer](lang-layers.md) | the names a project declares outside Go - script, style, markup, settings, translations, schema, fixtures - each read where it is declared, never where it is used |
| [The shape of the project](arch.md) | the import graph and ten further rule kinds, against the components a project declares |
| [Does anybody touch this file](arch-pairing.md) | the counterpart a file must have, the two questions it can be asked, and which files are asked at all |
| [Which files the rule is about](arch-pairing-subjects.md) | the property that says what a pairing rule measures, why it is neither an exemption nor an exclusion, and the elimination that is counted |
| [The example that stands in for a counterpart](arch-pairing-example.md) | the inline example a migrated test leaves behind, what makes it count, and the price of declaring it |
| [The one line a rule may not reach](arch-exemptions.md) | the reason a violation is excused with, the place that reason binds, and the exemption that stopped excusing anything |
| [Where a restricted value may appear](arch-flow.md) | the places a handle may stand in, and why asking about it is not one of the escapes |
| [Prose is not code](arch-prose.md) | the comment syntax that tells a rule's reading apart from the file's story, in every language and not only in Go |
| [The two sets a rule compares](sets.md) | the consistency kind, the extractors that read each side, and the escape hatches they carry |
| [The tree read as a set](sets-tree.md) | the paths themselves as one side of a comparison, so that a directory missing the very file a rule requires is still asked about |
| [The engine read as a set](sets-roster.md) | the checks a settings file puts in force, the commands the binary carries, and the calls a gate script really makes |
| [The container a value sits in](sets-region.md) | the section, block or card a value was written inside, carried into the set so it can be weighed against what the value itself says |
| [Is this call inside that condition](sets-holds.md) | the region turned from a name into a question, so that a value counts only when the container it sits in holds what it should |
| [Where the container ends](sets-closing.md) | the closing pattern that turns a boundary into a two-ended region, so that the values inside a block are read without the ones written below it |
| [The names a template calls](sets-template.md) | the root names a markup expression reads, the names the script beside it offers, and the mixin chain that is followed rather than listed |
| [One name, one source in a component](sets-members.md) | the names a component writes onto its instance, read across its mixin chain, each with the file that declares it, so that two mixins naming the same method are red before the screen crashes |
| [A list that names two names them all](sets-complete.md) | the comparison that reads every line, block or region as its own list, so that a list naming some members of a set and not the rest is red by the members it leaves out |
| [Lists that may only shrink](freeze.md) | a measured set or a number frozen to a baseline that growth turns red |
| [The exported API, which may only grow](surface.md) | a removal or a changed signature is red, and the finding names who breaks |
| [Today's findings, frozen](baseline.md) | adopting a gate on a tree that is not clean yet, without a thousand reds |
| [A gate baseline](baseline-gate.md) | the run that names only the red born after it, so nobody reaches for a clean tree to tell today's debt from yesterday's |
| [The sentence that says why a debt is held](baseline-why.md) | the reason written next to a record by hand, carried through a file the engine regenerates, and what becomes of it when the debt is paid |
| [A baseline belongs to the root it measured](baseline-root.md) | the coordinate system every recorded path lives in, and the narrower run that reads a mismatch as a debt paid |
| [A baseline keyed by identity has no root](baseline-identity.md) | the debt record that carries no path, the narrowed run it lets through, and the judgment that run may not make |
| [A baseline two branches write](baseline-parallel.md) | the split that keeps two regions out of one file, and the derived field a merge quietly gets wrong |
| [One debt, one file, one writer](baseline-segments.md) | the split that gives a region or a rule its own baseline file, and the two axes a part may own |
| [Changes that must not travel alone](docs.md) | a change under one path that requires a change under another in the same diff |
| [The settings, written one way](fmt.md) | the configuration and its parts rewritten with comments and key order kept |
| [Credentials in the source](secrets.md) | credential formats in any text file, masked in the report that names them |
| [The comment diet](comments.md) | comment blocks over a limit, with the ratio to code kept as a warning |
| [Who uses this file](uses.md) | every file against the mentions the rest of the tree makes of it, and the files nobody names |
| [Open work, measured](boxes.md) | every box against the criteria that would prove it done, in both directions |
| [The directory a command criterion runs in](boxes-workdir.md) | the working directory a run measures its commands in, declared by the project and stamped in every report |
| [A criterion that brings its own expectation](criterion-expect.md) | one kind is one runner, and the line names which of that runner's expectations weighs it |
| [Work that is not needed yet](criterion-condition.md) | the condition written beside a box, in the same words as its criteria |
| [Criteria that stopped measuring](boxes-suspect.md) | the criterion that cannot fail, and the selector whose name has left the tree |
| [A departure that never happened](boxes-gone.md) | the criterion that says a path is gone, asked whether the path was ever there |
| [Three modes of a work list](modes.md) | open, deferred and archived work, and which of the three a run reads |
| [Before a name is removed](holds.md) | which criteria hold a name that is about to be deleted, including the selector patterns a search cannot find |
| [Which hold is really a hold](holds-weight.md) | the place a criterion looks at, weighed against the file being asked, and the record the engine refuses to decide |
| [A name that lives outside the list](holds-elsewhere.md) | the gate scripts and workflow files a name is called from, declared because no engine can guess them |
| [What a gate's line holds](holds-selectors.md) | the selector a gate hands its runner and the package its step runs, both read by declared patterns, next to the bare word that cannot be weighed |
| [Files no compiler reads](syntax.md) | JSON, YAML, TOML, SQL and the rest, parsed anyway; a missing parser is red |
| [A forbidden list the database writes](syntax-fromdb.md) | the values nobody can keep by hand, read at gate time and searched as literal text |
| [The file a shell decodes before it runs it](syntax-encoding.md) | the bytes a parser reads its own way and the shell reads another, and the mark that settles it |
| [The parser that reads the name](syntax-content.md) | the outside parser that decides what to read from the file name and passes a file it never checked, and the content handed to it instead |
| [The word another language owns](syntax-ignore.md) | the lines a denied pattern catches but must not count, excluded in the grammar the credential scan already uses, and the exclusion that stopped excluding anything |
| [Where the pattern does not look](syntax-outside.md) | the container a fallback declares for itself, counted out of scope rather than excluded, and the match a line-by-line search would have to cross a line end to see |
| [Which files the check is about](syntax-subjects.md) | the subject set bound to what a file holds rather than to where it sits, and the elimination that is counted |
| [What a check does not read](syntax-scope.md) | the file a source glob takes but the check must not weigh, and the comment that explains the rule rather than breaking it |
| [A change that stays in its lane](scope.md) | a declared lane, and the change that enters it and also reaches outside |
| [Only the tests a change can reach](test.md) | the unit graph, the cache, and what the measurement honestly shows |
| [One call per unit, one database per unit](test-isolation.md) | what a shared process and a shared database hide, and what the isolation costs |
| [A skipped test is not a green one](test-skipped.md) | counting what the runner skipped, and the policy that makes it red |
| [The test you forgot to write](mutate.md) | the code broken on purpose, and the behavior no test noticed |
| [What a mutation run breaks, and what it says](mutate-findings.md) | the operators, the text mutations, the fail-closed codes, and the findings a run names |
| [Traffic, written down](record.md) | a run of the application recorded, redacted before it reaches the disk |
| [The recording, sent again](replay.md) | compared field by field, with what is allowed to differ written down |
| [The live world, before the command](guard.md) | `sql`, `http`, `exec` and multi-step trials, each one a warning or a block |
| [A guard that builds what it measures](guard-trial.md) | the teardown a trial runs whatever happened, so a gate that sets data up is not the thing that leaves it behind |
| [A trial that asks and then chooses](guard-branch.md) | the condition a step runs behind, and the value one step hands to the step after it |
| [The reds a live gate starts with](guard-baseline.md) | freezing the checks a running system fails today, so that a new failure is the only one that speaks |
| [Two schemas, one question](guard-rows.md) | the row set a query answers with, weighed against the row set a second connection answers the same question with, and the difference named row by row |
| [Every item in the source, proven after it changed](guard-proof.md) | each item a pattern finds in the source held to a proof row a query returns, newer than the item's last change in git |
| [The setting on paper against the setting in force](effective.md) | a recorded value compared with the value the running system actually uses |
| [How much of this engine actually runs](adoption.md) | the project measured against the engine's own command table |
| [How the engine is called](adoption-invoke.md) | the spelling a project calls the engine by, the prose and the printed lines that are not calls, and where the line between them is drawn |
| [Binding the gate without a permanent red](adoption-policy.md) | the policy object, the laws an exception carries, and the finding that audits the exceptions themselves |
| [What is left of a migration](retire.md) | the files a project put on a ledger to delete, counted on every run beside the share of the beginning that is already gone |
| [The version, and how it updates itself](update.md) | the embedded tag, the self-update, the pinned checksum and the minimum version gate |
| [The environment a measurement needs](environment.md) | the variables a project declares a run cannot measure without, and the commands the contract binds |
| [The program a command name means](commands.md) | a declared command resolved before it runs, so a failure names the program that actually ran rather than the name that was written |
| [A command started to measure cannot wait for a person](unattended.md) | the console a measured child never inherits, the stdin it already reads as empty, and the streamed run this rule deliberately leaves alone |
| [A run leaves nothing behind](leftover.md) | the processes a run started and did not take with it, counted from the container they cannot escape rather than guessed from their names |
| [A fresh database for this run](testdb.md) | a template cloned per run, migrated, dropped, and the leftovers collected |
| [Getting the database ready](testdb-setup.md) | the ordered steps a fresh database is prepared with, and the variables each one is handed |
| [The variables the wrapped command is handed](testdb-run-env.md) | the names a wrapped command reads its fresh database under |
| [Speed, the cache, and what a run leaves behind](speed.md) | measured timings, the incremental cache, and the files the engine reads back |
| [One configuration, split across files](configuration.md) | `include`, how lists and objects merge, and a real `x3.yaml` from a live project |
| [A region that runs on its own](configuration-regions.md) | `extends`, the anchor a region measures against, and why a combiner names its parent instead of copying it |
| [Changing one field for one run](configuration-overlay.md) | the settings fragment a run lays over the configuration, the list entry it finds by name, and the narrowing that makes an experiment measure one rule |
| [The rules an engine carries](profile.md) | a rule set called in one line, and the tokens a project fills in so one rule can be measured many times |
| [A rule written once and measured per item](profile-items.md) | an item that fills more than one token at once, a token declared free text, and a rule the project writes itself |
| [What a project changes about a rule it did not write](profile-override.md) | the fields it replaces, the rule it switches off with a reason, and the line that stops pointing at anything |
| [What the engine carries today](profile-library.md) | the rule sets, rule by rule: what each one measures, what it asks the project for, and what was measured and deliberately left out |
| [A rule is declared where it applies](placement.md) | the region a rule's paths fall in, the settings file that has to hold it, and the rule that weighs two regions and belongs to neither |
| [Releases, and calling the engine from another project](releases.md) | reproducible builds, and the gate script that pins a tag and a checksum |
| [The gate itself, running in parallel](gate.md) | the steps in the settings rather than in a script, each with the exit it expects, run at once instead of one after another |
| [What this project asks of the engine](config.md) | the generated inventory: shortcuts, declared and idle capabilities, and every gate step with its scope |
| [Running the work itself](do.md) | the build, the services and the deployment, declared as steps instead of written as a shell script |
| [Making the release itself](release.md) | the binaries built twice, the pages generated from one source, and the gates that run before anything is written |
| [Writing the documents the engine measures](emit.md) | the generated work list, plan or status page produced from a report through the project's own template, and the check that says when the copy on disk stopped matching |
| [Is the release really published](published.md) | the tag a publication announces, measured in every repository and on every remote, and against the commit that carries the announcement |
| [What a change actually reaches](symbols.md) | a table of normalized declaration hashes, stable across gofmt and comment edits, so a cache can be given the proof it is missing |
| [How the engine reaches git](git.md) | every git call through one package, and one declared sentence when git is not on the machine |
| [A configuration that cannot call git](gate-forbid.md) | the programs no step may invoke, declared by the project, measured in the command position only |
| [A snapshot the cache keeps](snapshot.md) | the tree as the last runs saw it, and what has moved since - asked of the cache, not of git |
| [A change read without git](scope-snapshot.md) | the change a gate measures is what moved since the last run, read from the cache |
| [A cache record lives as long as the code that wrote it](cache-code.md) | the salt and the result file carry the code digest of the command, not the release tag, so a release that does not touch a check keeps its results |
| [Where a run's wall clock goes](phases.md) | the phase line a gate run can print, the two counts that do not depend on the machine, and the work that is remembered instead of repeated |
| [Gaps we know about](gaps.md) | what is not built, said plainly, next to what is |
| [Gaps in what a work list can say](gaps-work.md) | the bounds of the open-work list, the examples that run beside it, and the one language the gate speaks |
| [Gaps in what a run reaches](gaps-outside.md) | the bounds that begin where the source tree ends: the release it pulls, the toolchain it mutates through, the traffic it records, the live world it asks, and the database it borrows |
| [Full-length screenshots](shot.md) | every page at every width and theme, captured to its own length by a headless browser that starts and ends with the run, signed in when a session is given, driven by a step list in one tab, with a network record and a layout audit on the same browser |
| [One processor budget per machine](machine-budget.md) | every x3 running at once shares one budget, held as slots that die with the process that held them |
| [A scope an agent cannot leave](hook-scope.md) | an agent hook that refuses every read and write outside the paths a scope file allows |
| [Control experiments, and the documentation gate](experiments.md) | every capability proven able to go red, and the gate that keeps these pages current |

<!-- x3-dist version=v0.393.0 capabilities=986bfe3219b59b08426acdba6587e53c63ef53f6aa714991703cf7b632e5ed47 template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
