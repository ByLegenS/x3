# Files no compiler reads

[The pages](INDEX.md) - [what x3 is](../README.md)

## `x3 syntax`

**What it catches:** a file no compiler reads going out broken — a template, a
settings file, a script the browser loads at run time. The server still answers
200 and the screen is simply blank.

```
x3 syntax [-config <file>] [-out <file>] [-check <names>] [-baseline <file>] [-update-baseline] [dir]
```

The gate does not guess which parser a file wants; a project declares it, and
each check is exactly one of four kinds:

```json
{ "syntax": { "checks": [
    { "name": "every-settings-file-parses", "sources": ["**/*.json"], "as": "json" },
    { "name": "browser-scripts-parse", "sources": ["ui/**/*.js"], "run": ["node", "--check"] },
    { "name": "no-escaped-quote-in-an-attribute", "sources": ["ui/**/*.html"],
      "deny": "=\"[^\"]*\\\\'",
      "reason": "a backslash escape inside an attribute is not valid here" } ] } }
```

`as` names a parser the engine carries — `yaml`, `json`, `toml`, `css`, `js` and `esm`.
The first is what the engine's own settings are written in; the others are there
because a project it checks may hold them. The list stays this short because a
format half-understood is worse than one not understood at all. A finding names
the file, the line and — where the parser knows it — the column, with the
parser's own sentence:

```
BLOCK ui/style.css:2:27 (browser-styles): does_not_parse
	the "{" opened at 2:27 is never closed
BLOCK ui/list.js:4:55 (browser-modules): does_not_parse
	Expected ")" but found ";"
BLOCK ui/i18n/en.json:3:3 (dictionaries): does_not_parse
	invalid character '"' after object key:value pair
```

**`esm` reads a file the way a browser reads a module** — strict, with `import`
and `export`, top-level `await` allowed. A module that does not parse does not
load, nor does any module that imports it; the server still answers 200 and the
screen opens empty. The parser is built into the engine and starts no process,
so the check measures the same thing on a machine with no JavaScript runtime
installed — a `run: [node, --check]` check measures nothing where `node` is
missing. Warnings are not findings: they judge style, and a module that only
draws a warning still loads.

**`js` reads each file as what it is**, so one glob covers a tree that holds
both kinds. A file carrying `import`, `export` or a top-level `await` is a
module and is held to strict mode; any other file is a classic script, where
`with` and an octal `010` are legal. In both, a `return` outside every function
is red: a browser refuses the whole file.

```yaml
- name: page-scripts
  sources: ['ui/**/*.js']
  as: js
  exempt:
    'ui/lib/**': third party, shipped as published
```

```
BLOCK ui/page.js:9:2 (page-scripts): does_not_parse
	Unexpected ")"
x3 syntax: 1 check(s) - 2 file(s), 1 exempt - 1 block, 0 warn
```

`exempt` maps a file pattern to the **reason** it is not read; any kind of check
takes it. No reason is a configuration error, the files are counted on the
summary line, and a pattern that takes no file out is `dead_exclusion`, red.
(Experiment `browser files control experiment`, tree `page-scripts`.)

**`css` measures balance, not the whole language.** Every bracket closes the one
it opened, every comment and every string ends. CSS's own rule is to repair, not
reject: one dropped closing brace silently pulls every rule after it inside a
media query, and the page renders unstyled without a single error. A full CSS
parser was weighed and left out on purpose — it warns on the hacks old browsers
relied on (`*zoom: 1`), and counting those red would blame a stylesheet that
works. The opener left open is named by its own line and column, not by the end
of the file where the parser ran out.

Measured on a production repository's browser files (266 stylesheets, modules
and dictionaries, copied out of it): all parse, in **240 ms** for the whole run;
three copies side by side (798 files) take **418 ms**. Under the gate the step is
remembered by the content of every file it read, so an unchanged tree does not
parse anything again.

**`json` is read strictly.** A key written twice in the same object is a finding,
not a shrug. The parsers do not agree on what such a file means — most keep the
last one and say nothing — so the first line sits there dead, and the person who
edits it watches the text refuse to change with no explanation on offer. A file
being parseable should mean it is known what it says when read.

`run` names an
external parser: the path is appended, and a non-zero exit is a finding carrying
the parser's own first line. `deny` is the other half of the same problem — text
that parses but means nothing in this format — and it needs a `reason`. The
fourth, `encoding`, asks a question no parser answers: [The file the shell has
to decode first](syntax-encoding.md#the-file-the-shell-has-to-decode-first).

Where the parser is a one-line expression rather than a program that takes a
path, the arguments may name the file themselves with `{file}`; the path is then
substituted rather than appended, because a second path at the end would become
an argument of that expression. This is what lets a script parser be declared
without a project writing a wrapper script of its own.

An outside parser handed a path may decide what to read from the name rather
than the bytes, and pass a file it never checked: [The parser that reads the
name](syntax-content.md#the-parser-that-reads-the-name).

**A parser that is not installed is red.** A gate that quietly skips its check
on a machine without the tool reports green having verified nothing. A project
that genuinely wants it optional writes `"missing": "warn"`. A check whose
sources match nothing is `empty_scope`.

`-check` runs only the checks named, comma separated. It exists for the
experiment that proves one check reads what its author thinks: such a test
builds a tiny tree where every *other* check matches nothing, and the run would
be `empty_scope` red for reasons the experiment is not about. Narrowing does not
blind - the named check still measures, the report carries `selected`, and a
name no check carries is a configuration error rather than a silent empty run.

A `deny` check may also carry `directives: "skip"`, which keeps the engine's own
`//x3:` lines out of what the pattern reads — [The engine's own
lines](patterns.md#the-engines-own-lines). On `as` or `run` it is a configuration error:
those parsers read the file from disk and nothing would measure it.

A denied word is often legitimate somewhere else in the same tree — another
language's own keyword or type. Those lines are excluded rather than denied:
[The word another language owns](syntax-ignore.md#the-word-another-language-owns).

<!-- x3-dist version=v0.398.0 capabilities=2dcff52523f4f68ab6b5854192544c499782f9561976a69496bd3af5d8ef1f75 template=43e4718d5f123011abedb1d713cc25a94efd0cee223243fab09b278510dd84c7 -->
