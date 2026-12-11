# CegarPlay technical manual

This manual describes CegarPlay completely and precisely, for lookup. It is written for people
who already know the basics (the **Tutorial** tab teaches them) and for AI agents that write,
validate and run CegarPlay projects. How to design a loop, step by step and with measured examples,
is taught by the [design guide](guide/); algorithms from the literature (MaxHS, MARCO, OLL,
Benders, CEGIS, RAReQS, ...) are mapped to loop patterns and examples in
[Loops from the literature](#manual-loops-from-the-literature). Task-oriented
[how-to pages](guide/index.html#howto) (campaigns, timing, unsound refinements, instance sets,
headless experiments, independent checks, views, presenting a run, papers) and a
[glossary](guide/glossary.html) are part of the guide. The raw Markdown is served at `manual.md`;
`llms.txt` points to it.

CegarPlay runs CEGAR loops (counterexample-guided abstraction refinement) written in answer set
programming. The solver is clingo 5.8.1 with Lua 5.4, compiled to WebAssembly
(`clingo-wasm` 0.6.0), running in a Web Worker. The site is static: no server code, no build step,
no request to another origin.

The **top bar** stays at the top of the page while it scrolls. From left to right: the
**Project** menu with the project's title next to it (New project, Open file, Download, Download with
run history, Copy share link, Export for clingo, and Workspace and snapshots and Recordings, which
open a dialog); the actions (**Run**, **Audit** with its mode; **Abort**, and **Pause** and **Stop** on
an isolated page, appear only while a run can use them); the Instance and Variant pickers (for a
project with instances or variants); **Run options**, a pop-up with Solutions, **Seed** with
**randomized** (the Loop tab's settings) and **record steps and calls**, which records everything the
next runs can show: the Loop tab's Recording set to "every step" with **Record calls** (what the trace,
the replay, the Observatory with its timeline and cost per line, and the Refinery read); unticked, all
recording is off, the proof log too. A finer choice made in the Loop tab (some steps, steps without
calls, calls without steps) shows as a dash in the box ("partial recording"); ticking it records
everything again. The button names the choices that differ from the defaults (e.g. "· seed 7,
recording"). At the right end: the status, **Guide**, the
colour theme and **Settings** (⚙). The status lines of the Project menu's actions show as a short
note at the bottom of the page. It goes by itself after 5 seconds (errors and an offered **Undo**
too); while the pointer or the keyboard focus is on it, it stays, and the 5 seconds start again when
they leave; its ✕ closes it at once.

Under the top bar, **Shown:** says what the Output, Statistics and Observatory tabs hold now: the
run, audit or replay (with its instance, variant and start time), how it ended, how much of it was
recorded, whether the candidate space was computed for it, and, in amber, when the project was
edited since (or another project was loaded): the results are then of the earlier version. Then
the live counts. Both lines are empty until the first run.

The tabs follow the work: **Home** (the project's title, description and readme, and the
example library); **Write**: **Programs** (the ASP fragments), **Loop** (the loop script, constants,
limits, recording and certificates) and **Instances** (inputs, generators, Run all instances, Fuzz);
then three group tabs, whose sub-tabs show in a second row under the tab row when the group is open
(a group tab opens the sub-tab last used in it): **Results** (**Output** and **Statistics**),
**Analyse** (**Observatory**, **Campaign** (many runs) and the [**Refinery**](#manual-refinery-tab),
which shows what a loop could have done; a line after these sub-tabs says what the open one is for) and **Learn**
(**Tutorial**, **Manual**, and links to the design guide, the guided tour and the loop walkthrough).
**Internals** is opened from the **Project** menu (with `?internals=true`). The run summary under the top bar (**Shown:** which run, audit
or replay the Output, Statistics and Observatory tabs show; the live counts; a run's error) stays
under the top bar while the page scrolls, on every screen. On a screen of at least 1000 × 640 px the
tab row stays under it too, and a tab chosen there opens at its top. Each tab
starts with its name and a **?**: the tab's explanation, with links to the tutorial and the manual,
is folded by default; one that is opened stays open until it is folded again (kept in this browser).
The **?** next to a fragment's name (Programs) and next to the loop script (Loop) has the same style
and works the same way: it unfolds a short explanation of that fragment or of the loop script in a
blue box under the heading.
Every tab is always shown (until 2026-11-27 the Tutorial, Manual, Campaign, Observatory and Refinery
could be switched off; the page forgets those old choices). The Manual's text (`manual.md`) and the
Refinery's code are loaded when the tab first opens. **Settings** has the **Guided tour** and the
short tours of the Analyse tabs, the **Keyboard shortcuts**, the colour theme and **Reset everything**.

## Model and terms

| Term | Meaning |
| --- | --- |
| fragment | A named piece of ASP text (a gringo program). A project has an ordered list of fragments. |
| solver | One `clingo.Control` object, built from one or more fragments, with its own options. Declared in the loop script: `solver A = shared + abstraction`. |
| link | A connection from one solver to another: `link G = A -> C via shared + glue`. It defines the *interface atoms*: the atoms `T` for which the glue fragments derive `glue(T)`. |
| interface atom | An atom of the source solver whose value is passed to the target solver as an assumption. Facts of the source are passed as facts and are not interface atoms. |
| candidate | A model of a solver with outgoing links (usually the abstraction solver `A`). |
| check | A solve of the target solver under the candidate's values of the interface atoms. |
| counterexample | A model found by the check. It shows that the candidate is not a solution. |
| relevant atom | An interface atom `T` with `relevant(T)` true in the counterexample: the counterexample depends on its value. |
| refinement | What is added to the source solver after a counterexample: a clause (one of the relevant atoms must change), a list of clauses, or new rules grounded from a `#program part(k).` |
| solution | A candidate for which the check finds no counterexample (or that the script accepts). |
| run | One execution of the loop script, from grounding to the final event. |

The usual setup has four fragments and two solvers:

- `shared`: domains and definitions every solver needs;
- `abstraction`: proposes candidates; every solution must be a candidate (over-approximation);
- `glue`: lists the interface atoms as `glue(T)`;
- `check`: has an answer set exactly when the candidate (given by the interface atoms) is wrong,
  and marks with `relevant(T)` the interface atoms the counterexample depends on.

Soundness depends on `relevant/1`: a clause built from too few relevant atoms also removes good
candidates. The reference run (`G.block(M)` only) is always sound; compare with it on small
instances. See [Troubleshooting](#manual-troubleshooting).

## Project file format

A project is one JSON file (`format: "cegarplay"`). `Project.load` in `js/project.js` validates it,
fills defaults, and keeps unknown keys so that they survive a save. `Project.save` writes it with
two-space indentation.

```json
{
  "format": "cegarplay",
  "version": 1,
  "title": "Sum-free sets",
  "description": "One sentence shown under the title.",
  "fragments": [
    { "name": "shared", "text": "num(1..n).\n", "description": "Added to every solver." },
    { "name": "abstraction", "text": "{ pick(X) : num(X) }.\n#show pick/1.\n" },
    { "name": "glue", "text": "glue(pick(X)) :- num(X).\n" },
    { "name": "check", "text": "..." }
  ],
  "loop": { "language": "loop", "text": "solver A = shared + abstraction\n..." },
  "settings": {
    "constants": { "n": "8" },
    "solutions": 0,
    "seconds": 60,
    "candidates": 0,
    "trace": 200,
    "seed": 0
  },
  "runs": []
}
```

| Field | Type | Default | Rules |
| --- | --- | --- | --- |
| `format` | string | (required) | Must be `"cegarplay"`. A file with logic-game keys is rejected as a logic-game file. |
| `version` | number | 1 | 1, or 2 when a key of format version 2 is used (see [Instances](#manual-instances)). A version above 2 is rejected (newer than this CegarPlay). |
| `title` | string | `"Untitled"` | Shown on Home, next to the Project menu and in the page title. |
| `description` | string | `""` | Shown under the title; one paragraph, also the library's text. |
| `exercise` | object | absent | A self-checking exercise: `text` (the task), `instances` (ids or `"all"`: their expected count or optimum must match), `audit` (`true` or ids: the audit must be sound), `budgets` (`[{ instance, candidates, refinements }]`: at most this many). **Check exercise** (Instances tab) and `node tools/grade.mjs <files or folder> [--exercise reference.json] [--json]` check every item; an item that could not be checked fails. |
| `readme` | string (Markdown) | absent | A project kit: background, what the abstraction and the check model, the baseline and the variants, what "better" means, open questions. Shown folded under the description (**Readme**), edited with **Edit** (Tab indents there; Esc then Tab leaves the field); the library tags such examples `project` and lists them under **Projects**. |
| `fragments` | list | (required) | Ordered (the order of the Programs tab: drag a fragment by the grip **⠿** before its name, or press Arrow Up or Arrow Down on the grip; not during a run). |
| `fragments[].name` | string | (required) | Matches `[a-z][a-z0-9_]*`; unique. |
| `fragments[].text` | string | `""` | ASP text. |
| `fragments[].description` | string | none | Optional; shown above the editor. |
| `loop.language` | `"loop"` or `"lua"` | `"loop"` | Any other value is rejected. |
| `loop.text` | string | the Shape 1 template | The loop script, or raw Lua. |
| `settings.constants` | object of strings | `{}` | Passed as `-c name=value` to every solver and to validation. Values are turned into strings. |
| `settings.solutions` | number | 1 | Number of solutions to look for; 0 = all. |
| `settings.seconds` | number | 60 | Time limit in seconds; 0 = none. |
| `settings.candidates` | number | 0 | Candidate limit; 0 = none. |
| `settings.trace` | number | 200 | Number of trace steps recorded; 0 = off. |
| `settings.seed` | number | 0 | Passed as `--seed=N` unless 0. |
| `settings.randomize` | boolean | absent | **Randomized search** (Loop tab; **randomized** next to **Seed** under Run options, the same setting as the Loop tab's seed): every solver gets `--rand-freq=0.2 --sign-def=rnd`, so that the seed changes the order of the candidates and which counterexample a check returns. Absent when off. |
| `runs` | list | `[]` | Final statistics of earlier runs (Statistics tab, run history). Written only when "include run history" is ticked on download. |
| `instances` | list | none | Format version 2. See [Instances](#manual-instances). |
| `variants` | list | none | Format version 2. See [Instances](#manual-instances). |
| `spaces` | list | none | Optional, format version 2: every instance up to a bound, for the Audit's mode Space. See [Spaces](#manual-spaces). |
| `settings.instance` | string | the first instance | The instance a run uses; `""` = no instance (the top bar's **(no instance)**: the fragments alone, with the project's own constants). |
| `settings.variant` | string | none | The variant a run uses (the top bar's Variant picker); absent or `""` = the project as it is; a name that is no variant is ignored. Dropped on save when the project has no variants. |
| `settings.audit` | object | none | The top bar's audit mode: `{ mode, space, bound }`, `mode` one of `"enumerate"`, `"symbolic"`, `"space"`; `space` and `bound` only for `"space"`. Written when the mode is changed; not written for enumeration (the default), nor for `"space"` when the project has no spaces. See [Audit modes](#manual-audit-modes). |

### Instances

An **instance** is a set of facts plus constant values that a run applies on top of the project.
The facts reach every solver and every link's glue control as a fragment named `instance` (put
first; the name is reserved: a fragment of an older project called `instance` is renamed to
`instance_facts` on load, with its uses in the script's declarations), and the instance's constants
override the project's. A `settings.instance` that names no instance falls back to the first. Messages from
clingo about an instance fact name `instance:<line>`. The loop language does not change.

```json
"instances": [
  { "id": "triangle", "facts": "node(1). node(2). node(4). edge(1,2). edge(1,4). edge(2,4).",
    "constants": { "k": "3" }, "expected": { "solutions": 7 }, "tags": ["regression"] }
],
"variants": [
  { "name": "reference", "swap": { "check": "check_block" }, "loop": "solver A = ...", "constants": { "k": "2" } }
]
```

| Field | Rules |
| --- | --- |
| `instances[].id` | Matches `[A-Za-z0-9_-]+`; unique. |
| `instances[].facts` | ASP text (facts, or any rules). |
| `instances[].constants` | Object of strings; override `settings.constants`. |
| `instances[].audit` | `false`: the audit and Fuzz skip this instance (too large to enumerate); runs, Run all and campaigns still use it. The **audit** box in the instance form sets it; the table shows `no audit`. **Audit** on such an instance audits every other instance in turn; `tools/audit.mjs --instance all` does the same headless. |
| `instances[].expected.solutions` | Whole number or null: the solution count of an exhausted run with all solutions (checked by "Run all", `--instance all` and the library tests). |
| `instances[].expected.optimum` | Whole number, list of whole numbers (one per priority level, as clingo reports costs; a maximised value is negated) or null: the cost of every reported solution of a finished run. For optimisation loops that `stop` at their optimum: the run need not be exhausted, but it must report at least one solution, all with this cost. With `solutions` too, both are checked (the count only when the run is exhausted). Checked by the same tools; the Instances tab has an *Expected optimum* field and shows the cost of the last run. |
| `instances[].tags` | List of strings (`slow` instances are skipped by the default test run; `bench` instances are for the benchmark suites only and never run by the tests, not even with `SLOW=1`). |
| `instances[].recipe` | `{ generator, params, seed }`: where the facts came from. Without `facts`, they are generated when a run uses the instance (recipe-only: library examples, suites); with `facts` (Add as instance, Write out its facts, mining) the recipe is only a note. |
| `variants[].name` | Matches `[A-Za-z0-9_-]+`; unique; not `default`. |
| `variants[].loop` | A loop script (string) or `{ language, text }` that replaces the project's. |
| `variants[].swap` | Fragment name to fragment name: the first gets the text of the second. |
| `variants[].constants`, `variants[].settings` | Merged into the project's. |

A project without any of these keys is saved with `"version": 1`, so older pages still open it;
with a non-empty one it is saved as version 2. `js/project.js` exports `applyInstance(project, id)`,
`applyVariant(project, name)` and `derive(project, { instance, variant })` (variant first), which
return the plain project of one run. An optional fragment named `schema` holds constraints every
instance must satisfy (`checkSchema` in `js/instances.js`).

The **Instances** tab (tab 9) lists the instances with their tags, expected count and the count of
their last run; it edits facts, constants, expected count and tags; **Import file** reads facts
(`.lp`), DIMACS graphs (`.col`: `node/1`, `edge/2`), QDIMACS (`qblock/2`, `qvar/2`, `clause/1`,
`qlit/3`), ASPARTIX (`.apx`: `arg/1`, `att/2`), Trivial Graph Format (`.tgf`: `arg/1`, `att/2`),
PrefLib strict orders (`.soc`, `.soi`: `ballot/2` as `kemeny-control` and the rule examples of the Voting group read them; see [Voting examples](#manual-voting-examples)) and jaggpy
scenarios (`.jagg`: `var/1`, `cl/1`, `pos/2`, `neg/2`) and CSV (`.csv`, `.tsv`: a header line, then
`row(I, V1, ..., Vn)` per record, or the facts of a **column map** such as `edge(from,to); w(from,to,cost)`
over the header's names or column numbers). Several files can be chosen at once (one instance each; a
file that fails is named and the others are added); each importer is checked with clingo before
the instance is added. **Run all**, **Fuzz** and **Check exercise** (like **Rerun with 5 seeds**) are batches: the top bar
says what runs (**running all instances (3 of 17: n5)**, **running fuzz**), Run and Audit wait, and one
click on **Abort** (or **Stop**) ends the whole batch. **Run all instances** runs every instance (whatever instance the top bar picks) with the top bar's
variant, which a line under the buttons names; Fuzz uses that variant too. Under the table a line
says which run the **Last count** column is of (Run all instances, its time and variant; hover a
count for its own run), and after an edit that changes what a counted run ran (a fragment it used,
the loop script, a constant, the instance or the variant) the count is marked **(stale)** and the
line says that the project changed since. The grip **⠿** in front of an instance's id reorders the
table: drag it (a line shows where the instance will go; Escape cancels), or press Arrow Up or Arrow
Down on it (the top bar, Run all, the Campaign tab and the file follow the order; the instance a run
uses stays the same). **Run all instances** marks a count other than the expected one
with ✗ in red. An instance with an expected count is run to all solutions, whatever the project's
solution limit. The status line says how many instances were checked and why the others were not
(no expectation, a run that did not finish, a run that stopped before all solutions); it never says
"all match" when nothing was compared. The top bar's **Instance** picker (shown only for a project with instances) chooses
the instance of the next run; the run history names it in brackets.

### Variants

A variant runs the same project with other fragments swapped in, its own loop script, or other
constants (the table above). The **Variants** block at the foot of the Loop tab edits them: a name,
**Swap** as `fragment=other fragment, ...` (the first fragment gets the text of the second; names
are checked: a swap that names a fragment that does not exist yet is kept as typed, with a note, and
applied as soon as that fragment is made), **Constants** as `name=value, ...`, a **Note** (`note`: why the variant exists, a lab notebook), and **its own loop script** (an editor like the
project's loop editor, with highlighting and the live check's marks, that starts as a copy of the
project's loop, with **Template** and **Use template** as in the Loop tab). A renamed or deleted fragment is renamed in, or dropped
from, every swap; a renamed or deleted variant also in the suites and in **Compare variants**
(a comparison on screen is made again after each change of a variant). The top bar's **Variant** picker
(shown only for a project with variants) chooses the variant of a run, an audit and Run all, and
is stored as `settings.variant`; the run history adds `(variant NAME)`. Alternative fragments
that only a variant uses are not grounded by the project as it is. `tools/run.mjs` and
`tools/audit.mjs` take `--variant NAME` (without it, `settings.variant`); a campaign suite names
its variants (`default` = the project as it is) and ignores the picker.

`voting-justification` is the worked example: its check solver reads the fragment `relevant`
(refinement strategy 2), the fragment `relevant_falsified` holds strategy 1 of the original file and
the variant `falsified` swaps it in, `reference` replaces the loop, and the suite `strategies` runs every
variant on the 12 questions of the file and the generator that finish. `relevant_profile_free` drops the
profile atoms (a counterexample's falsified instances do not depend on the profiles), and four
variants build on it: `profile-free`, `fewest` (an optimal check), `multi` (five counterexamples per
candidate) and `partial` (`on partial`). Each variant has a one-line note. The suite `paper` compares them on 17 questions from Nardi,
Boixel and Endriss (AAMAS 2022). The readme describes the loops and lists open questions; it
reports no measurements (the suites are for a student to run).

**Compare variants** (below the variant cards, for a project with variants) puts two sides next to
each other: two variants, or the project as written and a variant. **Compare** shows the fragments
that differ, each as a line diff (removed lines `-`, added lines `+`, two lines of context, the line
numbers of each side), the loop script as a line diff, and the constants and settings that differ.
It compares the texts only and stores nothing; changing a side updates a comparison already shown,
and **Close** ends it (both sides back to the project as written). What the sides compute (solutions,
refinements, time per instance) is compared in the Campaign tab, which a link under the comparison
opens. (Until 2026-11-24 a table here showed the run history's latest count per instance and side;
it showed "–" for runs made elsewhere, such as in a campaign, and was removed.)

### Campaigns

The **Campaign** tab (tab 10) runs a suite: a grid of instances (instance ids, a generator grid
with seeds, or a grid over constants) × variants × solver seeds, every cell with all solutions,
several engines at a time. Rows are kept in this browser (IndexedDB), so **Start** after a reload
runs only the missing cells; an edit of a fragment, the loop or a constant changes the keys of
exactly the cells it touches. Instances whose exhausted variants disagree on the solutions, or
whose finished variants report different optima, are marked red (the run history's ⚠, for a whole
grid); hover a square of the progress grid to see its cell. The **instance × variant matrix** has
one row per instance and one column per variant, in the order of the project (the suite's variants,
then the project's; the instances as in the Instances tab), showing time, solutions, candidates or
refinements (median over seeds); the best finished cell of a row is bold (every one of a tie; never for
solutions), a cell that did not finish shows its outcome,
a disagreement is marked ✗, and a click on a heading sorts by that column. **Export matrix (CSV)**
saves it (it and **Export rows** are disabled until the suite has rows; **Forget rows** until any are
stored). Plots: time against a parameter (median and interquartile band), a heat map over two
parameters, one variant against another (pick both), and a cactus plot (the i-th fastest finished
cell against its time); a growth factor per variant with a 90% interval. A row holds the outcome,
solutions, candidates, refinements and time, plus the cost of the solutions (`cost`, `sameCost`),
the mean clause length (`meanClause`) and per solver the calls, time and conflicts (`solvers`).
`node tools/bench.mjs <project> --suite NAME [--jobs N] [--shard i/n] [--out rows.jsonl]
[--resume] [--seconds N] [--seeds N | --seeds a,b,c | --random-seeds N] [--randomize]` runs the same suite headless (`--seconds` replaces the suite's time
limit); **Import rows** reads its file. `node tools/report.mjs rows.jsonl [--metric
time|candidates|refinements] [--limit S] [--per-seed] [--out PREFIX]` turns rows into a report: per-variant
totals (solved, total time, PAR2), the matrix as Markdown and CSV, the disagreements, and a cactus
plot as SVG; `--per-seed` adds the mean table and one table per seed.

**Several seeds.** `solver_seeds` is a number N (seeds 0 to N−1) or a list of seeds
(`[4711, 82, 5039]`); `random_seeds: N` draws N random seeds (1 to 99999) when the suite starts and
replaces itself by `solver_seeds` with the seeds drawn, so the suite records them (`tools/bench.mjs`
prints them instead, and refuses to draw with `--shard` or `--resume`). Every row carries its seed.
`randomize: true` gives every cell a randomized search (`--rand-freq=0.2 --sign-def=rnd`, as **Run
options**); without it clingo searches the same way for every seed, and only the times differ (the
tab says so). In the suite's JSON, Tab indents and Shift+Tab outdents (the selected lines, or two spaces at the caret); Esc then Tab moves on to the next control. The bar **Solver seeds** above the suite's JSON writes these keys: a number, **seeds 0,
1, 2, …** or **random seeds** (drawn at once and shown), **randomized search**, **Set seeds**. With
rows of more than one seed the matrix gets a **Seeds** picker: the median over the seeds (the
default), the mean with its standard deviation (`2.000 ± 0.140`; a cell where some seeds did not
finish shows `timeout (2 of 3 finished)`), one seed on its own, or the mean followed by a table
per seed. The tooltip of a cell lists its value per seed. **Export matrix (CSV)** exports what is
shown; for the mean and every seed, one CSV with a first column `table` and a standard deviation
column per variant.

```json
"suites": [ { "name": "scaling", "instances": { "constants": { "n": [4, 5, 6, 7, 8] } },
              "variants": ["default", "reference"], "limits": { "seconds": 30 },
              "where": ["solutions(reference) >= 1"] } ]
```

### Fuzz

**Fuzz** (Instances tab) audits instances from small to large (constants 1..v, or a suite's grid; with the variant picked in the top bar),
stops at the first unsound one, shrinks its facts and constants (delta debugging, keeping the
`schema` fragment satisfied and the audit unsound) and diagnoses it: the lost solution, the
audit's witness, and the step of the loop's own run whose refinement removes the solution (for
`expand` loops, a replay of the recorded expansions). The card saves the instance as a regression
instance with its true count. Every outcome is a card under the Instances bar that says what Fuzz
does and what it tried: with numeric constants in the Loop tab, the project with each constant from
1 up to its value (not the instances in the table); else a suite's generator grid; else the
instances in the table; and the variant. When nothing is unsound the card says how many instances
were sound or skipped, and that larger or other instances are not covered. When the loop's own run
does not lose the solution, **Find a run that loses it** starts a seed sweep on the small instance. Instances marked
`audit: false` get the [symbolic audit](#manual-audit-modes) instead of none; one without a verdict
(`budget`, `unsupported`) is skipped like one above the candidate limit.

### Spaces

Optional. `spaces[]` describes every instance up to a bound, for the Audit's mode Space:

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Matches `[A-Za-z0-9_-]+`; unique. |
| `text` | string | Replaces the instance: choice rules and constraints over the instance's predicates. A `schema` fragment is added. Empty with one parameter: the constants family n = 1, 2, … |
| `params` | object | At least one parameter, each `"int"`; passed as constants to every solver (`-c`, so a parameter named like a constant of the encoding sets it, over its `#const` default). |
| `bound` | string | The bound parameter; default the first. Below, "k" stands for its value, whatever its name; the page and the CLI use the name. |
| `defaults` | object | Fixed values of the other parameters. |
| `ranges` | object | `{ name: [lo, hi] }` (optional): a parameter other than the bound that runs over lo..hi. The audit checks every combination of the ranged values at each k (at most 1,000 combinations); an unsound verdict names the values it failed at. |
| `regression` | object | `{ name: false }` (optional): leave that constant out of a regression instance saved from a witness (default: every parameter goes in, except values the project already has). |
| `from` | number | The first k (default 1). |
| `description` | string | Shown in the Instances tab. |
| `expected` | object | `{ verdict, k }`: the bounded verdict and its k (the library's tests check it). |

```json
{ "name": "frameworks", "params": { "size": "int" },
  "text": "arg(1..size).\n{ att(X,Y) : arg(X), arg(Y) }.\n1 { query(X) : arg(X) } 1.\n",
  "expected": { "verdict": "sound", "k": 12 } }
```

**What a space audit does.** An audit checks one instance; a space describes many at once, one
family per value of the bound k (graphs on k nodes, the numbers 1..k, frameworks of k arguments).
Audit with the mode **space** runs the symbolic audit on every instance of the space at k = 1 (or
the space's first k), then k = 2, and so on up to the bound you give in the top bar, and stops at the
first k where some instance is unsound. "Sound up to k = K" then holds for every instance of the
space with k at most K; it says nothing about larger instances, nor about instances outside the
space. An unsound verdict shows the instance it broke on, with **Save as regression instance**,
**Save it and audit it** (the full list of unsound refinements, by enumeration) and **Run on it in
the candidate space** (it opens the Observatory: the instance is saved and picked, and the loop runs on it with
every step recorded; the map shows the refinements that run makes, which may avoid the unsound one).

**Writing a space** (Instances tab, **Spaces**, **New space**; Generators and Spaces are folded
under their headings, with a one-line summary of what the project has, until opened): a name; the text, which replaces the
instance: choice rules and constraints over the instance's predicates, written with the bound
parameter (`node(1..k). { edge(X,Y) : node(X), node(Y), X < Y }.`); the parameters, in one table:
**Bound** (which one runs up to the top bar's value; its row has the first value, the field `from`),
**Values** for the others (a number, or a range `1..3`), and **In a regression instance** (whether a
saved witness instance gets that constant); and a description. A range is how a space covers a
constant of the encoding: add a parameter with the constant's name and give it a range. The run
bar names the bound ("every instance with n up to"), and while Audit is set to space its Instance
picker says that it is for Run only: a space audit uses no instance. The space is checked with clingo 500 ms after each edit (errors are marked in its editor and named
under it); **Preview** lists the first 6 instances at a value of the bound as facts (**Clear
preview** removes them, and so does any edit of the space), which is the quickest way to see that the space is what you meant. A space whose text is
empty and whose one parameter is a constant of the project is the constants family n = 1, 2, …
(the tutorial's space `n`).

**Instances that only make sense from some size on.** Set the first value in the **Bound** row of the parameter table ("from … up to the top bar's
value"; the field `from`, default 1): the audit then starts there, the top bar shows "every instance with k = 3 up to", and the verdict says "sound for k
from 3 up to 10". (Without it, a constraint such as `:- k < 3.` in the text also works: the space is
empty below 3, and an empty space is trivially sound; but the verdict then counts those k as
checked.)

The fixed part (what the glue is built from) must be facts: when the glue's `glue/1` atoms differ
between the instances of the space, the verdict is `unsupported` ("the interface depends on the
instance"). The instance table tags an instance whose stored symbolic verdict
is unsound, and the instance form shows that verdict. 40 library examples have one; an instance field
`symbolic: "sound" | "unsound"` records the symbolic audit's expected verdict.

### Pools and mining

A **pool** stores counterexamples of a run as lists of atoms ("Save counterexamples as pool" in
the run history, after a run with expansions recorded); `for P in pool(cex): A.expand(refine, cex
= P)` replays them as a warm start. A pool is keyed by its check domain: on an instance with
another domain it is skipped with a message (`settings.pools = "any"` uses it anyway, at your own
risk: check with Audit). `js/mine.js` searches a generator grid for hard instances (successive
halving, then single-fact mutations) and returns them as `hard` instances with their recipe. **Mine hard
instances** (the generator panel of the Instances tab) runs it on 24 seeds of the generator's
defaults and offers the five hardest (candidates per solution) as recipe instances; it is a batch
("running mining"), stopped by Abort. Headless: `node tools/mine.mjs <project> [--generator NAME]
[--grid name=v1,v2] [--seeds N] [--objective candidates-per-solution|clauses|time] [--budget N]
[--keep N] [--add out.json]`.

### Generators

A **generator** is an ASP program whose shown atoms are an instance. Randomness enters through six
seeded draw functions, evaluated while grounding; rules shape the instance and constraints filter
it: an unsatisfiable draw is redrawn with the next attempt number (at most 100).

```json
"generators": [
  { "name": "gnp", "params": { "n": "int", "p": "permille" }, "defaults": { "n": 7, "p": 300 },
    "text": "node(1..n).\nedge(X,Y) :- node(X), node(Y), X < Y, @flip(p, X, Y) = 1.\n#show node/1.  #show edge/2.\n" }
],
"instances": [ { "id": "gnp-s1", "recipe": { "generator": "gnp", "params": { "n": 7 }, "seed": 1 } } ]
```

| Function | Value |
| --- | --- |
| `@flip(P, K...)` | 1 with probability P/1000, else 0 |
| `@int(Lo, Hi, K...)` | a uniform integer in Lo..Hi |
| `@weighted((W1, ..., Wm), K...)` | index i with probability Wi / (W1 + ... + Wm) |
| `@perm(N, I, K...)` | the image of I under a uniform permutation of 1..N named by K |
| `@subset(M, N, I, K...)` | 1 if I lies in a uniform M-subset of 1..N named by K |
| `@mallows(N, Phi, I, K...)` | the position of I in a Mallows ranking of 1..N with dispersion Phi/1000 |

Every draw is a pure function of the seed, the attempt, the function's name and the key terms `K`,
so the instance does not depend on the order of the rules (use different keys for independent
draws). Parameters are constants of type `int` or `permille` (0..1000); a recipe's `params` override
the generator's `defaults`. An instance is **exact** when its program has one model (the drawn facts
follow the stated distribution, conditioned on acceptance) and **solver-completed** when it has
more (clingo returns some model, not a uniform one). A bad argument (`@flip(a, 1)`) stops the
generator with a message. The Instances tab has a generator list and editor, a parameter table, a
seed and **Preview 6** (six instances from six seeds, with attempt and label; **Clear results**
removes them and the mined instances, and so does any edit of the generator); **Add as instance**
adds a fixed instance: the generated facts as text (to read and edit; the generator is not run again),
the recipe kept as a note of where they came from, and the generator's constants. **Constants of its
instances** (`constants` in the project: `n=n, k=3`) are given to every instance a generator makes: a
value that names one of its parameters takes that parameter's value (the recipe's, else the default),
anything else is used as it is; the instance's own constants win. An instance stored as a recipe only
(library examples, suites) gets them at run time, and has **Write out its facts**, which makes it a
fixed instance. Mined instances are added as fixed instances too. `tools/draw.py` is the Python twin used by `tools/cegarcheck.py --instance`; both
give byte-identical facts. Library generators: `gnp`, `gnm` (`clique-colouring`, `arrowing`,
`choosability`), `af-gnp` (`af-preferred`, `af-semi-stable`), `qbf-dnf` (`qbf`), `ballots-ic` and
`ballots-mallows` (`kemeny-control`), `election-mallows` and `election-latin` (`kemeny-rankings`,
`slater-rankings`, `dodgson-winners`, `young-winners`), `ja-random` (the six examples of the
[Judgment aggregation](#manual-judgment-aggregation-examples) group).

`Project.load` errors (exact texts): `not a JSON file: ...`, `not a CegarPlay project: expected a
JSON object`, `this is a logic-game file, not a CegarPlay project`, `not a CegarPlay project (format
is ..., expected "cegarplay")`, `project version N is newer than this CegarPlay (2)`, `fragments must
be a list`, `instance N: id
must match [A-Za-z0-9_-]+`, `duplicate instance id '...'`, `variant ...: swap names an unknown
fragment (... -> ...)`, `fragment N is not an object`, `fragment N: invalid name "..." (use lower case letters,
digits and _)`, `duplicate fragment name '...'`, `loop.language must be "loop" or "lua"`.
A negative or non-numeric value of `solutions`, `seconds`, `candidates`, `trace` or `seed` is
replaced by its default without an error.

## Help in the editors

The editors of the Programs and Loop tabs explain what one writes, while one writes it. Everything
here reads the texts in the editors; none of it needs a run, and none of it changes the project.

- **Tooltips** (`js/loop-tips.js`). Pointing at a word for a moment shows what it means where it
  stands. In the loop script (`js/loop-help.js`): keywords (`search`, `reject`, `assume`, ...),
  members (`solve`, `clause`, `atoms`, ...; `C.core` and `G.core(C)` are told apart by their
  receiver), the script's solvers and links with their role (it proposes the candidates; it checks
  another solver's), the fragments of a declaration (their description), the candidate variable,
  assigned variables (what they hold, such as "a counterexample, or none"), predicates `p/n`, and
  the labels of `count`, `track`, `accept ... as` and `S.expand(part, name = L)`. In a fragment
  (`js/asp-scan.js`): `glue(T)` (the link it makes T an interface atom of), `relevant(T)` (what
  `G.clause` does with it), `clause/3`, the facts of `expand` (`cex(k, T)`), `draw/1` and the frame
  predicates of a view, any predicate (where the solvers that ground this fragment define it, and
  whether it is an interface atom), constants, `#program` parts (which `expand` grounds them) and
  the directives. A tooltip also shows the warnings and errors of its line. Strings and comments
  have none.
- **Hint line** (under the loop editor). The statement at the cursor in the script's own names, such
  as "X = a counterexample from solver C under the values of G's interface atoms in M, or none if
  there is none (the candidate passes)." On a line with an error: the error, what to do about it
  and a link to the manual section that explains the rule (`js/error-help.js`); the gutter's
  marker says the same ("What to do: ..."), and so do the Messages of a run that did not start.
- **Warnings** (`lintProject` in `js/asp-scan.js`, 400 ms after an edit). A light reading of the
  fragments (which predicates each defines and uses, in which `#program` part) together with the
  loop script's declarations. Yellow markers (warnings) and blue ones (infos) in the gutter; they
  never mark a tab red and never stop a run:
  - a predicate used where no fragment of the solver (or the link's glue), no instance, no
    generator, no link and no `expand` defines it: an info, or a warning when it looks like a typo
    ("did you mean sum/2?": the same name with another arity, or a name one or two letters off);
  - a link whose glue fragments derive no `glue/1` (the run would stop);
  - `G.clause` in the script while the link's target derives no `relevant/1` (every clause empty);
  - `relevant(T)` for a T that is no interface atom of a link into that solver;
  - `S.expand(part, ...)` while no fragment of S has `#program part(k)`;
  - a head in a parametrised part without the parameter (clingo ignores the later rules), and a
    project constant named like a part's parameter;
  - a fragment that no solver or link uses (an info; not for `schema`, view fragments, or fragments
    that a variant names).

  A part with a parameter that no `expand` of the loop grounds is not checked. Nothing is checked
  for a loop in raw Lua.
- **Autocompletion** (`js/completions.js`, Ace's language tools `js/ace-ext-language_tools.js`, the
  same Ace 1.2.5 as `js/ace.js`). While one types, and with Ctrl+Space. In the loop script: after a
  dot the members that fit what stands before it (a solver's, a link's, or a model's and a list's),
  the fragments after `=` and `+` of a declaration and after `via`, the script's solvers, links,
  procedures and variables, and the keywords. In a fragment: `glue(` where a link's glue reads the
  fragment, `relevant(` and `clause(` in a link's target, `draw(` in a view, the predicates the
  fragment's solvers know (with where they are defined), the constants, and the directives after
  `#`. Each item has its explanation next to the list.

Neither the tooltips, the hint line nor the completions apply to a loop in raw Lua (**Edit as Lua**).

## ASP conventions

### glue/1: the interface

A link's glue fragments are grounded and solved once, on their own (with the constants). Every
shown atom `glue(T)` of the first answer set makes `T` an interface atom of the link. Atoms `T` that
are facts in the source solver are passed to the target as facts; the others become assumptions.

```asp
glue(pick(X)) :- num(X).
glue(edge(N,M)) :- node(N), node(M), N < M.
```

- The glue fragments must derive at least one `glue/1` atom, or the run fails with
  `link G: the glue fragments derive no glue/1 atom`.
- An interface atom that does not occur in the source solver's ground program is ignored.
- With the link keyword `legacy`, every shown atom that is not `glue/1` is also an interface atom
  (files written for `cegar.py`, which list the atoms without `glue(...)`).

### relevant/1: what a counterexample depends on

For each non-fact interface atom `T`, the target solver gets an atom `relevant(T)`. It is false
unless a rule of the target derives it. In a counterexample `X`, the atoms with `relevant(T)` true
are the ones `G.clause(M, X)` uses.

```asp
relevant(pick(X)) :- sum(X,Y).
relevant(pick(Y)) :- sum(X,Y).
relevant(pick(X+Y)) :- sum(X,Y).
```

- If no `relevant/1` atom is true in a counterexample, `G.clause` gives the empty clause: rejecting
  with it ends the search (no candidate is left). That is right only when no solution is left, so
  it is not an error of the run but a question for the **Audit**, which counts these
  counterexamples and reports a solution they cut (verdict unsound).
- The more atoms are relevant, the weaker (but safer) the clause. Marking every interface atom is
  the same as `G.block(M)`.
- With the link keyword `compat`, `relevant(T)` is a free choice in the target, as in the Python
  prototype. Use it only to reproduce `cegar.py` numbers.
- `#minimize { 1,T : relevant(T) }.` in the check together with `C.solve(assume G(M), optimal)`
  gives the counterexample with the fewest relevant atoms.

### #program refine(k): rules per counterexample

A solver's fragments may contain a parametrised part. `S.expand(refine, cex = X.atoms(color/2))`
adds the facts `cex(k, T)` for every atom `T` and grounds `refine(k)` with the next `k` (1, 2, ...).

```asp
#program refine(k).
broken(k) :- edge(N,M), N < M, cex(k,color(N,C)), cex(k,color(M,C)).
broken(k) :- leaf(N), leaf_color(N,C), not cex(k,color(N,C)).
broken(k) :- leaf(N), cex(k,color(N,C)), not leaf_color(N,C).
:- not broken(k).
```

- Every head in the part must contain `k`. clingo does not complain when a later step defines an
  atom that an earlier step already defined: the new rules are silently ignored, so the second
  refinement has no effect (and Shapes 2 and 3 stop with the no-progress guard).
- The validation checks that `#program refine(` occurs in a fragment of the solver that is
  expanded: `no fragment of solver A contains '#program refine(k).'`.
- Each fragment is added after its own `#program base.` line, so a part at the end of one fragment
  does not swallow the next fragment.

### clause/3: refinements written in ASP

`G.clauses(X)` reads clauses from the atoms `clause(Id, T, true)` and `clause(Id, T, false)` true in
`X`: one clause per `Id`. `T` must be an interface atom of `G`. `true` puts the positive literal of
`T` in the clause (T must become true), `false` the negative one.

```asp
% one clause: one of the three numbers must leave the set
clause(1, pick(X), false) :- sum(X,Y).
clause(1, pick(Y), false) :- sum(X,Y).
clause(1, pick(X+Y), false) :- sum(X,Y).
```

### Constants

`settings.constants` (the Constants table in the Loop tab) gives each solver, each link's glue
control and the validation the options `-c name=value`. Names match `[a-z][A-Za-z0-9_]*`; values are
non-empty and contain no white space or quotes. Use `#const n = 4.` in a fragment for a default that
the table overrides.

Do not name a constant like the parameter of a program part: with a constant `k`, `-c k=...`
replaces the `k` of `#program refine(k).`, every expansion defines the same atoms, and the loop
loses solutions or stops with the no-progress guard. The same goes for `expand` fact names that are
keywords of the loop language (`limit`, `count`, `by`, `optimal`, `assume`, ...).

### Showing atoms

Solutions are printed as the shown atoms of the candidate's model (`#show` in the abstraction).
Without any `#show`, all atoms are shown. Counterexamples in the trace show the shown atoms of the
check's model.

## The loop language

A loop script declares solvers and links, then says how they call each other. It is compiled to
Lua by `js/compiler.js` (each statement becomes one Lua statement) and runs inside clingo's Lua.
The compiler runs 500 ms after each edit in the Loop tab and marks errors at once.

The Loop tab's editor explains each word and statement as one writes (tooltips, a hint line,
autocompletion, errors with what to do): see [Help in the editors](#manual-help-in-the-editors).

**The loop language, step by step** (`js/loop-walkthrough.js`) is an interactive walkthrough in the
Loop tab, built like the guided tour: sixteen cards on a copy of Sum-free sets (an edited project is
kept as the snapshot "before the loop walkthrough"). Each card marks the lines it is about in the
editor and says what they do exactly: declarations and grounding, `solver`, `link` (what the
target gets for each interface atom), `search` and `on candidate` (when the block runs, what happens
to an unrejected candidate, when the search ends), `C.solve(assume G(M))`, truth values,
`G.clause(M, X)` and `reject`. Experiments change the script and run it, and explain the measured
result: the first run; `G.block(M)` instead of `G.clause(M, X)`; no `reject` at all; Shape 2
(`loop`, `A.solve()`, `A.add`, `accept`); Shape 2 without `A.add(G.block(M))` (the progress guard);
`count`. A card that asks for an experiment waits for it; **Do it for me** does it; each experiment
starts from the script it needs. It starts from the Loop tab (**Step-by-step walkthrough** next to
the loop script, and its help), the Tutorial's lesson 10, **Settings** and `?tour=loop`.

### Lexical rules

- Indentation-based, like Python. Spaces only; a tab is an error. Blank lines and comment-only
  lines are ignored.
- Comments: `#` to the end of the line.
- Names: `[A-Za-z_][A-Za-z0-9_]*`. Numbers: integers or decimals. Strings: double quotes, with `\"`
  and `\\` escapes.
- Keywords: `solver link via options legacy compat if elif else loop while repeat until for in
  search on candidate partial every reject with accept restart stop break continue count by track log assume limit
  optimal and or not true false none as`, and `lift keep def return`.
- Reserved names (cannot be declared or assigned): every Lua keyword, `rt`, `clingo`, `FRAGMENTS`,
  `CONSTS`, `SETTINGS`, `main`, `ipairs`, `_`, and names starting with `__`.

### Grammar

```
script  := { decl } { stmt }
decl    := "solver" NAME "=" frags [ "options" STRING ] NEWLINE
         | "link" NAME "=" NAME "->" NAME "via" frags { "legacy" | "compat" } NEWLINE
frags   := NAME { "+" NAME }
stmt    := NAME "=" expr NEWLINE
         | "if" expr ":" block { "elif" expr ":" block } [ "else" ":" block ]
         | "loop" ":" block
         | "while" expr ":" block
         | "repeat" ":" block "until" expr NEWLINE
         | "for" NAME "in" expr ":" block
         | "search" NAME ":" NEWLINE INDENT [ "on" "partial" NAME [ "every" expr ] ":" block ]
           "on" "candidate" NAME ":" block DEDENT
         | "reject" NAME "with" expr NEWLINE
         | "accept" NAME [ "as" NAME ] NEWLINE
         | "restart" NEWLINE | "break" NEWLINE | "continue" NEWLINE
         | "stop" [ STRING ] NEWLINE
         | "count" NAME [ "by" expr ] NEWLINE
         | "track" NAME "=" expr NEWLINE
         | "log" expr { "," expr } NEWLINE
         | expr NEWLINE
block   := simple_stmt                  (on the same line; not a compound statement)
         | NEWLINE INDENT stmt { stmt } DEDENT
expr    := disj
disj    := conj { "or" conj }
conj    := neg { "and" neg }
neg     := [ "not" ] cmp
cmp     := sum [ ("==" | "!=" | "<" | "<=" | ">" | ">=") sum ]
sum     := term { ("+" | "-") term }
term    := unary { ("*" | "/" | "//") unary }
unary   := [ "-" ] post
post    := atom { "." NAME [ "(" [ args ] ")" ] | "(" [ args ] ")" }
atom    := NAME | NUMBER | STRING | "true" | "false" | "none" | "[" "]" | "(" expr ")"
args    := arg { "," arg }
arg     := "assume" expr | "limit" expr | "optimal" | NAME "=" expr | NAME "/" NUMBER | expr
```

All declarations come before the first statement. In `frags`, `+` separates fragment names.

### Declarations

| Script | Meaning |
| --- | --- |
| `solver A = shared + abstraction` | A solver that grounds these fragments, in this order. |
| `solver C = shared + check options "--heuristic=Domain"` | The option string is split on white space and passed to `clingo.Control` (plus `--stats`, the constants and the seed). |
| `link G = A -> C via shared + glue` | A link from `A` to `C`; its interface atoms come from `glue/1` in these fragments. |
| `link G = A -> C via shared + glue legacy` | Shown atoms that are not `glue/1` are interface atoms too. |
| `link G = A -> C via shared + glue compat` | `relevant(T)` is a free choice in `C` (Python prototype behaviour). |

A solver may have several outgoing and incoming links. A link's target must not have been grounded
before the link is declared (declarations are processed in order, then all solvers are grounded).
`-t N` in `options` needs the threaded engine (see [Settings](#manual-settings)).

### Statements

| Script | Meaning |
| --- | --- |
| `x = e` | Assign a variable. Variables are local to the main script or to one `on candidate` block. |
| `if a: ... elif b: ... else: ...` | Conditional. Only `false` and `none` are false (0 and `[]` are true). |
| `loop:` | Repeat forever; leave with `break` or `stop`. |
| `while e:` | Repeat while `e` is true. |
| `repeat: ... until e` | Run the block, then stop once `e` is true. |
| `for x in e:` | Run the block for each element of the list `e`: a list, `G(M)`, a clause, a core (`C.core`) or `X.atoms(p/n)`. Anything else (a model, a solver, `none`, a number) is an error: `for: expected a list, got ...`. |
| `break`, `continue` | Leave the innermost loop; go to its next round. |
| `search A:` / `on candidate M:` / block | Run `A`'s own search; call the block for every candidate `M` (a total assignment). A candidate that is not rejected is a solution. |
| `on partial P every n:` / block | Before `on candidate`: also call the block at partial assignments of the search, at every n-th propagation fixpoint (default 1). See [Checks on partial candidates](#manual-checks-on-partial-candidates). |
| `reject M with e` | Add the clause (or list of clauses) `e` to the searching solver. Only inside `on candidate`, naming its candidate variable. Several `reject`s of one candidate are allowed: the first clause is added at once, the rest at the next check. |
| `accept M` | Count the model `M` as a solution and print it (for models from `solve`/`models`). Inside a search it does nothing: not rejecting already accepts. When the wanted number of solutions is reached, the run ends with outcome `solutions`. |
| `accept M as NAME` | A second kind of solution (MARCO's MSSes next to its MUSes): `M` is listed in Messages as `NAME n: atoms`, counted next to Solutions ("7; also 12 mss") and in the Statistics tab (`accepted as NAME`), and in the `S` event's `labels`. It is not a solution: it does not count towards the solution limit or the expected count. `M` must be a snapshot (the model of a `solve`), not the candidate of a search. |
| `restart` | Only inside `on candidate`: end the current search early. The next `search` starts afresh; the solutions found so far are not reported again. |
| `stop` | End the run with outcome `finished`. |
| `stop "msg"` | End the run with outcome `stopped` and the message as detail. |
| `count n by e` | Add `e` (default 1) to the custom counter `n` (Statistics tab, Custom counters). |
| `track n = e` | Record the number `e` as the next value of the series `n` (`none` is skipped). The Statistics tab draws each series as a line over its rounds (the i-th value of `n` is round i) and lists the last value; `tools/run.mjs` prints the series. For bounds that should meet, as in `maxsat-ihs` or `benders-tardiness`. `n` is a label, not a variable. |
| `log a, b` | Print the values, separated by spaces, to the Messages in the Output tab. |
| `e` | An expression statement must be a call (such as `A.add(c)`). |

A block may follow the colon on the same line if it is one simple statement: `if not M: stop`.

### Expressions

| Script | Value |
| --- | --- |
| `S.solve()` | One solve of `S` without assumptions: a model, or `none` if unsatisfiable. |
| `S.solve(assume E)` | Solve under the assumption list `E` (usually `G(M)`). |
| `S.solve(assume E1, E2)` | Every positional argument after `assume E1` is one more assumption list. |
| `S.solve(assume E, optimal)` | With a `#minimize` in `S`: the optimal model. |
| `S.models(assume E, limit n)` | A list of up to `n` models (empty if unsatisfiable). Without `limit`: every model. Without assumptions or limit it lists every model of `S`, and the run counts as exhausted (as after a solve that finds none), so a loop may end with `for X in S.models(): accept X` (example `slater-rankings`). |
| `S.add(c)` | Add a clause or a list of clauses to `S` before its next solve. A list of literals of `S` is one clause: `u = []`, `u.push(a)`, `S.add(u)` makes an assumption `a` a fact. Not inside `on candidate` of `S`. |
| `S.expand(refine, cex = L)` | Add the facts `cex(k, T)` for each atom `T` in the list `L`, then ground `refine(k)` with the next `k`. More named lists are allowed: `S.expand(refine, cex = L1, old = L2)`. `L` may also be a core (`C.core`: the atoms C was assumed), a clause (the atoms of its link) or a list `G(M)`; the facts name the atoms, whatever value they had (example `maxsat-oll`). Not inside `on candidate` of `S`. |
| `S.exhausted` | Whether the last search of `S` ran to the end (not interrupted, model limit not reached). |
| `S.step` | The number of expansions of `S` so far (the last `k`). |
| `G(M)` | The values of `G`'s interface atoms in `M`, as an assumption list for `G`'s target (a new list: it can be stored). Passing it to another solver is an error (`A.solve: the assumptions of G are for solver C`). |
| `G.clause(M, X)` | Clause: one interface atom with `relevant(T)` true in `X` must change its value from `M`. Error if there is none. |
| `G.block(M)` | Clause: at least one interface atom must change (rules out exactly `M`'s interface values). |
| `G.core(C)` | Clause from the unsat core of the last solve of `C` (the target of `G`), which must have been unsatisfiable: one of the assumed values in the core must change. |
| `G.clauses(X)` | The list of clauses stated by `clause/3` atoms in `X`. |
| `X.atoms(p/n)` | The list of true atoms of predicate `p/n` in model `X`, also for a candidate `M` inside `on candidate` (read from the current assignment). Every `p/n` used in the script is recorded automatically. |
| `[]`, `l.push(e)`, `l.size`, `l.clear()` | A new empty list; append; its length; empty it. |
| `none`, `true`, `false` | The values. `none` is what `solve` returns when unsatisfiable. |
| `==`, `!=`, `<`, `<=`, `>`, `>=`, `+`, `-`, `*`, `/`, `and`, `or`, `not` | As usual (Lua semantics). |
| `a // b` | Integer division, rounded down (Lua's floor division): `7 // 2` is 3, while `7 / 2` is 3.5. A number that names an atom (`S.atom("bound", k)`) must be whole, so halve with `//` (`dodgson-winners`). |

Models and lists can be stored in variables and lists. A candidate `M` inside `on candidate` is
valid only during that call; store `G(M)`, `M.atoms(p/n)` or a counterexample `X` instead. Using a
stored candidate later is an error: `G.block: the candidate is no longer valid (it belongs to an
earlier step); store G(M) or a counterexample instead`.

### Static errors

The compiler reports every error it can find in one pass (a parse error may stop the pass), each
with line and column. Messages (with `...` for names):

- Lexical: `tabs are not allowed; indent with spaces`, `inconsistent indentation: this line matches
  no enclosing block`, `unterminated string`, `unexpected character '...'`.
- Declarations: `unknown fragment '...' (fragments: ...)`, `'...' is not a declared solver`,
  `a link needs two different solvers`, `duplicate declaration of '...'`, `'...' is a reserved name
  and cannot be used as ...`.
- Names: `unknown name '...'` (never assigned and not declared), `'...' is a solver and cannot be
  assigned`, `'...' is a solver or link and cannot be a loop variable`, `... cannot be the candidate
  variable`.
- Placement: `'reject' works only inside 'on candidate'`, `'reject' must name the candidate variable
  '...'`, `'restart' works only inside 'on candidate'`, `'search' cannot be nested inside 'on
  candidate'`, `'break' outside a loop`, `'continue' outside a loop`, `A.add cannot be used inside
  'on candidate' of A; use reject`, `A.expand cannot be used inside 'on candidate' of A; collect the
  counterexamples and expand after the search`.
- Members: `unknown member '...' of solver S; valid: ...`, `unknown member '...' of link G; valid:
  ..., and G(M)`, `unknown member '...'; valid for models and lists: ...`, `S.solve must be called`,
  `S.exhausted is not a method`, `'size' is not a method: write l.size`.
- Arguments: `S.solve: write 'assume' before the first assumption list`, `'assume' given twice`,
  `unexpected argument 'limit' (only models takes a limit)`, `unexpected argument 'optimal' (only
  solve can be optimal)`, `G.clause takes two arguments`, `G.core takes the check solver, as in
  G.core(C)`, `atoms takes one predicate, as in X.atoms(color/2)`, `S.expand: the first argument is
  the name of a program part, ...`, `S.expand: facts are given as name = atoms`.
- Statements: `this expression does nothing; a statement must be an assignment, a call or a command`.

Before a run, the validation adds: `no fragment of solver S contains '#program part(k).'` and, without
threads, `solver S: the option -t needs the threaded engine ...`.

### How it compiles

| Script | Lua |
| --- | --- |
| `solver A = shared + abstraction options "-t 2"` | `local A = rt.solver("A", {"shared", "abstraction"}, {"-t", "2"})` |
| `link G = A -> C via shared + glue legacy` | `local G = rt.link("G", A, C, {"shared", "glue"}, {legacy = true})` |
| end of declarations | `rt.capture("p", n)` for each `p/n` used, then `rt.prepare()` |
| `search A:` / `on candidate M:` | `A:search{ on_candidate = function(M) ... end }` |
| `on partial P every n:` | `on_partial = function(P) ... end, every = n,` in the same table, before `on_candidate` |
| `reject M with e` / `accept M` | `M:reject(e)` / `rt.accept(M)` |
| `S.solve(assume E1, E2, optimal)` | `S:solve{ assume = rt.concat(E1, E2), optimal = true }` |
| `G(M)`, `G.clause(M, X)` | `G:of(M)`, `G:clause(M, X)` |
| `X.atoms(color/2)` | `X:atoms("color", 2)` |
| `S.expand(refine, cex = L)` | `S:expand("refine", { cex = L })` |
| `S.step` | `S.k` |
| `loop:`, `while c:`, `repeat:`, `for x in l:` | `while true do rt.tick()`, `while c do rt.tick()`, `repeat rt.tick()`, `for _, x in rt.each(l) do rt.tick()` (`rt.each` refuses a value that is not a list; `rt.tick` checks the time limit and Stop every 256 iterations, also in a loop without solver calls) |
| `continue` | `goto __continue_N` |
| `l.push(e)`, `l.size` | `rt.push(l, e)`, `rt.size(l)` |

The Internals tab (`?internals=true`) shows the generated Lua. **Edit as Lua** in the Loop tab
replaces the script by this Lua and switches the project to raw Lua; it is one-way.

## Templates

The Loop tab inserts these scripts (Template, Use template; a script that is not a template as written is replaced only after a confirmation), and so does a variant with its own loop script
(its card in the Loop tab). When the script declares what the templates use (solvers `A` and `C` and
a link `G = A -> C`), its own declarations stay (other fragments, options, `legacy`, more solvers)
and only the statements are replaced (`templateFor` in `js/project.js`); otherwise the whole
template replaces it. Ctrl+Z in the editor undoes an insert. The run history names a run after the
template whose statements it has, whatever its declarations. Each template begins with the same
declarations:

```loop
solver A = shared + abstraction
solver C = shared + check          options "--heuristic=Domain"
link   G = A -> C via shared + glue
```

The library has each of them on graph colouring at n = 5 (101 solutions each):
[gc-shape1](?example=gc-shape1), [gc-shape2](?example=gc-shape2),
[gc-shape3](?example=gc-shape3), [gc-shape4](?example=gc-shape4),
[gc-reference](?example=gc-reference).

### Shape 1: check inside the search

```loop
search A:
    on candidate M:
        X = C.solve(assume G(M))
        if X:
            reject M with G.clause(M, X)
```

One search of `A` for the whole run. The check runs inside clasp's propagator for every total
assignment; refinement clauses are added to the running search. Fastest for clause refinements.
Unrejected candidates are solutions and are printed as they are found.

### Shape 2: solve, check, refine, solve again

```loop
loop:
    M = A.solve()
    if not M: stop
    X = C.solve(assume G(M))
    if X:
        A.add(G.clause(M, X))
    else:
        accept M
        A.add(G.block(M))
```

A new solve of `A` per candidate. Simple to follow and to change; slower, since every solve starts
the search again. Accepted solutions are blocked so that the next solve finds another one.

### Shape 3: ground rules per counterexample

Shape 2 with `A.expand(refine, cex = X.atoms(color/2))` in place of `A.add(G.clause(M, X))`. The
refinement is a set of rules grounded from `#program refine(k).` (adapt `color/2` to the
predicate the refine part reads). Rules can say more than one clause: they generalise the
counterexample.

### Shape 4: search, collect, ground in batches

```loop
pending = []
repeat:
    search A:
        on candidate M:
            X = C.solve(assume G(M))
            if X:
                pending.push(X)
                reject M with G.block(M)
                if pending.size >= 20: restart
    grounded = pending.size
    for X in pending:
        A.expand(refine, cex = X.atoms(color/2))
    pending.clear()
until A.exhausted and grounded == 0
```

Rule refinements without a solve per candidate: counterexamples are collected during a search and
grounded in batches of 20 between searches. Each bad candidate is blocked at once.

### Reference run

Shape 1 with `reject M with G.block(M)` as the only refinement. Each bad candidate is ruled out on
its own, so it is always sound: its solution count is the truth on small instances. Compare a
loop's count with it to find a `relevant/1` that is too weak (or press Audit). The design guide
calls it the *blocking loop*.

## Values: clauses, lists and model reads

| Script | Meaning |
| --- | --- |
| `G.above(M)`, `G.below(M)` | A clause for the source of G that removes M and all its supersets (subsets) on G's atoms; M is a model or a list `G(M)`. |
| `G.clause(X)` | The clause from the counterexample alone: its `relevant/1` atoms with the values X saw. It may be empty: rejecting with an empty clause ends the search, adding it leaves the solver without models. (`G.clause(M, X)` does the same.) |
| `C.core` and `core.on(G)` | The whole unsat core of C's last solve; `.on(G)` keeps the atoms of link G (`G.core(C)` is short for `C.core.on(G)`, but `core.on(G)` gives an empty clause where `G.core(C)` is an error: test `K.size == 0`). |
| `S.expand(part, name = V)` with a core, a clause or a list | Each atom T of V becomes a fact `name(k,T)`; an atom that has the value **false** there (assumed false in a core or list, false in the candidate for a clause) also gets `name_false(k,T)`, so the part can tell the signs apart (`core_false(k,T)`). |
| `C.core.minimal` | A subset-minimal core: no assumption of it can be left out. Computed by deletion (each assumption left out in turn, keeping the smaller core of every solve that stays unsatisfiable), so it costs up to one solve of C per assumption; a core of more than 32 assumptions is minimised by QuickXplain instead (about 2k·log(n/k) solves for a minimal core of k out of n); the solves count as calls of C, not as counterexamples. A core value also works as assumptions (`C.solve(assume K)`) and with `.on(G)`, `for`, `.size`. Short cores make strong clauses: `maxsat-ihs` needs 5 rounds instead of 57. The Statistics counter **minimised cores** (`minimised` in the `S` event) counts the calls. |
| `for a in C.core:`, `C.core.size` | A core is also a list: its elements are the assumptions of C that are in the core, with the values they were assumed, so `E.without(a)` and `E.flip(a)` work on a list `E` that C was given. Relaxing a core (`for a in C.core: E = E.without(a)`) and asking again finds disjoint cores (`maxsat-ihs`). The atoms of a clause belong to the solver it refines, so `for a in G.core(C)` does not give C's assumptions. |
| `for a in E:`, `a.true`, `E.flip(a)`, `E.without(a)` | Walk and edit a list of assumptions such as `G(M)`; flip and without return new lists. |
| `S.atom("bound", n)` | The atom `bound(n)` of S as a one-element assumption list (an error names a missing atom). |
| `A.solve(assume G(M))` | A list of link G given to G's source means the same values on the source's atoms. |
| `X.value(p/1)`, `X.count(p/n)`, `X.cost`, `a.arg(i)` | The argument of the one true `p` atom (an error when there are none or several), the number of true atoms, the cost, the i-th argument of an atom. |

**Stopping when the bounds meet.** A model returned by `solve` is a snapshot: it can be kept in a
variable and accepted later (a candidate of a search cannot). An optimisation loop can therefore
stop as soon as its lower bound reaches the best upper bound and accept the witness that set it,
as MaxHS does:

```loop
if upper != none and M.cost >= upper:
    accept best                       # best = X when X.cost lowered upper
    stop
```

The variant `bounds-meet` of `maxsat-ihs` is the full loop.

A solve under assumptions no longer counts for the "no progress" guard (it may return the same
candidate on purpose). `reasons-by-shrinking` and `knapsack-bounds` are loop scripts now,
`reasons-by-size` needs no helper solver (`G.above`), and `qbf` has no `always` atom
(`G.clause(X)`).

## Inner and optimal searches

```loop
search A:
    on candidate M:
        search B assume GX(M) keep Y:        # a search inside A's check
            on candidate Y:
                W = C.solve(assume GXY(Y))
                if W: reject Y with GXY.clause(Y, W)
        if Y: reject M with GXC.core(C)
```

- `search S assume e, ... [optimal] [keep Y]:` — a search may run inside `on candidate` of another
  solver's search (not of the same solver: `search B: solver B is already searching`).
  `assume` restricts it; `keep Y` ends it at the first candidate that is not rejected and stores
  that candidate in Y (none when S is exhausted); a kept search reports no solution. Clauses
  rejected in a nested or kept search stay for the solver's next solve.
- `search A optimal:` runs with `--opt-mode=optN` and reports a model only when its optimality is
  proven (`knapsack-interdiction` with `#minimize { 1,I : lock(I) }`: one solution).
- `keep` is a keyword. `qbf-three-blocks` uses an inner search: 12 solves of B instead of 30.

## Checks on partial candidates

```loop
search A:
    on partial P every 4:                    # at every 4th propagation fixpoint
        X = C.solve(assume G(P, false))      # the open atoms taken as false
        if X: reject P with G.clause(X)
    on candidate M:
        X = C.solve(assume G(M))
        if X: reject M with G.clause(M, X)
```

The search of `A` normally calls the check on total candidates only. With an `on partial` block
(before `on candidate`), it also calls that block while the assignment is partial, at clasp's
propagation fixpoints, as in branch-and-check and lazy clause generation. A refutation found
there cuts the whole subtree before any of its candidates is complete.

| Script | Meaning |
| --- | --- |
| `on partial P every n:` | The block runs at every n-th fixpoint (`every` is optional, default 1). A fixpoint whose interface values are the same as at the previous call is skipped. `P` is valid only during the call. |
| `G(P)` | The decided interface atoms only. A check given these leaves the open atoms to its own choice: a witness check fails only when no completion can pass. |
| `G(P, false)`, `G(P, true)` | Every interface atom, the open ones with the given value: a total candidate that completes `P`. For a check whose counterexamples persist when more atoms become true (a triangle in a graph), `G(P, false)` finds the counterexamples among the atoms decided so far. |
| `reject P with c` | Adds `c` at once. It need not be false yet: it may only propagate. Allowed: `G.core(C)` and `C.core.on(G)` after a failed witness check, `G.clause(X)` and `G.clauses(X)` from a counterexample: they hold for every candidate, so for every completion of `P`. |
| `G.clause(P, X)`, `G.block(P)`, `G.above(P)`, `G.below(P)`, `G.lift(P, X)` | Errors: they speak about the candidate itself (`G.block needs a total candidate; on a partial candidate use G.clause(X), G.clauses(X) or a core`). |
| `P.atoms(p/n)` | The atoms true so far. |

- The candidate counts and the solutions are unchanged; the counter **partial checks** (Statistics,
  Custom counters; `partials` in the `S` event; `Partial checks:` in `tools/run.mjs`) counts the
  calls. A reject at a partial assignment is a trace step of kind `partial`, recorded as an `r` step
  whose candidate is the counterexample's interface (none after a core), so proof logs stay
  checkable.
- **When it pays.** Every call is a solve of the check. Partial checks pay off when the check is
  cheap compared with completing a candidate, and when the checks refute early. Within clasp, a clause
  learned from a total candidate already cuts the subtree too, so measure: in the library
  examples, partial checks cut the total candidates by a third or more but cost time.
  [triangle-free-lazy](?example=triangle-free-lazy) (n = 8, m = 16) needs 136 total candidates
  instead of 218. In [colourable-partial](?example=colourable-partial) (n = 7, m = 16) the cores
  matter more than where they are found: with minimised cores (`C.core.minimal`) the loop needs
  537 total candidates, 550 without `on partial` (variant `total-only`) and 1,372 with the cores
  as clasp returns them (variant `plain-cores`). Raise `every` to make the calls rarer.
- A `search` cannot stand inside `on partial`. `S.add` and `S.expand` of the searching solver
  are refused there, as in `on candidate`.

## Growing programs and externals

| Script | Meaning |
| --- | --- |
| `A.ground(step, t)` | Grounds `#program step(t).` of A with the number t. |
| `G.extend(step, t)` | Grounds the same part in G's glue; each new `glue(T)` atom becomes an interface atom (a choice of the target with its `relevant` atom, or a fact when T is a fact of the source). Ground the source's part before and the target's part after. A glue with a parameterised part may derive no atom at first. |
| `A.set(A.atom("query", t), true)`, `A.release(...)` | Assign or release an `#external` atom (an error names an atom that is not external). |
| `A.add(c, while a)` | The clause holds only while the atom a is true (it gets the literal "not a"). |
| `A.solve(assume A.atom("query", t))` | Assuming an `#external` atom needs `#external query(T) : step(T). [free]`. Without a value (or with `[false]`, `[true]`, or after `A.set`) an external is fixed, and an assumption against that value would make the solve unsatisfiable: the run stops with an error that names the atom (`A.solve: the assumption query(3) is an #external atom fixed to false; ...`). A released atom is false for good. |

The library example `conformant-growing` finds the shortest conformant plans by growing the
horizon until plans exist (8 steps, the same 3 plans as `conformant-planning` with `t = 8`).
Certificates are refused for programs with `#external` atoms.

clingo fixes an `#external` atom without a value to false (`[true]` and `[false]` fix it too;
`A.set` changes the fixed value). Assuming the other value is a contradiction, not a choice:
Python clingo returns an unsatisfiable solve. CegarPlay refuses such an assumption before it calls
clingo, since the empty answer otherwise showed up far from its cause (as no model, or as the
progress guard's "the same candidate came back"). An atom the loop assumes in one call and not in
the next is declared `[free]`. An atom that is declared `#external` but also has a rule is not
external, and may be assumed.

## Procedures and solver families

```loop
solver S[i in 1..depth] = shared + level + inner     # members S1, S2, ... grounded with -c level=i
link   G[i in 1..depth-1] = S[i] -> S[i+1] via shared + glue

def refute(i, M):                                     # a clause that removes M, or none
    loop:
        Y = S[i].solve(assume G[i-1](M))
        if not Y: return none
        if i == S.size: return G[i-1].clause(Y)
        c = refute(i + 1, Y)
        if not c: return G[i-1].clause(Y) + S[i+1].core.on(G[i-1])
        S[i].add(c)
```

- A family `solver S[i in lo..hi]` or `link G[i in lo..hi] = S[i] -> S[i+1]` builds one member per
  index; each member is grounded (a link: its glue) with the constant `level` = i. The range is
  made of numbers and project constants. `S[i]` is a member, `S.size` the number of members.
- `def name(a, b):` defines a procedure (between the declarations and the first statement);
  `return [e]` returns from it (an error outside `def`). Procedures may call themselves.
- `c + d` joins two clauses of one link (numbers are added). `core.on(G)` keeps the atoms of a core
  that G knows by name, also along a chain (the core of S[i+1] as a clause for S[i-1]).
- `def`, `return` and `keep` are keywords. The library example `qbf-deep` solves quantified Boolean
  formulas with any number of blocks; 120 formulas at depths 2 to 4 agree with brute force.

## Refinement variants

| Variant | Script | Example |
| --- | --- | --- |
| Several counterexamples per candidate | `for X in C.models(assume G(M), limit 5): reject M with G.clause(M, X)` | [lang-several-cex](?example=lang-several-cex) |
| Smallest refinement | `#minimize { 1,T : relevant(T) }.` in the check; `X = C.solve(assume G(M), optimal)` | [lang-optimal](?example=lang-optimal) |
| Refine from an unsat core (the check looks for a witness) | `if not C.solve(assume G(M)): reject M with G.core(C)` | [lang-core](?example=lang-core) |
| Two-stage check | `X = C1.solve(assume G1(M))` then `if not X: X = C2.solve(assume G2(M))` | [lang-two-stage](?example=lang-two-stage) |
| Refinement computed by its own solver | `Y = R.solve(assume GA(M), GC(X))` then `reject M with GA.clause(M, Y)` | [lang-second-solver](?example=lang-second-solver) |
| Explicit clauses from ASP | `reject M with G.clauses(X)` | [lang-clauses](?example=lang-clauses) |
| Files from `cegar.py` | `link G = A -> C via shared + glue legacy` | [lang-legacy](?example=lang-legacy) |
| Clauses lifted from the ground programs (no `relevant/1` needed) | `link G = A -> C via shared + glue lift`; or `reject M with G.lift(M, X)` on any link | [tutorial-weak-relevant](?example=tutorial-weak-relevant) with `lift` |

**`lift`**. With the keyword on a link,
`G.clause(M, X)` computes the clause from the ground programs of both ends: it starts from the
`relevant/1` atoms when that set is certified (level 2 or 3 of the certificates), else from the
whole interface, and drops groups of atoms (least blamed first; a group that cannot go is split)
while the smaller set stays certified. The result removes only candidates that X also refutes.
When the counterexample itself cannot be certified (for instance a check with negation on a cycle
through its guess), the clause falls back to `G.block(M)`, with a `K` event at level 0 and the
counter `lift fallbacks`. `G.lift(M, X)` does the same on a link without the keyword. `lift` and
`compat` cannot be combined. Lifting costs time: one evaluation of the check per tried group, and
a solver call on the product of the two programs where level 2 fails (graph-coloring at n = 5:
8 s instead of 0.1 s, but 1,103 refinements of 7.4 literals instead of 1,320 of 13). The
Statistics tab shows a **Lifting coach**: per interface predicate, the atoms `relevant/1` marked
and the atoms lifting kept, and how many hand-written sets were not certified.

In the second-solver variant, `R` has two incoming links: `GA` from `A` (the candidate) and `GC`
from `C` (the counterexample). `GA.clause(M, Y)` reads `relevant/1` from `R`'s model `Y`.

`G.core(C)` is only a refinement for a failed *witness* check. After a check that found no
counterexample it is still a valid lemma, but not a block of the candidate's supersets: the core
contains assumptions that atoms are false, so supersets satisfy the clause. To remove the supersets
of a solution, state the clause with a helper solver and `clause/3` (example `reasons-by-size`) or
build it in Lua (example `reasons-by-shrinking`).

### Chains of solvers

A candidate can be checked by a solver that is itself refined by a third one, `A -> B -> C`, as
problems with three quantifier blocks need. Two properties of links make this work.

- A link's glue may name atoms that its source only received over another link. With
  `link GX = A -> B` and `link GXY = B -> C`, the glue of `GXY` can list the atoms of `GX` next to
  B's own atoms. `GXY.clause(Y, W)` is then a clause for `B` over both, and it stays valid for
  every later candidate of `A`.
- Links with the same target share atoms by name. A further link `GXC = A -> C` over the atoms of
  `GX` is never used for assumptions; `GXC.core(C)` states the part of an unsat core of `C` that
  lies on those atoms as a clause for `A`.

Declare the links in the order of the chain: a link grounds its source, and its target must not be
grounded yet. The inner loop uses `solve` and `add`, since a `search` cannot be nested:

```loop
search A:
    on candidate M:
        loop:
            Y = B.solve(assume GX(M))
            if not Y: break                    # B has no counterexample left: M is a solution
            W = C.solve(assume GXY(Y))
            if W:
                B.add(GXY.clause(Y, W))        # Y is refuted: valid for every candidate of A
            else:
                reject M with GXC.core(C)      # Y stands: the candidate is refuted
                break
```

Examples: [knapsack-fortification](?example=knapsack-fortification) (the innermost solver does
not read the outer candidate, so two links suffice) and
[qbf-three-blocks](?example=qbf-three-blocks). The counter *counterexamples* then counts the
models of `C` that refuted a candidate of `B` (on link `GXY`); the cores of `C` that refine `A`
are counted under cores (on link `GXC`): see the counting rules (Statistics tab).

## Loops from the literature

Most CEGAR-style algorithms in the literature are a few lines of loop script. The table names
the algorithm, the CegarPlay pattern that writes it, and a library example to load; the library
filter also finds the tag in the last column. The papers are listed in the guide's
[bibliography](guide/bibliography.html); Part II of the [guide](guide/index.html) derives several
of these loops step by step (2QBF, implicit hitting sets, MARCO, ...).

| Algorithm (literature) | Pattern | Example | Tag |
| --- | --- | --- | --- |
| CEGAR for ∃∀ problems: circumscription, argumentation, stable-unstable (Janota and Marques-Silva; Lehtonen, Wallner and Järvisalo; Bogaerts, Janhunen and Tasharrofi) | Shape 1, clause from `relevant/1` | [qbf](?example=qbf), [af-preferred](?example=af-preferred), [stable-models](?example=stable-models) | |
| Expansion: AReQS for 2QBF (Janota and Marques-Silva) | Shape 3: each counterexample grounds a copy of the matrix | [qbf-expansion](?example=qbf-expansion) | `expansion` |
| CEGIS, counterexample-guided inductive synthesis (Solar-Lezama et al.) | Shape 3: each counterexample input is simulated in the synthesiser; the specification stays in the check | [cegis-circuit](?example=cegis-circuit), [min-dnf](?example=min-dnf) | `cegis` |
| Several oracles (equilibria: one deviation check per player) | One candidate, several checks or several `reject`s | [nash](?example=nash), [boolean-game](?example=boolean-game), [abduction-two-checks](?example=abduction-two-checks) | `several-solvers` |
| Implicit hitting sets: MaxHS (Davies and Bacchus), IHS beyond NP (Saikko, Wallner and Järvisalo) | `A.solve(optimal)` for a minimum-cost hitting set; a witness check refined by minimised cores (`C.core.minimal`); disjoint cores by `for a in K: E = E.without(a)`; `track` for the bounds | [maxsat-ihs](?example=maxsat-ihs); the dual form (correction sets from models): [smallest-mus](?example=smallest-mus); abduction (AbHS): [abduction-ihs](?example=abduction-ihs); majority cycles as cores, every optimal ranking: [kemeny-rankings](?example=kemeny-rankings); minimally inconsistent subsets of a majority judgment as cores: [ja-kemeny](?example=ja-kemeny) | `ihs` |
| MARCO, MUS and MSS enumeration (Liffiton, Previti, Malik and Marques-Silva) | A map solver with maximal seeds; grow or shrink by walking `G(M)` (`a.true`, `E.flip(a)`); `G.below` and `G.above` block both ways | [marco](?example=marco), [reasons-by-shrinking](?example=reasons-by-shrinking); the outcomes of the maximal subagenda rule from the MSSes of a majority judgment: [ja-msa](?example=ja-msa) | `marco` |
| Core-guided optimisation: OLL (Morgado, Dodaro and Marques-Silva), Fu-Malik | One solver under assumptions; each core is relaxed (`E.without`) and grounded as a totaliser (`C.expand(relax, core = K)`); new soft constraints from `C.atom` | [maxsat-oll](?example=maxsat-oll); weighted, weights split into unit copies: [maxsat-oll-weighted](?example=maxsat-oll-weighted); the final assumptions as the set of optimal solutions, listed by one enumeration: [slater-rankings](?example=slater-rankings), [ja-slater](?example=ja-slater) | `oll` |
| Logic-based Benders decomposition (Hooker and Ottosson) | An optimal master and an optimal subproblem; optimality cuts as rules from `refine(k)`; bounds read with `M.cost`, `X.cost`, `a.arg(i)` | [benders-tardiness](?example=benders-tardiness), [knapsack-bounds](?example=knapsack-bounds) | `benders` |
| Optimisation over a Σ2 check, 2-ASP(Q) with weak constraints | An optimal abstraction whose first surviving candidate is optimal (`A.solve(optimal)` or `search A optimal`) | [knapsack-optimum](?example=knapsack-optimum), [reasons-by-size](?example=reasons-by-size); a weak constraint on the outer level: [robust-facilities](?example=robust-facilities) | `bounds`, `aspq` |
| Recursive CEGAR for any number of quantifier blocks: RAReQS (Janota, Klieber, Marques-Silva and Clarke) | Solver and link families and a recursive `def` | [qbf-deep](?example=qbf-deep) | `rareqs` |
| Quantified answer set programs, ASP(Q) (Amendola, Ricca and Truszczyński), as qasp and pyqasp solve them by a translation to QBF | One meta-encoding per level with the outer atoms fixed; a `relevant/1` written once for every program, or `lift`; for more levels the families of `qbf-deep` with `relevant/1` at every level | [aspq](?example=aspq), [aspq-deep](?example=aspq-deep), [aspq-minmax-clique](?example=aspq-minmax-clique) | `aspq` |
| Clausal abstraction, multi-level QBF: CAQE (Rabe and Tentrup), QESTO | A chain of solvers; cores along the chain with `core.on(G)`; an inner `search ... keep` | [qbf-three-blocks](?example=qbf-three-blocks), [qbf-caqe](?example=qbf-caqe) (clause-satisfaction atoms on the links), [knapsack-fortification](?example=knapsack-fortification) | `caqe` |
| Theta-2 as P^NP[log] (Wagner): a binary search over a bound with one NP query per step, then one query per candidate | `C.ground(bound, k)` grounds the bound of a query; `S.atom("within", k)` assumes it; `//` halves the interval | [dodgson-winners](?example=dodgson-winners); a doubling search first: [ja-dodgson](?example=ja-dodgson) | `bounds` |
| Lexicographic optimisation one level at a time (Algorithm 5 of Conati, Niskanen and Järvisalo for Leximax) | A `#minimize` over the level assumed by a choice atom (`focus(R)`); the optimum of each level kept as an order-encoding assumption `atmost(R,G)`; at the end the assumptions become unit clauses and `S.models()` lists the optimal models | [ja-leximax](?example=ja-leximax) | `bounds` |
| Row generation (lazy constraints); for Kemeny, the ordering formulation of Conitzer, Davenport and Kalagnanam with its 3-cycle constraints added lazily | An optimal abstraction without most constraints; each counterexample grounds one (`refine(k)`) or adds a clause from `relevant/1` | [young-winners](?example=young-winners); lazy transitivity: variant `lazy-transitivity` of [kemeny-rankings](?example=kemeny-rankings); conflicts of a majority judgment learnt from cores: [ja-young](?example=ja-young); the integrity constraint clause by clause: variant `lazy-constraints` of [ja-kemeny](?example=ja-kemeny) | `lazy-constraints` |
| Branch-and-check (Thorsteinsson), lazy clause generation | `on partial P:` in the search: the check also runs at partial assignments; cores or `G.clause(X)` with `G(P, false)` cut whole subtrees | [colourable-partial](?example=colourable-partial), [triangle-free-lazy](?example=triangle-free-lazy) | `branch-and-check`, `lazy-constraints` |
| Omission-based abstraction (Saribatur and Eiter) | Constraints guarded by `#external` atoms, switched on with `A.set` when a candidate breaks them | [queens-omission](?example=queens-omission), [conformant-growing](?example=conformant-growing) (a growing horizon) | `omission` |

Not expressible: refinement by interpolants, since clingo produces no proofs.

## Raw Lua projects

With `loop.language = "lua"` the compiler is skipped. The text runs as the body of
`rt.run(function() ... end)` inside clingo's `main`. All runtime calls live in the global table `rt`.
See [lang-raw-lua](?example=lang-raw-lua).

```lua
local A = rt.solver("A", {"shared", "abstraction"}, {})
local C = rt.solver("C", {"shared", "check"}, {"--heuristic=Domain"})
local G = rt.link("G", A, C, {"shared", "glue"}, {})
rt.prepare()
A:search{ on_candidate = function(M)
  local X = C:solve{ assume = G:of(M) }
  if X then M:reject(G:clause(M, X)) end
end }
```

### Hard rules for raw Lua

An error that clingo raises inside a call made from Lua kills the WebAssembly instance without a
message ("clingo stopped unexpectedly"), even inside `pcall`. The runtime guards its own calls; raw
Lua must too:

1. Never call `ctl:add` / `ctl:ground` with text that may not parse. Fragments are validated
   before the run; text built at run time is not.
2. Do not let a Lua error escape from a callback that clingo calls (`on_candidate` is wrapped by the
   runtime; your own `on_model` or propagator is not). Wrap callback bodies in `xpcall`.
3. Do not read `ctl.statistics` of a control that is solving.
4. Read models from a solve handle only with `h:iter()`; always `h:close()`.
5. A propagator table needs `init` and every hook at registration time.
6. After `control:add_clause` returns false, return from `check` at once.
7. Clause forms: `control:add_clause{ lits }` in `check`, `init:add_clause(lits)` in `init`. Pass
   plain arrays of integers.
8. A helper function used inside a callback must be defined (as a local) before the callback
   runs; a nil global called there is a Lua error inside clingo.

A pure Lua error outside any clingo callback is caught by `rt.run` and reported as an error with
its line.

### Runtime API

| Call | Behaviour |
| --- | --- |
| `rt.solver(name, fragments, options)` | Create a solver (a `clingo.Control` with `options` + `--stats` + constants + seed). Not grounded yet. Error if a fragment is unknown or the name is taken. |
| `rt.link(name, from, to, glue_fragments, opts)` | Create a link (`opts = { legacy = bool, compat = bool }`). Grounds `from` if needed; `to` must not be grounded yet. |
| `rt.capture(pred, arity)` | Record the true atoms of `pred/arity` in every model snapshot (for `X:atoms`). |
| `rt.prepare()` | Ground every solver not yet grounded, resolve captures, emit the `H` event. Exactly once, after all declarations. |
| `S:solve{ assume = a, optimal = bool }` | A model snapshot, or `nil` if unsatisfiable (then the core is kept for `G:core`). Not while `S` is searching. |
| `S:models{ assume = a, limit = n }` | A list of up to `n` snapshots. |
| `S:search{ on_candidate = f }` | Run `S`'s search; `f(M)` for every candidate; unrejected candidates are solutions. Sets `S.exhausted`. |
| `M:reject(c)` | Only for candidates inside `search`. `c` is a clause or a list of clauses; every literal of the first clause must be false under the candidate (`refinement does not exclude the candidate`). |
| `S:add(c)` | Queue a clause or list of clauses for `S`'s next solve. Not while searching; not with clauses built from a candidate inside a search. |
| `S:expand(part, facts)` | `facts = { name = list_of_symbols }`: increment `S.k`, add `name(k, T)` facts, ground `part(k)`. Not while searching. |
| `rt.concat(a, b, ...)` | One assumption list from several (it remembers the links of the `G:of` lists it contains). |
| `G:of(M)`, `G:clause(M, X)`, `G:block(M)`, `G:core(S)`, `G:clauses(X)` | As in the loop language. `G:of` returns a new array, remembered as belonging to `G`: `S:solve` fails if `G`'s target is not `S`. Raw Lua arrays are not checked. |
| `X:atoms(pred, arity)` | Captured atoms (clingo symbols); for a candidate inside `search`, built on demand from the assignment. Error if not captured. |
| `rt.tick()` | The compiler puts it at the top of every loop body: time limit and Stop poll every 256 calls. Call it in long raw Lua loops without solver calls. |
| `rt.accept(M)`, `rt.restart()`, `rt.stop(msg)` | As `accept`, `restart`, `stop`. |
| `rt.count(name, n)`, `rt.track(name, v)`, `rt.log(...)` | As `count`, `track`, `log`. |
| `rt.size(l)`, `rt.push(l, x)`, `rt.clear(l)`, `rt.list()` | List helpers. |

Runtime errors (raised as a Lua error, reported in the Output tab with the loop line): `the refinement made no progress: the same candidate came back`
(eager shapes: a solver with outgoing links and no incoming links returned the same interface
values twice in a row), `S.solve: the assumption a is an #external atom fixed to false` (also
`fixed to true`, `released`: see Growing programs and externals), `refinement does not exclude the candidate`, `reject works only on a
candidate inside search; use S.add between solves`, `reject: the clause was built from a model
outside the search; use S.add`, `reject: the candidate is no longer valid (it belongs to an earlier
step)`, `G.block: the candidate is no longer valid (it belongs to an earlier step); store G(M) or a
counterexample instead` (also `G.clause`, `G.of`, `atoms`, `accept`: a candidate used after its `on
candidate` call), `A.solve: the assumptions of G are for solver C`, `reject: an empty clause cannot refine the candidate`, `link G: the glue fragments derive no
glue/1 atom`, `link G: solver C was already grounded; declare links before using it`, `atoms(p/n):
not captured in solver S`, `restart works only inside on candidate`, `rt.prepare() may be called
only once`.

## Settings

| Setting | Where | Meaning |
| --- | --- | --- |
| Solutions | Run options (top bar) | 1, 10, 100 or all (`settings.solutions`, 0 = all). The run ends with outcome `solutions` when reached. |
| Time limit | Loop tab | Seconds of CPU time in the engine (`os.clock`); 0 = none. Outcome `limit`. The page also aborts the worker 2 s after the limit in case one solve call never returns. |
| Candidate limit | Loop tab | 0 = none. Outcome `limit`. |
| Trace steps | Loop tab | Number of refinement steps recorded for the trace view; 0 = off. Recording costs a little time. |
| Seed | Loop tab | `--seed=N` for every solver; 0 = clingo's default. It changes the search only with **Randomized search** (Loop tab, or **randomized** under Run options) or randomising solver options such as `options "--rand-freq=0.05"`. Also under Run options (**Seed**). |
| Randomized search | Loop tab, Run options | `settings.randomize`: `--rand-freq=0.2 --sign-def=rnd` in every solver, so that the seed changes the search. |
| Threads | Loop tab | Loads the threaded engine (`clingo-mt`); then `options "-t 2"` works. Needs a cross-origin isolated page. Not stored in the project. |
| Constants | Loop tab | `settings.constants`, see [Constants](#manual-constants). |
| Solver options | loop script | `options "..."` on a `solver` line: any clingo option, such as `--heuristic=Domain`, `--enum-mode=record`, `--opt-strategy=usc`. |

Shape 1 note: clasp's default enumeration keeps refinement clauses added during a search only
weakly; later candidates may violate them. The result stays sound (every candidate is checked),
but refinements prune less. `options "--enum-mode=record"` on the abstraction solver keeps them.

Colour theme: the theme button in the top bar (and in Settings) cycles through Auto (follow the system's
light or dark setting), Light and Dark. The choice is kept in this browser and also applies to the
pages of the guide. The editors and the charts follow it.

## Running

**Run** (or Ctrl+Enter / Cmd+Enter anywhere on the page) validates the project, then starts the run
in the worker. While a run is active all editors are read-only.

Keyboard: the tab row is in the Tab order (arrow keys switch tabs, as in any group of radio
buttons, in the order of the tab row); the **Project** menu opens with Enter, its items take the arrow
keys, and Escape closes it; the **?** of a fragment or of the loop script opens its explanation in a blue
box under the heading, as a tab's **?** does (Enter or a click; again to fold it; `aria-expanded` says
which). Run status and run messages are
announced to screen readers (`role="status"`). Below 650 px the tabs show their icon with a short
name under it; below 760 px the top bar puts the run's actions on a row of their own and the
theme button is only in Settings.

Validation, in order: compile the loop script (errors marked in the Loop tab); for each solver and
link, parse its fragments with `clingo --mode=gringo` and the constants (syntax errors and unsafe
variables marked in the Programs tab, with fragment and line); check `expand` parts; check
constants; check `-t` against the engine. A run starts only without errors.

While you type, each edited fragment is parsed on its own with `clingo --mode=gringo` 0.8 s after
the last change (only while no run is active; a run cancels a pending check, and the result of an
older edit is dropped). Syntax errors and unsafe variables are then marked at once, as the loop
script is compiled 0.5 s after each edit. On a screen narrower than 760 px the editors wrap long
lines. Each mark is in the gutter and, as text, in a list under the
editor ("line 2: unsafe variable Z (…)"; a click on the line number goes there; clingo's full message
folds under it). An error past the last line with text, such as "unexpected EOF" after an
unfinished rule, is put on that line.

| Run status | Meaning |
| --- | --- |
| `ready` | No run yet, or its results were cleared or replaced by another project (`data-state="idle"`). |
| `validating`, `running`, `paused` | As named. |
| `finished` | The run ended with outcome `finished`, `solutions`, `limit` or `stopped`. |
| `error` | Problems before the run, a runtime error (outcome `error`), or the engine stopped unexpectedly. |
| `aborted` | Abort was pressed; what arrived so far stays on screen, and the result line says how far the run got ("Aborted after 2.5 s: 4,035 solutions so far."). |

| Outcome (`D` event) | Meaning |
| --- | --- |
| `finished` | The script ended (or `stop` without a message). `exhausted` tells whether the last search or solve without assumptions was complete: then the solution list is complete. |
| `solutions` | The wanted number of solutions was reached. |
| `limit` | The time or candidate limit was reached. |
| `stopped` | `stop "msg"`, or Stop pressed (detail `stopped by user`). |
| `error` | A runtime error; the message is in the Output tab and marked on the loop line. |

**Abort** terminates the worker at once and starts a new one. On a cross-origin isolated page
(see [URL parameters](#manual-url-parameters-and-browser-storage)) there are also **Pause** /
**Resume** and **Stop** (ends the run cleanly, with final statistics). On a page that is not
isolated these buttons are hidden: the worker cannot be paused there. A pause makes the runtime send
fresh statistics before it waits, so the counters show the state at the pause. There is no Step
button (removed 2026-11-24): to go through a run one step at a time, record it (Loop tab, Recording)
and move the Observatory's cursor, which every view follows.

Messages from clingo (infos and warnings, such as `atom does not occur in any rule head`) name the
fragment and the line within it (`check:3:5`), and are marked in that editor after the run (blue
for infos, yellow for warnings). Common runtime errors get a hint sentence. "clingo stopped
unexpectedly" means the engine trapped (see [Hard rules for raw Lua](#manual-hard-rules-for-raw-lua));
the Output tab then shows the last lines received.

### Audit

**Audit** (next to Run) checks the refinements of a loop script against every candidate and every
counterexample of the instance, instead of the pairs one run happens to visit. The top bar says **running audit** meanwhile. When the
instance picked in the top bar is marked `audit: false`, Audit audits every instance that is not, one
after the other (**running audit (3 of 18: …)**), and the Instances tab sums up their verdicts.

1. Every candidate: the models of the abstraction without refinements, one per assignment of the
   interface atoms of the audited link (a `#minimize` is ignored here).
2. Every counterexample of each candidate (all models of the check under the candidate).
3. A candidate without a counterexample is a solution.
4. Clause refinements (`G.clause`): each distinct relevant set R of a candidate M is one pair. The
   pair is unsound when some solution agrees with M on every atom of R: the clause would remove it.
5. Rule refinements (`A.expand(part, name = X.atoms(p/n))` with X a counterexample): each distinct
   set of facts is one refinement. It is unsound when grounding the part with these facts leaves a
   solution without a model.

The verdict is "sound for every candidate and counterexample of this instance", or `unsound` with a
witness: candidate, counterexample, relevant set (or facts), the lost solution and the atoms on
which candidate and lost solution differ. The witness with the fewest such atoms is chosen; one of
them should usually have been relevant. Blocks need no audit. `G.clauses` refinements are audited
like relevant sets: each `clause(Id, _, _)` group of a counterexample is one pair, unsound when a
solution falsifies every literal of the group.
6. Core refinements (a loop that refines link G only by cores: `G.core(C)`, `C.core.on(G)`,
   `C.core.minimal.on(G)`): the check is taken as a witness check, so a candidate is a solution
   when C has a model under it; every refuted candidate's core (made minimal when the script uses
   `.minimal`) is one pair, unsound when a solution agrees with the candidate on the core's atoms.
   A core of the check under these assumptions cannot remove such a solution, so the audit confirms
   the loop's solution count and its cores; it cannot see a check of the wrong polarity
   (`guide-10-core-misused`): compare with the reference run for that.

The audited link is the one that leaves the top solver; with several, the one the script refines
(or name it with `--link`). A check solver that passes models on (a chain) is refused, and so is a
link refined by lifted clauses (the keyword `lift` with `G.clause`, or `G.lift(M, X)`): those clauses
are computed from the ground programs and certified one by one, while the audit builds its clauses
from `relevant/1` (a lift link's `G.clauses` is still audited; the symbolic audit declines lift
links as well). Above
200,000 candidates the audit stops with outcome `limit`. Its run history row shows the verdict in
the column **Audit**, and runs with the same fragments and constants show it too.

### Audit modes

Optional. **Audit** sits in one group with its mode, "Audit by …". A mode the loop does not support is marked "(not for this loop)", and the
Audit button's tooltip says why (an `expand` loop, a chain, a loop refined only by blocks, no space). The mode, and for a space audit the space and
the bound, are kept with the project (`settings.audit`): a reload, a download or a share brings them
back; a project without it opens with enumeration.

- **enumeration** (default): the audit above.
- **symbolic search**: the same question as one search with an inner CEGAR loop (`lua/bounded.lua`): a
  candidate M, a counterexample X of M and a candidate M' that X's clause removes, where M' has no
  counterexample. None: sound. Found: unsound, with the same witness fields (the fewest differing
  atoms, as the audit; ties may be broken differently). It covers `G.clause` and `G.clauses`
  (blocks and cores are sound by construction) on one link; `expand`, `lift` links and chains get
  the verdict `unsupported` with the reason. Every counterexample counts, also when the loop asks
  for `optimal` or `limit` ones. Its time budget is the project's time limit (60 s when none); without
  a verdict by then: `budget`. The panel shows the rounds of the inner loop, its refinements and
  the blocks it used (a check that is not stratified is refined by blocks). Use it for instances
  marked `audit: false`.
- **space** (only for a project with [spaces](#manual-spaces); the space select shows each space's
  description): pick the space and the bound K; the
  symbolic audit runs for k = 1, 2, …, K (from the space's `from`) on every instance of the space
  at once, and stops at the first k that is not sound. "Sound up to K" holds for every instance of
  the space up to K, and says nothing about larger ones. An unsound verdict shows the instance it
  breaks on, with **Save as regression instance**. The run history's Audit column shows `sound ≤ K`
  or `unsound at n = 2` (the bound by its own name, with the values of ranged parameters:
  `unsound at n = 2, w = 3`).

After a verdict the panel offers the next step: an unsound audit, **See it in the candidate space**
(Observatory); a sound or unsound one, **Check a space** (or **Write a space** when
the project has none); an audit stopped at its candidate limit, **Audit by symbolic search**; an
unsound space, **Save it and audit it** (a regression instance, audited by enumeration); a sound
space, **Try a larger bound**. The per-k line joins runs of sound steps (`1-11 sound (1 round
each) · 12 unsound`).

**Find a run that loses it** (every unsound verdict; also **Find a run that loses one** in the
candidate space when the run shown lost nothing): a **seed sweep**. An unsound audit means that the
loop *can* lose a solution; a run loses it only if its search proposes the bad candidate before the
solution is found and the check answers with the bad counterexample. The sweep runs the instance
(for a space, its saved witness instance; the top bar's variant) to all solutions with a randomized
search for seeds 1 to 50, and stops at the first run that finds fewer solutions than the true count
(the audit's count; for a symbolic or space audit, from an enumeration audit of the instance first).
It then sets that seed and Randomized search in the Loop tab (so **Run** repeats the run), records
the run with every step and computes the candidate space, whose summary names the first refinement
that removes a solution. When none of the 50 seeds loses one, the run message says so: the bad
refinement is still possible (`Control.seedSweep` in `js/control.js`, `app.sweepAndShow` in
`js/init.js`).

### Certificates

**Certificates** (Loop tab; `settings.certify = "report"`) gives every refinement clause the
cheapest certificate that holds and counts them in the Statistics tab: level 0 a block, level 1 an
unsat core, level 2 a three-valued evaluation of the check's ground program with the
counterexample's guesses fixed, level 3 one unsatisfiable solver call on a product of abstraction
and check. A certified refinement removes no solution, whatever the instance's other candidates
are. Uncertified does not mean unsound (use Audit). Each clause gets a `K` event
(`c`, `i`, `l`, `level`, `verdict`, `reason`), and the final `S` event a `certificates` object.

Expansions are certified too: the rules that `S.expand` grounds get level 3 when no candidate
they remove escapes the counterexample whose atoms were the facts (the step must define new atoms
by stratified rules). With `settings.certify = "exact"` (the third choice of the select) a clause
that levels 2 and 3 leave open goes to **level 4**: a search on scratch copies of the two programs
for a candidate the clause removes that has no counterexample. It reports the lost solution
(verdict `unsound`), certifies (level 4), or stops after `settings.exact_seconds` (default 2 s).

### Recordings

A recording with **proof** (Loop tab; `settings.record.proof`, `tools/run.mjs --proof FILE`) is a
proof log: every counterexample and the certificate level of every refinement.
`python3 tools/certcheck.py project.json log` confirms the solution count from it with code that
shares nothing with the runtime (four checks: counterexamples are answer sets, certificates
verify, solutions have no counterexample (for a witness check: every solution has a witness),
nothing else is left). Its `--json` verdict can be
imported in the Statistics tab ("Import certcheck verdict").

**Recording** (Loop tab, limits block; **record steps and calls** under Run options sets it to every step with solver calls, or turns all recording off) records the steps of a run as compact `R` events: every
step, the first N, every N-th, the last N, or a sample of N; **solver calls** adds a `C` event per
call. The setting is `settings.record` (absent when off). Recording costs run time: 10 to 35 % on the library examples measured (graph-coloring 9.2 s instead of 6.9 s). Every run's events are kept:
**Download recording** (Project, Recordings) saves them as a `.cprec` file (gzip; header line, then the event
lines), **Open recording** replays one without the engine (run status `replayed`). Each `fast`
library example has a replay in `examples/replays/`.

## Output and statistics

Every result tab shows one run, audit or replay at a time: the one the top bar's **Shown** line
names, and the run history marks with ▶. After an **Audit**, the Output tab shows its verdict (its
Solutions and Trace say that an audit does not run the loop), the Statistics tab's Summary shows the
audit's own figures (verdict, candidates, counterexamples, refinements checked, solutions; for a
symbolic or space audit the rounds and refinements of its inner loop), and the solver tables, the
charts and the Observatory show the audit's own solving (one check per candidate of the unrefined
abstraction), with a note saying so; the next Run replaces them. The run history keeps both.

### Output tab

- **Result line**: outcome, time, solution count, whether the search was exhausted ("the loop finds
  no more": that these are all the solutions holds only for a sound loop). When the instance's true
  count is known (its expected count, or an enumeration audit of the same program in the run
  history) and an exhausted run found fewer, the line says so in red: "But the instance has 61 (the
  audit of the same program): this run lost 50." **Clear**, next to it, removes the results of the
  last run: output, statistics, trace and recording (the run history stays). Before a run (and after
  Clear) the line says "No run yet" with what to press, and the Solutions, Trace and Messages
  sections are not shown.
- **The run in words** (`js/run-story.js`), under the result line after a run (not an audit): who
  proposed how many candidates, how many the check refuted, the refinements (by kind, and the mean
  clause length: the shorter, the more each rules out), how many passed, and whether these are all
  the solutions (exhausted) or the run stopped early.
- **Solutions**: numbered, shown atoms and cost. At most 1,000 are shown; **Download** saves all
  kept solutions (up to 200,000) as text, one per line (`n: atoms`).
- **Trace**: one recorded step at a time (slider, Previous, Next). Its label counts the trace's own
  steps ("traced step 3 of 46"); with Recording set to every step it also names the recorded step,
  the Observatory's numbering, which counts solutions too ("recorded step 4 of 49, as in the
  Observatory"). **Candidate** (true interface
  atoms; the atoms in the refinement highlighted; an empty candidate is `{ }`, no interface atom true), **Counterexample** (shown atoms of the check's
  model), **Refinement** (clause literals such as `-pick(3)`, or the facts of an expansion). Step
  kinds: `reject` (Shape 1 clause), `partial` (a clause from `on partial`), `add` (clause added between solves), `expand` (rules grounded),
  `error` (a step that ended the run with an error; the view jumps to it). A counterexample with no
  relevant atom is a `reject` with no literals: the empty clause, which ends the search.
  Each atom's tooltip says what it is: a candidate atom in the refinement, a counterexample atom, a
  literal of the clause (what must change), or a fact of an expansion (`js/glossary.js`).
- **Messages**: clingo messages grouped with a count, `log` lines, errors (with a collapsed Lua
  traceback) and hints.

### Statistics tab

Every column header with a dotted underline has a tooltip that says what the number means (`GLOSSARY` in
`js/glossary.js`): Sat and Unsat of a check, Choices, Conflicts, Mean length, ... .

| Part | Content |
| --- | --- |
| Summary | Outcome, elapsed time, candidates, counterexamples (models that refuted a candidate), refinements and their split (from counterexamples, from cores, blocks, and other when there are any), solutions; the headers' tooltips give the counting rules (below). **Per link**: the same counts per link. After an audit: the audit's verdict and its own figures instead. The top bar's live counts use the same time format and show the split in brackets. |
| Solvers | Per solver: fragments, options, calls, sat, unsat, solving time (exclusive of nested solves), time per call, grounding time, choices, conflicts, restarts, atoms, rules, expansions. |
| Refinements | Clauses, mean and largest length, expansions, restarts, automatic blocks (solutions blocked so that a later search does not report them again). |
| Cores | After a run that refines by cores: how many cores and their lengths (the clause-length buckets), as clasp returns them and minimised (`core.minimal`), with an approximate mean. The `S` event's `cores` (`plain`, `minimal`). |
| Charts | Candidates and refinements over time (a run too short for a curve shows its points, with a note; after an audit, a note);  time split per solver; clause length distribution (1, 2, 3–4, 5–8, 9–16, 17–32, 33–64, 65+); after a `track` statement, the tracked values per round (one line per name, a value holds until the next). |
| Custom counters and tracked values | The `count` statements, and the last value of each `track` series. |
| Run history | One row per run: time, loop and instance (**Loop [instance]**: the loop's first line, the instance in brackets, the variant), outcome, elapsed, candidates, refinements (in brackets: from counterexamples · from cores · blocks), mean clause length, solutions, seed. Two runs of the same fragments with all solutions, both exhausted, with different counts are marked red: one of them is unsound. The row of the run the tabs show is marked ▶ (none after Clear, or after another project is loaded). **Rerun with 5 seeds** (seeds 1 to 5 with a randomized search, whatever the Loop tab's setting), **Clear run history** (asks first; disabled while empty), **✕** on a row removes that run only (the ▶ mark and the Compare picks follow), copy as text or JSON. Each row has a **Note** (kept with the run history in the project) and a **Compare** box: two ticked rows are shown side by side below the table (counts, mean clause, per-solver calls, time and conflicts, with the change). |

Counting rules:

- *Candidates* are the assignments seen by `on candidate` plus models returned by `solve`/`models`
  of solvers without incoming links.
- A *counterexample* is **a model that refuted a candidate**: a model is counted the first time a
  refinement is built from it, by `G.clause(M, X)`, `G.clause(X)`, `G.clauses(X)`, `G.lift(M, X)`
  or `S.expand(...)` with its atoms (`X.atoms(...)`), and at most once, however many clauses come
  from it. A satisfiable solve whose model is not used for a refinement (a ranking listed by
  `C.models`, a witness) is not a counterexample. A loop with a witness check refines by cores
  (`C.core.on(G)`: `lang-core`, `maxsat-ihs`), so it has no counterexamples: its refutations are
  counted under cores.
- *Refinements* are counted by source: **from counterexamples** (`from_models`: clauses and
  expansions built from a counterexample), **from cores** (`from_cores`: `G.core(C)`,
  `C.core.on(G)`, `.minimal`, and expansions with a core), **blocks** (`G.block`, `G.above`,
  `G.below`, and the automatic blocks of accepted solutions in a search) and, only when there
  are any, **other** (clauses the script builds itself, such as a unit clause `S.add(u)`, and
  expansions from neither a counterexample nor a core). The refinements of a run are their sum.
- The same counts are kept **per link**: a counterexample and a refinement are credited to the
  link whose refinement used them, so in a chain A -> B -> C the models of C that refute B's
  candidates count on B -> C, and the cores of C that refine A on A -> C (`qbf-three-blocks`). An
  expansion is credited to the link from the expanded solver to the model's (or core's) solver;
  an automatic block to the solver's link when it has exactly one.
- The raw satisfiable and unsatisfiable solves stay in the per-solver statistics (Solvers table:
  `sat`, `unsat`).

The Statistics tab's **Summary** shows the counterexamples and the refinements with their split,
and **Per link** the same per link; the top bar's live line shows the split in brackets, the run
history in brackets after the refinements (from counterexamples · from cores · blocks), campaign
rows have the fields `counterexamples`, `from_models`, `from_cores` and `blocks` (also as
metrics), and `tools/run.mjs` prints them. A recording made before this rule counts every
satisfiable solve under assumptions as a counterexample, and its refinements are its clauses and
expansions.

### Observatory tab

Tab 11 (`?tab=11`). **Loop anatomy**: one box per solver (name, fragments, calls, sat, unsat,
solving time, a `+k` badge after k expansions), placed in columns by the longest path over the
links, and one arrow per link labelled with its name and interface size (from the `H` event); a
link flashes on each recorded step through it (above 30 steps per second the label shows the rate
instead). **Timeline** (needs **Record calls**, the same setting as in the Loop tab): one lane per
solver; a call is a bar from its start to its end coloured by result (sat, unsat, interrupted); a
search is a thin band; marks above the lanes show solutions, refinements and expansions; after a `track` statement each tracked series gets a lane of its own under the solvers, a step line between its lowest and highest value, so a bound lines up with the call that moved it; calls
narrower than a pixel share a column split by the share of sat and unsat calls. Wheel zooms, drag
pans, double click shows all. It shows where the run's time goes (which solver, which calls). A
legend names the colours; without recorded calls the timeline and the line table are hidden and a
line says so, with a button **Record calls and run again** (it ticks Record calls, kept with the
project, and runs). **Cost per line**: one row per loop line with calls, sat, unsat,
exclusive time (nested calls subtracted) and time with nested calls, sorted by time; a click
selects the line and filters the timeline; after a run the loop editor shows the same figures as
info annotations. The **Domain view** (see [Writing views](#manual-writing-views)) and the **Candidate space** follow.
Under the cursor bar, folded under **Export and data tables**, **Export view (SVG)** saves the domain view at the cursor's step and **Export
candidate map (PNG)** the candidate space map; each is disabled (its tooltip says why) until there
is a view or a map to save.

### Candidate space

The **Candidate space** region (Observatory) shows every candidate of the unrefined abstraction at
once, one square each, from the audit's enumeration (so the same limit of 200,000 applies). The map
is of **one recorded run** and of **one link**: the link the audit enumerates (the candidates are
the assignments of its interface atoms), so it draws only that link's refinements. When the run
also refines other links (a winner link, the links of a chain), the summary says how many and on
which link (**Other links**), so that the top bar's refinement count and the map's can differ
without a mystery. A block that follows a reported solution of another solver (a loop that lists a
candidate's outcomes with `C.models` and then blocks it, as `kemeny-rankings`) counts as an
acceptance, not as a lost solution. The line above the map names the run (instance, variant, recorded steps),
and the map is cleared, with a note, as soon as another run, an audit or a replay replaces it, or
another project is loaded (the top bar's **Shown** line says which run the tabs hold). An instance
marked `audit: false`, or one whose candidates do not fit in memory, gets no map, with the reason;
the blame matrix is still drawn from the recorded steps.
**Compute** audits the instance and variant the recorded run used, and needs a run recorded with every step (Recording "every step", Loop tab); without one it
offers **Record every step, run, compute**, which sets that recording, runs and computes. The colour of a
square is its fate up to the refinement chosen with the slider or the cursor: alive, alive and a
solution, removed earlier, removed by this refinement, a lost solution (a solution some refinement
removed: the run is unsound), an accepted solution; a legend under the map names them. The summary
has three parts: **This instance** (candidates, solutions), **This run** (refinements, candidates
left, removals that hit a candidate already removed and clauses that contain an earlier one: wasted
work) and **Lost solutions** (the first refinement that removes a solution: the run is wrong; or
none, with the reminder that this does not make the loop sound, and the buttons **Audit this
instance** and **Find a run that loses one**, a seed sweep). Hover shows a candidate's atoms and the
refinement that removed it; a click moves the cursor to that step. **The refinement at the cursor**
is shown under the map: its number and step, the candidate it refined, the counterexample (from the
trace, which keeps the first **Trace steps** of a run), the clause it added ("at least one of" its
literals), and how many candidates and solutions it removed; **Show in the trace** opens the Output
tab's trace at that step. The map shows the refinements this run made: when no refinement of the run
removes a solution, an audit can still be unsound (it checks every refinement the loop could make,
and the run's search order may avoid the unsound one). Two orders: by the most blamed atoms (a Z-order over
the atoms the refinements rely on most), or rows by the number of true atoms. Below the map: the
number of alive candidates per refinement, and the **blame matrix** (refinements by atoms; a cell is
coloured when the refinement's clause contains the atom, by its sign). **Compare with a recording**
lays a second recording of the same project and instance over the map: removed by this run only, by
the second only, or by both.

### The linked cursor

One cursor (the bar at the top of the Observatory) drives every view: the domain view, the
candidate map, the call timeline, the line table and the trace of the Output tab. The left and
right arrow keys move it one step (Shift: ten); "follow the run" keeps it on the last step; a range
restricts the line table and the alive curve. Its label counts recorded steps with Recording set to
every step ("recorded step 16 (16 of 16, reject)", the solutions included), else the trace's steps
("traced step 13"). Exports: the view as SVG, a storyboard strip of
chosen steps, the map as PNG, and the data as tables. "Compare with a recording" lays a second run
of the same instance over the map and beside the domain view. A link with `replay=` (a file of
`examples/replays/`), `step=N` and `view=<name>` opens a recording on a step and view;
`lecture=1` shows the view alone with its notes as captions.

### Writing views

A **view** draws a step of the loop in the problem's own terms (Observatory tab, "Domain view").
It is a fragment with two parts and a `views` entry naming the fragments it reads:

```asp
#program scene.                       % what stays: drawn once
draw(layout(graph)).
draw(node(V))   :- node(V).
draw(edge(U,V)) :- edge(U,V).
#program frame.                       % one step: cand/1, cex/1, lit/2, kind/1, step/1
draw(attr(node(V), fill, deleted)) :- cand(del(V)).
draw(emph(node(V)))                :- lit(del(V), _).
draw(note("A triangle survives.")) :- kind(reject).
#show draw/1.
```

```json
"views": [ { "name": "view", "fragments": ["shared", "view"] } ]
```

A view is made and edited in the Observatory, not in the Programs tab: **New view** starts one (a
fragment of the view's name, with comments on what goes where, reading `shared`), **Rename** and
**Delete** act on the selected view and its rules, and **Edit this view** opens its rules in an
editor, with checkboxes for the program fragments it reads. The drawing follows as you type. A
fragment that a view names and the loop script does not use is such a view fragment: it is not
listed in the Programs tab, which says where the views are edited.

Marks: `node/1`, `edge/2`, `cell/2`, `item/2`, `rank/3`, `attr/3` (keys `fill`, `stroke`,
`label`, `weight`; a fill or stroke value is a class, coloured by first use; weight 0 draws no outline, for a label without a box), `emph/1`, `ghost/1`,
`note/1`, `layout/1` (`grid`, `list`, `circle`, `layers`, `graph`), `pos/3`. **Show** switches
between **steps** and **solutions**. In steps mode the slider (and the Observatory's cursor) picks a
recorded step: the trace's `T` events, or the `R` events of a run recorded with every step. The
trace keeps only the first steps of a run (**Trace steps** in the Loop tab, 200 by default), and
then the label says so ("traced step 200 of 200; the trace keeps only the first 200 steps of the
run"). In solutions mode the slider picks one of the run's solutions (up to 1,000), drawn with
`kind(solution)` and `cand(A)` for each of its shown atoms; the label says when it was found as far
as the recording knows: at step N (recorded with every step), between two traced steps, or after
the last traced step, in which case when exactly is not known. A solution is never shown as a
step: the trace has no step for an accepted candidate. The drawing keeps every
position between steps; dragging a node stores its position in the project. **Suggest a view**
writes a first view from the predicates of the interface. The view runs as plain clingo with the
instance and the named fragments, so a mistake shows as a clingo message. Twenty-one library examples ship a view (the guide's clique examples, the
tutorial, `clique-colouring`, `af-preferred`, `arrowing`, `choosability`, `qbf`, `bsml-entailment`, `bsml-proofs`, and the puzzle
generators: the five `sudoku-*`, `binairo`, `futoshiki`, `akari`, `slitherlink`); the puzzle a
generator found is its solution (Show: solutions). A view program gets the project's constants: a fragment's own
`#const k = default.` takes the project's value. `cand/1` holds only interface atoms that are not
facts: draw what the instance fixes in the scene part.

### Refinery tab

Tab 12 (`?tab=12`), under **Analyse**; its code and its own engine are loaded when it first opens. It shows what a loop *could* have done, not
just what it did: at one step, every refinement clause that was possible there, and over a whole run,
how its length compares with the best and worst runs that the same refinements allow. Everything is
computed on small instances by enumerating the candidate space, as the [audit](#manual-audit) does,
in the Refinery's own Web Worker with its own clingo-wasm instance. **Run**, **Audit**, **Abort** and the
batches work as usual while the Refinery computes, and the Refinery's **Cancel** stops only the Refinery. The Refinery
stores nothing in the project and writes nothing to the run history; its settings are kept in
`cegarplay.lab.*` (removed by **Reset everything**). The tab's parts depend on each other in order,
and say why when they are disabled. When the project was edited after the space was computed, an
amber line says so and the older results stay on screen.

**Definitions.** All parts rest on one precomputed space of one link G (the audited link, or the
one named under **Link**):

| Term | Meaning |
| --- | --- |
| interface I | The non-fact interface atoms of G, numbered as in the Candidate space (and the recordings' `I` and `R` events). |
| candidates, solutions, bad | The models of the unrefined abstraction, one per assignment to I; solutions have no counterexample; bad candidates are the others. |
| cl(M, S) | For a bad candidate M and a set S ⊆ I: at least one atom of S takes a value other than M's (`G.clause(M, X)` with S the relevant set of X; `G.block(M)` with S = I). |
| R(M, S) | The removal set: the candidates that agree with M on S. |
| sound | R(M, S) has no solution: S meets every D(M, s), the atoms on which M and a solution s differ. The minimal sound sets are the minimal hitting sets of these sets. A superset of a sound set is sound and prunes less. |
| forced atom | An atom in every sound set of M: some solution (the witness) differs from M only there. |
| justified by X | X is also a counterexample of every candidate in R(M, S). Justified implies sound, not the other way round. It is checked with certificate level 2 on S's values, else one solve of the check per candidate of R(M, S) with X's choices fixed (the heads of the check's choice rules, as in X), up to a cap. |
| Opt(M), schemes | **loop**: one option per distinct relevant set over all counterexamples of M (the audit's pairs), each `clause/3` group for `G.clauses`, the block for a loop refined only by blocks; **omniscient**: every minimal sound set of M; **block**: S = I. |
| pruning | The candidates of R(M, S) still alive at a step; total removal is \|R(M, S)\|. |
| idealised run | Proposes alive candidates: a solution is accepted (no cost), a bad candidate M is refined with one option of Opt(M), which removes R(M, S). It ends when only solutions are alive; its length is its number of refinements. |

The idealised run ignores clasp's weak retention of clauses in Shape 1 (`--enum-mode=record`): a
real Shape 1 run can propose a removed candidate again and be longer than the worst idealised run.
The tab says so wherever it compares a real run with idealised ones.

**Refinery bar.** The instance and variant (at first those of the top bar; changing them here does not
change the top bar), the link (empty: as the audit chooses it), **Steps from** (the latest run of the
page, an opened recording, or free), **Compute space**, **Cancel**, the status line ("space: 412
candidates, 37 solutions, 375 bad, 12 interface atoms"), and **Limits**: candidate cap (200,000, the
audit's), counterexamples per candidate (20), minimal sets per candidate (200), exact-bounds
threshold (3,000 bad candidates), time budget (30 s per clingo computation and for the simulation),
simulation runs (1,000). The space is computed once per project version, instance, variant and
link, and kept in the Refinery worker's memory. Until a space is computed, one line under the bar
says what Compute space gives, and the sections below are not shown.

**Space.** The counts, the options per scheme, and whether the loop scheme is sound on this instance
(the same answer as the audit, with the same witness: the fewest differing atoms).

**How to read this.** Under each heading a folding block defines the terms of that part (candidate,
counterexample, option; the inspector's tables, option map and lattice; the three schemes; the run
against the bounds). Under **Scheme** a line says what the chosen scheme lets an idealised run do.

**Busy line.** While the Refinery computes, or while a run started from the Refinery runs, a line with a
spinner, what is being computed, the elapsed time and **Stop** appears under the control that
started it (Stop is Cancel for the Refinery's computations and Abort for a run). The Refinery bar's status line
and Cancel say the same.

**Step inspector.** From a run (a run recorded with every step: Loop tab, Recording, or **record steps and calls** under Run options) with a step
slider, **Previous** and **Next**; the alive set before the step comes from replaying the run's
earlier clauses over the space. Or free: any bad candidate from a list ordered by true atoms, by
counterexamples or at random, with every candidate alive. For the candidate M:

1. **Counterexamples** (on request: one more run of the check): the first N, each with its relevant
   set, clause length, total removal and status; the one the run used is marked.
2. **Atoms**: one row per interface atom: M's value, whether it is in the loop's clause, **forced**
   (a click names the witness solution), in how many minimal sound sets it appears, and for the
   selected set S the one-atom changes: dropping it (still sound? how many more removed) and adding it.
3. **Option map**: clause length against pruning at this step, for the minimal sound sets (capped,
   with a note), the loop's options, the block, the run's clause and, on request, the lifted clause
   (certificate levels 2 and 3, as `lift`). The Pareto frontier of the sound points is drawn.
   Colours: unsound (the hover names a lost solution), sound but not justified (or not checked),
   justified. A click (or the **Set** list) selects a set for the atom table.
4. **Lattice**: the Hasse diagram of the subsets of the loop's clause atoms plus the forced atoms,
   each node sound or unsound with its pruning; only up to 10 atoms.
5. **The verdict line** (a polite live region), for example "The loop's clause has 6 atoms and
   removes 14 candidates. The smallest sound clause has 3 atoms and removes 41. edge(2,4) is forced
   by the solution {edge(1,2) edge(2,3)}."

Minimal sound sets come from clingo (`--heuristic=Domain --enum-mode=domRec` with a false sign
heuristic on the chosen atoms; under the cap, one cardinality-minimal set by `#minimize`).

**Run bounds.** For a scheme (loop, omniscient, block), the exact best and worst idealised runs: one
ASP program, with facts `o(O,C)` (option O of bad candidate C) and `r(O,D)` (O removes D), one
chosen option per chosen candidate, the condition "every bad candidate is chosen or removed by a
chosen clause", and clingo's `#edge` acyclicity constraint on "the clause of C removes the chosen D,
so D comes first", minimised or maximised. Two bounds come without clingo. The **packing bound**:
bad candidates of which no single option removes two each need a refinement, so the best is at least
their number. The **matching bound**: of two candidates whose every option removes the other, at most
one is refined, so the worst is at most \|Bad\| minus the number of such disjoint pairs. A value is
**proven** when clingo proves it optimal or when it reaches its bound (the sum-free sets: best 14,
the packing bound). When the time budget runs out first, the result is an interval ("worst ≥ 16,
≤ 162, not proven within the budget of 30 s"). Under the block scheme best = worst = \|Bad\|.
Above the exact-bounds threshold only the simulation runs. The simulation: idealised runs in random
order (an option at random; for the loop scheme also the first counterexample's option), and two
greedy policies (each step the candidate and option that remove the most, or the fewest, alive
candidates). A histogram shows the lengths with the bounds, the greedy results and the median.
When the loop scheme is unsound, the bounds name the solutions their runs put at risk, the
simulation counts the runs that lose solutions, and the text says to audit the instance.

**This run against the bounds.** Needs a recorded run of the same instance and variant and the loop
scheme's bounds. **Record a run and place it** does all of it: the page's Run on the Refinery's instance and
variant, to all solutions (as the idealised runs), recording every step whatever the Recording
setting says (the setting is not changed), then the steps, the loop scheme's bounds when missing, and
the placement. **New seed: run again** does the same after setting a random seed and a randomized
search under Run options (**Seed**, **randomized**), where Run repeats that run. A line names the placed
run: the latest run of the page (with its start time, instance, variant and, for a run started here,
its seed) or the opened recording. When only the bounds are missing, **Compute them and place the
run** does that. **The ladder** puts on one axis of refinements: best (omniscient), best (loop
scheme), greedy best, the simulation's median, this run, greedy worst, worst (loop scheme) and
\|Bad\| (the block scheme); unproven values are intervals. Under it, the run's percentile among the
simulated runs (shorter runs, ties counting half). **The decomposition**: abstraction looseness
(\|Bad\| and \|Bad\| / \|Cand\|), refinement strength (best of the loop scheme − best omniscient: what a
better `relevant/1` could save at best), order luck (this run − best of the loop scheme, and the
percentile; for a sound loop scheme the strength is never negative, as every sound clause contains a
minimal sound set that removes at least as much). **Regret per step**: the pruning of the run's clause, of the best option of Opt(M) at
that step, and of the best minimal sound set; the five steps with the largest regret open in the
inspector. **Compare with a recording** lays a second recording of the same instance over the ladder
and the regret chart. A run outside the idealised range is shown with the likely cause (weak clause
retention in Shape 1, refinements of candidates an earlier clause had already removed, restarts,
refinements outside the model); when the worst is not proven, a run longer than every idealised run
found is shown as "not certainly outside". The sum-free sets' Shape 1 run makes 46 refinements, 32 of
them on removed candidates; the same loop in Shape 2 makes 14.

**Exports**: the space and all results as JSON, each table as CSV, each chart as SVG.

**Unsupported** (version 1; the tab and the tool give the reason, exit code 4): `expand`
refinements, cores, refinements other than `G.clause`, `G.clauses` and `G.block`, checks on partial
candidates, chains, solver and link families, several links leaving the top solver, loops without links (queries to one
solver, as in `ja-leximax`), raw Lua loops, and instances marked `audit: false`. A `lift` link gets a space, the omniscient and block schemes
and lifted clauses in the inspector, but no loop-scheme bounds. A `clause/3` group is one option
with its own removal set; a group that does not remove its candidate is left out of the bounds.

**Headless**: every number of the tab also comes from `tools/lab.mjs`, with the same modules
(`js/lab/*.js`, `lua/lab.lua`):

```
node tools/lab.mjs <project.json | library id> [--instance ID] [--variant NAME] [--link G]
                   [--candidate HEX | --step N --record FILE] [--bounds loop|omniscient|block]
                   [--simulate N] [--seed N] [--record FILE [--compare FILE]] [--seconds N]
                   [--cex N] [--minimal N] [--exact N] [--limit N] [--justify [--lift]]
                   [-c name=value] [--json]
```

`--candidate` inspects a candidate in free mode, `--step N --record FILE` step N of a recording;
`--record FILE` with `--bounds loop` and `--simulate N` places the run against the bounds (the
ladder, the decomposition and the regret per step). Exit codes as `tools/audit.mjs`: 0 success,
1 error, 2 bad usage, 3 a limit or a budget (a bound not proven), 4 unsupported.

### Event lines

The runtime prints one line per event: `@@` + kind letter + space + JSON. `tools/run.mjs --json`
prints them as `{"kind": ..., "data": ...}`.

| Kind | When | Fields |
| --- | --- | --- |
| `H` | after grounding | `solvers` (`name`, `fragments`, `options`, `atoms`, `ground`), `links` (`name`, `from`, `to`, `atoms` = non-fact interface atoms), `settings` |
| `S` | every 0.25 s and at the end | `t`, `candidates`, `counterexamples` (models that refuted a candidate), `solutions`, `clauses`, `literals`, `maxlen`, `hist`, `expansions`, `restarts`, `from_models`, `from_cores`, `blocks` (refinements by source; `other` only when nonzero), `links` (per link name: `counterexamples`, `from_models`, `from_cores`, `blocks`, `other`), `solvers` (per solver: `calls`, `sat`, `unsat`, `time`, `ground`, `busy`, `choices`, `conflicts`, `restarts`, `atoms`, `rules`, `vars`, `constraints`, `k`), `counters`, `tracked` (only after a `track`: the last value per name), `partials` (only after an `on partial` call: their number), `minimised` (only after a `C.core.minimal`: their number), `labels` (only after an `accept … as NAME`: the count per name) |
| `V` | each `track` (the first 2,000 values per name) | `n` name, `i` round, `v` value, `t` |
| `M` | each solution | `n`, `atoms`, `cost` |
| `N` | each `accept … as NAME` | `label`, `n` (per label), `atoms`, `cost` |
| `T` | each traced step | `i`, `kind` (`reject`, `partial`, `add`, `expand`, `accept`, `error`), `solver`, `candidate`, `counterexample`, `literals`, `facts` |
| `W` | clingo message | `solver`, `code`, `message`, `fragment`, `line`, `col` |
| `L` | `log` | `text` |
| `E` | runtime error | `message`, `line`, `traceback` |
| `D` | last line of a run | `outcome`, `exhausted`, `detail` |
| `I` | with `settings.record`, after `H` | `links` (`link`, `from`, `to`, `atoms`), `solvers`, `record` |
| `R` | with `settings.record`: each recorded step | `i`, `k` (`r` reject, `a` add, `e` expand, `s` solution, `x` error), `s`, `l`, `n`, `t`, `c` (candidate, hex), `q` (clause, signed atom indices), `f` (facts) |
| `K` | with `settings.certify`: each refinement clause | `c`, `i`, `l`, `level` (0-3 or null), `verdict` (`certified`, `none`, `outside`), `reason` |
| `P` | audit with vectors | `set` (`candidates`, `solutions`), `link`, `from`, `v` (hex vectors) |
| `C` | with `settings.record.calls`: each solver call | `id`, `s`, `t0`, `dt`, `r` (`sat`, `unsat`, `int`), `p` (enclosing call), `n` |
| `A` | audit only: every 0.25 s, then the verdict | progress: `phase`, `candidates`, `pairs`, `unsound`; verdict: `verdict` (`sound`, `unsound`, `limit`), `link`, `kinds`, `candidates`, `solutions`, `counterexamples`, `pairs`, `unsound`, `at_risk`, `empty`, `atoms`, `t`, `witness` (`kind`, `candidate`, `counterexample`, `relevant` or `part` + `facts`, `solution`, `differ`) |

## URL parameters and browser storage

| Parameter | Effect |
| --- | --- |
| `?example=<id>` | Load the library example `<id>`. It does not replace the project kept in the browser until you edit it. |
| `&fragment=<name>` | With `?example`: open the Programs tab on that fragment's editor (`loop` opens the Loop tab; a view fragment opens its view's editor in the Observatory, **Edit this view**). Overrides `?tab`. An unknown name is ignored with a note in the status line. |
| `&from=guide/<page>.html#<anchor>` | Show a link "← Back to the guide" in the top bar, to that guide page. Only a page of the guide is accepted. |
| `?tab=N` | Open tab N: 1 Home, 2 Tutorial, 3 Programs, 4 Loop, 5 Output, 6 Statistics, 7 Internals (with `?internals=true`), 8 Manual, 9 Instances, 10 Campaign, 11 Observatory, 12 Refinery. The numbers are fixed; they are not the order on screen. |
| `&instance=<id>` | Pick that instance of the project in the top bar. An unknown id is ignored with a note. |
| `?internals=true` | Add **Internals** to the Project menu: a tab with the engine facts, generated Lua, raw event lines. |
| `?fresh=1` | Start from the default example (`tutorial-first-run`), ignoring the kept project. |
| `#p=<data>` | A share link (**Copy share link** in the Project menu): the whole project without its run history, in the URL fragment, which never reaches the server. `<data>` is `z` + base64url of the deflate-raw compressed project JSON (`u` + base64url of the plain JSON in a browser without `CompressionStream`). Takes precedence over the kept project and, like `?example`, does not replace it until you edit. A damaged link opens the default example with an error in the status line. Links over 8,000 characters get a warning. |
| `?replay=examples/replays/<id>.cprec` | Replay a library recording without the engine (it loads its example first). Only paths of that form are accepted. |
| `&step=N`, `&view=<name>` | Open the Observatory with the linked cursor on step N and that domain view. |
| `?lecture=1` | Lecture mode: the domain view alone, its notes as captions, the arrow keys move the cursor. |
| `?tour=1` | Starts the guided tour (it loads the example Sum-free sets; an edited project is kept as a snapshot first). |
| `?tour=loop` | Starts the loop language walkthrough (the same example; the same snapshot first). |
| `?nocoi=1` | Do not use the isolation service worker (and remove it). Pause, Stop and threads are then unavailable. |

The address bar follows the page (without new history entries): loading an example from the library
or the tutorial sets `?example=<id>`, switching tabs sets `?tab=N` (none for Home), and
the first edit, a new project or an uploaded file removes `?example`, `?fragment` and `#p=`. A reload
therefore shows the same example on the same tab. `nocoi`, `manual`, `internals` and `from` are kept.

With nothing kept in the browser the page opens with `tutorial-first-run` (a run of 0.1 s) and the
example library unfolded.

Example: `?example=gc-shape4&tab=5` loads graph colouring with Shape 4 and opens the Output tab.
The guide's links look like `?example=guide-01-demo-clause&fragment=check&from=guide/01-why-a-loop.html%23demo-clause`.

Browser storage (`localStorage`, per browser and site):

- `cegarplay.project`: the project being edited, with its run history, saved 0.8 s after each
  change and restored at start-up (unless `?example`, `?file`, `#p=` or `?fresh=1`). When the
  browser refuses (storage full or blocked), the project is kept without its run history, and if
  that fails too, Home says "Not kept in this browser"; download the project then.
- `cegarplay.ws` and `cegarplay.ws.<name>`: the **Workspace** (Project, Workspace and snapshots): projects saved by name
  (**Save in workspace** asks before it overwrites a name; **Open** asks before it replaces an edited
  project; **Delete**). Only in this browser: download a project to keep it.
- `cegarplay.snap` and `cegarplay.snap.<id>`: **Snapshots** (Project, Workspace and snapshots, below the workspace):
  copies of the project being edited, with its run history, to go back to. **Take snapshot** (a
  name is optional; without one, the date and time), **Restore**, **Delete**. Snapshots belong to
  the project's title: the list shows this project's, newest first; those of other projects are under
  *Other projects*. At most 20 per project; past that the oldest automatic snapshot goes first, then
  the oldest. Before a restore, and before another project replaces an edited one (an example from
  the library, a file, **New project**, **Open** in the workspace, after the question), an
  automatic snapshot "before …" is taken and **Undo** appears on a line of its own that says what
  replaced the project (also beside the library's "Loaded example" line, or in the note at the bottom of
the page); Undo brings that project
  back. Undo keeps its copy in memory, so it works for this visit also when browser storage is full
  or blocked; the snapshot list then says that storage is not available. A line above the list says
  where the project being edited stands: the same as a snapshot (named; that snapshot is marked
  "same as the project now" and its Restore is disabled), different from every snapshot, or without
  snapshots. "The same" ignores the run history and follows each edit. **Last action** names what the
  block did last, with the time.
- `cegarplay.lab.*`: the Refinery's settings (its Limits, the source of steps, the candidate order, the scheme), as JSON.
- `cegarplay.theme`: `"light"` or `"dark"` when the colour theme was chosen by hand (absent for Auto).
- `cegarplay.help-open`: the tabs whose explanation (the **?**) was opened, as JSON.
- `cegarplay.instances-open`: the Instances tab's parts (`generators`, `spaces`) that were unfolded, as JSON.
- `cegarplay.tour`: `{ state, at }` once the guided tour was started, closed or finished; while it is
  absent, a first visit offers the tour.
- `cegarplay.tour.observatory`, `cegarplay.tour.campaign`, `cegarplay.tour.refinery`: the same for the
  short tours of those tabs; `cegarplay.tour.loop` for the loop language walkthrough (never offered by itself).
- **Reset everything** (Settings, last block) removes every `cegarplay*` key above and the
  Campaign tab's rows (IndexedDB `cegarplay`), after a question, and loads the page afresh (no
  query, no hash): a first visit.

Keyboard: Ctrl+Enter or Cmd+Enter runs from anywhere, also inside an editor. Ctrl+S or Cmd+S does nothing (no browser save dialog: the project is kept in this browser as you edit).

Guided tour (`js/tour.js`): a card in the lower right corner (on a phone, across the bottom) that
takes a new user through a first run, one step at a time, and outlines the part of the page each
step is about. It loads the example **Sum-free sets** (an edited project is first kept as the
automatic snapshot "before the guided tour", with **Undo**), then: the project on Home, the Programs
tab and its fragments, the Loop tab and its script, **Run**, the Output tab and stepping through the
trace, the Statistics tab, **Audit**, the help (the **?** and the shortcuts), and where to go next.
Steps that ask for something (open a tab, run, step, audit) wait until it is done; **Do it for me**
does it. **Back** goes back a step; ✕ ends the tour. It is offered on a first visit: a plain link
(no query except `?nocoi=1`, no hash), no project kept in this browser, and `cegarplay.tour` absent.
It starts from **Home** ("guided tour" in the opening lines), from **Settings** and with `?tour=1`.

The Observatory, Campaign and Refinery tabs have short tours of their own (`TAB_TOURS` in
`js/tour.js`, three or four cards on the tab's parts): they start from the tab's help ("Tour of
this tab") or from **Settings** (Guided tour), not on their own.

Keyboard shortcuts when not typing (`js/keys.js`; none applies in an editor, a text field, a list
or while a dialog or menu is open; a slider and the tab row keep their own arrow keys):

| Key | Does |
|---|---|
| ← / → | the previous / next step: of the trace (Output tab), of the cursor (Observatory, `js/cursor.js`), of the refinements (Refinery: its Previous and Next) |
| Shift+← / → | ten steps back / on (trace and Observatory) |
| Home / End | the first / last step (trace and Observatory) |
| Space | Pause or Resume a run (isolated page only; on a focused button Space presses that button). While a run is paused, the Output tab says so above the trace, and ← / → step through the steps recorded so far |
| 1 … 9 | the tabs of the tab row in its order: Home, Programs, Loop, Instances, then the group tabs Results, Analyse and Learn; a group tab opens the sub-tab last used in it |
| ? | the **Keyboard shortcuts** dialog (also in the footer and in Settings), with the tabs as the digits number them |

The trace's Previous and Next and the Pause button name their keys in their tooltips.

Every control shows a ring in the link colour when it has keyboard focus. Verdicts (the audit
panel, the Fuzz card, the exercise box) and the status lines of Spaces, Snapshots and Compare
variants are polite live regions, so a screen reader announces them. The page has no sideways
scroll from 1400 px down to 400 px wide (the top bar wraps whole groups; tables and diffs scroll
in their own box).

Cross-origin isolation: `coi-serviceworker.js` adds the isolation headers through a service worker
and reloads the page once on the first visit. Without it (or with `?nocoi=1`) everything except
Pause, Stop and threads works.

## Import and export

| Action (Project menu) | Result |
| --- | --- |
| New project | Four small fragments that run as they are, with comments on what goes where. |
| Open file… | Loads a project JSON (`Project.load`). |
| Download | The project JSON. **Download with run history** adds `runs`. |
| Copy share link | A link with the whole project in it (`#p=`, below). |
| Export for clingo | One `.lp` file with the fragments, the runtime and the loop (with the instance and variant picked in the top bar applied): `clingo file.lp --outf=3` prints `Answer: n` lines and a summary. Needs a clingo built with Lua (conda-forge, Ubuntu's `gringo`; not the PyPI package). |

## Example library

`examples/library.json` lists every example (generated; do not edit by hand):

```json
{ "format": "cegarplay-library", "version": 1,
  "groups": [{ "id": "tutorial", "title": "Tutorial", "description": "..." }],
  "examples": [{ "id": "gc-shape4", "title": "...", "group": "shapes", "summary": "one sentence",
                 "shape": "shape4", "tags": ["fast"], "expected": { "solutions": 101 } }] }
```

`shape` is a template key or `custom`; `expected.solutions` (when present) is the solution count
with the example's own settings, and `expected.optimum` (when present) the cost of every solution,
both checked by `test/library.test.mjs` for every example tagged `fast`. A contrib file sets them
with `library.expected` and `library.optimum`.
`has` (when present) counts the project's `instances`, `generators`, `suites` and `views` (and
`readme`); the Library shows them as tags, and the filter matches them (type `view` or `suite`).
`level` (1 first steps, 2 basics, 3 advanced, 4 literature and research) and `after` (the guide
chapter to read first, or null) place every example on a learning path; the Library's **Level**
and **What can I read now?** selects filter by them (`tools/library.mjs LEVELS`; a contrib file
may set `library.level` and `library.after`).

| Group | Ids |
| --- | --- |
| `tutorial` | `starter`, `tutorial-first-run`, `tutorial-weak-relevant` |
| `language` | `lang-basics`, `lang-several-cex`, `lang-optimal`, `lang-two-stage`, `lang-clauses`, `lang-core`, `lang-second-solver`, `lang-legacy`, `lang-raw-lua` |
| `shapes` | `gc-shape1`, `gc-shape2`, `gc-shape3`, `gc-shape4`, `gc-reference` |
| `guide` | `guide-<chapter>-<slug>`: the examples of the design guide (`guide/`), each linked from its page |
| `logic` | `cegis-circuit`, `integer-expressions`, `marco`, `maxsat-ihs`, `maxsat-oll`, `min-dnf`, `qbf-blame-solver`, `qbf-deep`, `qbf-expansion`, `qbf-optimal`, `qbf-three-blocks`, `qbf`, `smallest-mus`, `stable-models`, `strategic-companies`, `maxsat-oll-weighted`, `qbf-caqe`, `bsml-entailment`, `bsml-proofs`, `aspq`, `aspq-deep`, `aspq-minmax-clique` |
| `reasoning` | `abduction-two-checks`, `abduction`, `actual-cause`, `af-preferred`, `af-semi-stable`, `belief-update`, `default-extensions`, `diagnosis`, `minimal-reasons`, `reasons-by-shrinking`, `reasons-by-size`, `sufficient-reason`, `abduction-ihs` |
| `graphs` | `graph-coloring`, `arrowing`, `choosability`, `clique-colouring`, `clique-interdiction`, `colourable-partial`, `triangle-free-lazy` |
| `games` | `nash`, `agenda-safety`, `boolean-game`, `fair-division`, `hedonic-core`, `strong-nash`, `subset-sum-game` |
| `voting` | `kemeny-rankings`, `slater-rankings`, `dodgson-winners`, `young-winners`, `kemeny-control`, `voting-justification`, `voting-justification-ihs`, `voting-justification-values` |
| `judgment` | `ja-kemeny`, `ja-slater`, `ja-leximax`, `ja-msa`, `ja-young`, `ja-dodgson` |
| `planning` | `benders-tardiness`, `conformant-growing`, `conformant-planning`, `knapsack-bounds`, `knapsack-fortification`, `knapsack-interdiction`, `knapsack-optimum`, `robust-facilities` |
| `exercises` | `exercise-sum-free`, `exercise-triangles`, `exercise-ihs-seating`, `exercise-ihs-seating-2`, `exercise-cegis-voting`, `exercise-cegis-voting-2` |
| `puzzles` | `akari`, `binairo`, `fewest-clues`, `futoshiki`, `queens-omission`, `slitherlink`, `sudoku-graded`, `sudoku-hard`, `sudoku-symmetry`, `sudoku-unavoidable`, `sudoku-unique` |

Each example is at `examples/<id>.json` and loads with `?example=<id>`.

Most problems keep their input in [instances](#manual-instances): an instance `example` (tag
`library`, whose count is the entry's `expected`) and two or three more, each with a comment line
and its expected count (a smaller one, one without solutions, a larger one). Every example outside
the guide and the tutorial has three or more instances that make its loop refine several times,
two or more [variants](#manual-variants) (the blocking loop `reference` where it can finish, other
loop shapes, other refinements) and, where random input makes sense, a generator with recipe
instances. `test/coverage-*.test.mjs` runs every variant on every instance with an expected count
(instances tagged `slow`, `hard` or `original` only with `SLOW=1`, those tagged `bench` never), and the audit finishes within
about a minute on every instance not marked `audit: false`. Parametric problems (`graph-coloring`, `min-dnf`,
`clique-interdiction`) use constants-only instances and `settings.instance: ""`, so that the
project as written runs with its own constants. `voting-justification` has thirty instances,
one question each. Some examples also have generators (`qbf`, `af-preferred`, `kemeny-control`, the
graph problems), a campaign suite (`tutorial-weak-relevant`, `qbf`, `voting-justification`) or a
domain view (fragment `view`). Every `fast` example has a recording in `examples/replays/`
(`node tools/make-replays.mjs` after a change of the runtime or an example). `test/assemble-golden.test.mjs`
checks that a few projects (the shapes, `lang-second-solver`, `reasons-by-shrinking`,
`qbf-three-blocks`) still assemble to the same program text (`UPDATE_GOLDEN=1` after a deliberate
change of one of them).

Examples tagged `stops-at-optimum` (`maxsat-ihs`, `maxsat-oll`, `benders-tardiness`, `bsml-entailment`, `bsml-proofs`) end their run
with `stop` once the optimum is proven, so the run is not exhausted and their solution counts are
null; their instances carry `expected.optimum` instead (the optima of clingo's own optimisation),
and the manifest entry `expected: { solutions: null, optimum: 8 }`. `knapsack-optimum` and
`knapsack-bounds` carry both a count and an optimum.

Entries of the group `guide` have three more fields: `page` (the guide page and anchor that link
it), `status` (`baseline`, `sound` or `unsound`) and `baseline` (the id of the blocking run of the
same problem; absent on baselines). They are built by `tools/guide.mjs`; `node
tools/guide-numbers.mjs` measures them into `guide/numbers.json`, which the pages quote.

To add an example: add it in `buildLibrary` in `tools/library.mjs` (hand-written examples) or
`buildExamples` in `tools/make-examples.mjs` (examples built from `reference/declarative-cegar`),
run `node tools/make-examples.mjs`, measure its count with `node tools/run.mjs <id>`, and put the
count in `expected`.

Without editing the tools: put a project file with a top-level `library` block
(`{ "id", "group", "summary", "shape", "tags", "expected" }`, where `group` is a category
(`logic`, `reasoning`, `graphs`, `games`, `voting`, `judgment`, `planning`, `puzzles`), a tag `several-solvers` for a
loop with more than one check, staged searches or raw Lua, and `expected` is the solution count or `null`), with its input in instances, in
`examples/contrib/`; `node tools/make-examples.mjs` adds it to the
library (the block is dropped from `examples/<id>.json`). See `examples/contrib/README.md`.
`node tools/make-chat-package.mjs` writes `dist/chat-package/`, a flat folder (this manual, the
tutorial, every example, a template, the checker below, a guide) for writing examples in a chat
without the repository.

### Voting examples

The library group **Voting** (`voting`) holds eight examples about elections. Each loads with
`?example=<id>`; its readme (Home, **Readme**) has the research question, the loops, measured
times and references.

| Example | Question | Outcome (one solution each) | Default loop |
| --- | --- | --- | --- |
| `kemeny-rankings` | The Kemeny rankings: the rankings with the fewest disagreements with the voters (Kemeny 1959). | a ranking, `place(X,P)` | implicit hitting sets: majority cycles as minimal unsat cores |
| `slater-rankings` | The Slater rankings: the rankings that go against the fewest majority preferences, whatever their margins (Slater 1961). | a ranking, `place(X,P)` | core-guided optimisation (OLL), then every model under the final assumptions |
| `dodgson-winners` | The Dodgson winners: the fewest swaps of neighbours in the ballots that make a candidate a Condorcet winner. | a winner | binary search on the score (P^NP[log]), then one query per candidate |
| `young-winners` | The Young winners: the fewest voters to delete so that a candidate becomes a weak Condorcet winner. | a winner | row generation: an opponent's majority constraint per refinement |
| `kemeny-control` | Can deleting at most `budget` voters make the favourite top a Kemeny ranking? (Sigma-2) | the deleted voters | Shape 4: counterexamples grounded in batches |
| `voting-justification` | Why does a profile have this outcome? A set of axiom instances that forces it. | a justification | Shape 1 over axiom instances; one question per instance |
| `voting-justification-ihs` | The same questions: the smallest justifications, with no fixed number of instances. | a smallest justification | implicit hitting sets: an optimal A over the falsified instances of each counterexample (`profile-free`) |
| `voting-justification-values` | The same as `voting-justification-ihs`, with each profile encoded as a value. | a smallest justification | the IHS loops of `voting-justification-ihs`; A chooses each profile from all profiles the grounder enumerates |

**Input.** The four rule examples share the input format. An instance holds the ballots:
`ballot(V,(A,B,...))` (voter or ballot V ranks A first, B second, ...) and optionally `count(V,N)`
(N voters cast ballot V, as PrefLib's `N: a,b,...`). Ballots of 3 to 12 candidates are read;
longer ones are given as `rank(V,P,X)`. A ballot need not rank every candidate (PrefLib `.soi`):
a voter counts for a pair only when the ballot ranks both. The
fragment `shared` derives `n(X,Y,N)` (N voters prefer X to Y), `edge(X,Y,M)` (a majority prefers
X to Y by margin M) and `w(X,Y,W)` (the weight a ranking pays for going against `edge(X,Y,_)`: the
margin for Kemeny, 1 for Slater). PrefLib files (`.soc`, `.soi`) import in the Instances tab
(**Import file**).

**Instances.** The same thirteen in each of the four: small elections for the audit and the tests
(`example`, `paradox`, `condorcet`, `eleven`), six Formula 1 seasons from PrefLib (dataset 00052:
`f1-1956`, `f1-1964`, `f1-1970`, `f1-1978`, `f1-1993`, `f1-1991`, the larger ones tagged `slow`
and `bench`: run by the suites, never by the tests),
a Latin-square election (`cyclic`), and two generated ones. The generators `election-mallows`
(`v` voters over `m` candidates, each ballot drawn from a Mallows model with dispersion `phi`/1000;
1000 is impartial culture) and `election-latin` (the `m` cyclic shifts of one ranking, each cast by
`lo` to `hi` voters) draw more. Each example has the
suites `loops` (its variants on every instance) and `mallows` (6 to 10 candidates).

**Rankings as outcomes.** `kemeny-rankings` and `slater-rankings` report every optimal ranking,
not just the winners: with all solutions, the solution count is the number of optimal rankings
(ties in the majority relation give several: the 1964 season has one Kemeny winner and 26 Kemeny
rankings). The winners are the candidates in place 1 of some solution. In both, a set of majority
preferences that a ranking goes against is a feedback arc set of the majority graph, and a
ranking's cost is the total weight of that set; a cheapest set has only optimal rankings.
Variants: `plain-cores` (cores as clasp returns them), `disjoint-cores` (Kemeny) or `ihs`
(Slater: the implicit hitting sets of Kemeny with unit weights), `lazy-transitivity` (an order of
every pair, 3-cycles added lazily as clauses from `relevant/1`; Conitzer, Davenport and Kalagnanam
2006) and `reference` (the blocking loop, small instances only).

**Winners as outcomes.** `dodgson-winners` and `young-winners` decide for each candidate whether
it wins (both winner problems are Theta-2-complete). Dodgson's variants are the linear searches
`linear-up` and `linear-down` and the Sigma-2 template `exists-forall`; Young's are `cores`,
`plain-cores`, `all-opponents` (every constraint from the start) and `exists-forall`.

**Justifications.** `voting-justification`, `voting-justification-ihs` and `voting-justification-values`
share their 30 questions, their check and their view. The first asks for exactly `num_axiom_instances` instances; the
second ignores that constant and finds the smallest justifications (expected counts: the number
of smallest ones). Its variants are `mcs` (an optimal check: minimum correction sets), `multi`
(five counterexamples per candidate), `ascending` (sizes 1, 2, ... under an assumption `size(k)`,
no optimisation) and `reference`. The view draws each profile as a block of ballots (one column
per voter, first place on top), the target outcome of P1, the outcomes of a counterexample
(filled letters win), the number of axiom instances its clause names, and one row per axiom
instance of the candidate with its part in each profile it reads (Pareto `¬c`, faithfulness and
unanimity `top`, cancellation `all`, Condorcet `c`, neutrality `a↔b`, positive responsiveness
`a` and `a↑`, reinforcement `+` and `=`). Cells with `attr(X, weight, 0)` have no outline: the
view uses them for headings.

`voting-justification-values` replaces the abstraction of `voting-justification-ihs`: a profile is
a sorted list of ballot numbers (ballots numbered in lexicographic order), chosen per profile
number from every profile of at most `num_voters` voters. The grounder computes the relations the
axioms need (two candidates swapped, a candidate moved up in one ballot, the sum of two profiles)
and the single-profile conditions once; A derives the same `profile/4` atoms, so the solutions are
the same. The domain grows with the candidates and voters (about 200 profiles for 3 candidates and
4 voters, about 2,900 for 4 candidates and 3 voters).

**Running them.** `node tools/run.mjs kemeny-rankings --instance f1-1978 --solutions all`;
`node tools/bench.mjs kemeny-rankings --suite loops --out rows.jsonl` and `node tools/report.mjs
rows.jsonl` compare the variants; `node tools/audit.mjs slater-rankings --instance all --variant ihs`
audits. The [loops from the literature](#manual-loops-from-the-literature) table maps each default
loop to its pattern.

### Judgment aggregation examples

The library group **Judgment aggregation** (`judgment`) holds six examples, one per rule, each
with a different loop as its default. Each loads with `?example=<id>`; its readme has the research
question, the loops, measured times and references. Outcome determination (is there an outcome
that contains given judgments?) is complete for Theta-2, Delta-2 or Sigma-2 (Endriss, de Haan,
Lang and Slavkovik 2020; the summary in Conati, Niskanen and Järvisalo 2024, Proposition 2.1).

| Example | Rule: the outcomes are the consistent complete judgment sets ... | Complexity | Default loop |
| --- | --- | --- | --- |
| `ja-kemeny` | ... with the fewest disagreements with the judges | Theta-2-complete | implicit hitting sets: minimally inconsistent subsets of the majority judgment as minimal unsat cores |
| `ja-slater` | ... that go against the fewest majority judgments (= MCSA) | Theta-2-complete | core-guided optimisation (OLL), then every model under the final assumptions |
| `ja-leximax` | ... lexicographically best by support, most supported judgments first | Delta-2-complete | level by level: one optimal query per margin |
| `ja-msa` | ... whose agreement with the majority is a maximal consistent subset of it (the Condorcet rule of Conati et al.) | Sigma-2-complete | MARCO: MSSes give the outcomes, MUSes listed as a second kind |
| `ja-young` | ... that complete the majority of a largest subprofile whose majority is consistent | Theta-2-complete | row generation: conflicts of a majority learnt from cores |
| `ja-dodgson` | ... that complete the majority of a profile with the fewest changed judgments whose majority is consistent | Theta-2-complete | doubling and binary search over the score (P^NP[log]) |

**Input.** The six share the input format and the fragment `shared`: `issue(X)` for the issues,
the integrity constraint in CNF as `cl(C)`, `pos(C,X)`, `neg(C,X)` (over the issues), and the
profile as `voter(V)`, `yes(V,X)` (judge V accepts X and rejects the issues it does not list) and
optionally `count(V,N)` (N judges hold this judgment set). A formula on the agenda is an issue
whose definition is part of the constraint. `shared` derives `sup(X,N)` (N judges accept X) and
`maj(X,S,M)` (a strict majority judges X to be S, `yes` or `no`, by margin M); the fragment
`outcome` guesses an outcome `in/1` that satisfies the constraint, and `agree/1`. The fragment
`schema` states that every judgment set of the profile is consistent. Young and Dodgson take a
constant `complete` (default 0): with 1 the majority must also be complete (no tie). Solutions are
outcomes, shown as `in/1`; with all solutions the count is the number of outcomes.

**Instances.** The same in each: the running example of Endriss, de Haan, Lang and Slavkovik
(`example`, 11 judges), Example 1 of de Haan and Slavkovik 2019 (`taxonomy`, 17 judges: the outcomes
stated there and by Lang and Slavkovik 2014 are reproduced for every rule), the doctrinal paradox (`doctrinal`), a consistent majority (`consistent`),
a tie (`tie`), the Condorcet paradox and the Voting group's election `example` in the preference
agenda (`paradox`, `election`: there the Kemeny and Slater outcomes are the rankings of
`kemeny-rankings` and `slater-rankings`), two scenarios of the generator `ja-random` (premises,
and conclusions defined as conjunctions or disjunctions of them, judged around a hidden truth),
and, tagged `bench`, the Formula 1 seasons 1964 and 1970 in the preference agenda and three larger
random scenarios. Young and Dodgson add `example-complete` and `doctrinal-complete`. Each example
has the suites `loops` and `random`. `python3 tools/ja-check.py <project.json> --instance all`
counts the outcomes of every rule independently (brute force, and clingo's own optimisation or,
for MSA, a disjunctive encoding with saturation); `python3 tools/make-ja.py` writes the six
project files from one source.

**Running them.** `node tools/run.mjs ja-msa --instance all --solutions all`; `node tools/bench.mjs
ja-young --suite loops --out rows.jsonl` and `node tools/report.mjs rows.jsonl` compare the
variants; `node tools/audit.mjs ja-kemeny --instance all` audits (the loops that refine with
clauses or cores: the Kemeny loops but `maxsat`, the `ihs` variants of Slater and Leximax, MSA's `cores`, and
Young's).

### BSML examples

Two examples in the group **Logic** reason about bilateral state-based modal logic (BSML; Aloni,
Anttila and Yang, *State-based modal logics for free choice*, 2024), after the ASP reasoner
[bsml-sat](https://github.com/rdehaan/bsml-sat). Formulas are terms over the atoms `prop/1`:
`bot`, `ne`, `neg(F)`, `and(F,G)`, `or(F,G)` (tensor disjunction), `gor(F,G)` (global
disjunction), `dia(F)`, `box(F)`, `empty(F)` (emptiness operator) and `plus(F)`, the pragmatic
enrichment [F]+ of a classical formula. An instance gives `premise/1` (none: validity),
`conclusion/1`, and optionally `condition(indisputable)` or `condition(state_based)` (conditions on
the relation in the state) and `lemma/1` (formulas a proof may pass through).

| Example | Question | Loop |
| --- | --- | --- |
| `bsml-entailment` | Is there a model with at most n worlds and a state that supports the premises but not the conclusion? | Shape 2 with `A.solve(optimal)`: A guesses a model, a state and the substates that support the premises; C looks for substates that support the conclusion; `relevant/1` keeps the state, the arrows into the substates chosen for the diamonds (all arrows of a world where a whole successor set is needed) and the atoms where they are evaluated. The first candidate that survives is a smallest countermodel and the loop stops; none: the entailment holds up to n worlds (an exhausted run). Variant `lift` computes the clauses from the ground programs instead: 2 candidates instead of 692 on `dual-prohibition`, but slower elsewhere. |
| `bsml-proofs` | A shortest natural deduction proof in the system for BSML with global disjunction (Definition 4.1), or a countermodel | The countermodel loop first; then one solver that grows the proof by a line per round (`P.ground(line, t)`, external `goal(t)`), with no refinement. The one solution is the answer: a smallest countermodel, or a shortest proof (its cost is its number of lines). Variant `proof-first` swaps the order. Lines are sequents: each records the assumptions it depends on, so the side conditions (no NE in the open assumptions of ¬I, ∨E and ∨Mon; none but the discharged one for ◇Mon and □Mon) are local. `box` is a connective here, with the rule `def_box` (□φ ⟺ ¬◇¬φ) for the paper's definition. |

The twelve instances of `bsml-entailment` are the inferences of the bsml-sat demonstration (free
choice, its cancellation under negation, modal disjunction, detachability) and a few others. The
proof search draws its formulas from a finite universe (subformulas of the premises, conclusion and
lemmas), so a missing lemma can hide a proof; it searches up to 10 lines. Both loops stop at their first answer, so they are tagged `stops-at-optimum`: an instance with an answer carries `expected.optimum` (the countermodel's cost, worlds then arrows and true atoms, or the proof's length), one without a countermodel `expected.solutions: 0`. `python3
tools/make-bsml.py` writes both project files from one source (`--check` compares them);
`python3 tools/bsml-check.py models 3` counts the countermodels of every instance by brute force
(the same numbers as the loop without `stop`), and `python3 tools/bsml-check.py rules` checks every
proof rule on random derivations against all models with two worlds.

Both have a view (Observatory, Domain view): the candidate model as a table, one row per world with
its true atoms, whether it is in the state s and its arrows (a column per world), worlds that s does
not reach faded, and at a refinement the atoms of its clause ringed; in `bsml-proofs`, under it, the
proof line by line (formula, rule, the lines it uses). Formulas are printed with ¬ ◇ □ ∧ ∨ ⩔ NE ⊥
by a small Lua function in the view fragment (`#script (lua)`; a fragment may contain one: the driver
cuts `#end` in the long strings of the program's own Lua block).

### ASP(Q) examples

Three examples in the group **Logic** solve quantified answer set programs (ASP(Q); Amendola, Ricca
and Truszczyński, *Beyond NP: Quantifying over answer sets*, TPLP 2019): ∃P1 ∀P2 … : C, where a
level is a program whose answer sets are computed with the atoms of the outer levels fixed (the
fix_P of the paper: an outer atom is a fact if true, forbidden if false; derived outer atoms too),
and C is a program of constraints. The quantified answer sets are the answer sets of P1 for which
the rest holds, and the examples count them.

| Example | Program | Loop |
| --- | --- | --- |
| `aspq` | Any two-level program ∃P1 ∀P2 : C, given as facts | A candidate is an answer set of P1 (solver A); the check (solver C) looks for an answer set of P2 that violates C. `relevant/1` is written once, for every program: a cone of influence from the violated constraint and the constraints of P2 (a true atom keeps its supporting rules, a false one keeps one false literal per rule for it), and every atom of P2 when P2 has a cycle through negation. Variants: `lift` (no `relevant/1`), `reference`. |
| `aspq-deep` | Any program with alternating levels, ∃ first (constant `depth`) | The solver families and the recursive `refute` of `qbf-deep`, with the cores minimised (`core.minimal`). Variants: `reference`, `search`, `plain-cores`. |
| `aspq-minmax-clique` | Minmax Clique (Ko and Lin 1995), written level by level | For every pick t of one block per row, the picked blocks hold a k-clique: ∀P1 ∃P2 with an empty C, checked through its dual ∃P1 ∀P2 : ⊥. The solutions are the picks without a clique (none: the property holds). A hand-written `relevant/1` (the blocks of the clique) and an optimal check (the clique over the fewest rows). Variants: `first-clique`, `lift`, `reference`. |

An instance of `aspq` and `aspq-deep` is an ASP(Q) program as facts: `rule(R,L)` with level `L` =
1, 2, … or `c` for C, `head(R,A)`, `choice(R)`, `pos(R,A)`, `neg(R,A)` (ground normal rules, choice
rules without bounds and constraints; no disjunction). Its comment holds the same program in the
input format of qasp (`%@exists`, `%@forall`, `%@constraint`). An atom belongs to the first level
that mentions it (`owner/2`), and the fragment `meta` gives the answer sets of the level `level`:
a rule of a later level whose head is an outer atom only checks it.

What differs from a QBF, and where the instances show it:

- **Vacuity.** When a candidate leaves P2 without answer sets, the ∀ holds and the candidate is a
  solution: the empty network of `aspq`'s example, the single solution of `aspq-deep`'s
  `no-repair`, and every solution of `aspq-minmax-clique` (whose C is false).
- **Non-monotonic reading.** A counterexample can depend on an outer atom being false
  (`negative-literal`: `x :- not a`), so the clause has negative literals; and making an outer
  atom true can remove every answer set of P2 (`odd-loop`: `p :- not p, q` with `q :- o`), so the
  clause must name atoms that the violated constraint never reads. The cone alone would miss `o`
  there; the fallback for cycles through negation keeps it.
- **Legal moves depend on the outer levels.** In `aspq-deep` the answer of an inner level is an
  answer set only for some outer values, so its clause names them (`relevant/1` at every level, not
  only the innermost, as in `qbf-deep`), and the atoms of level i that a later level reads must keep
  their values, since the core of level i + 1 is cut down to the atoms of level i − 1
  (`derived-read-later`).

Measured (`tools/run.mjs`, all solutions): on `nine-links` the generic `relevant/1` needs 34
candidates in 0.04 s, `lift` 36 in 1.2 s, `reference` 384. In `aspq-minmax-clique` on
`three-per-block` (729 picks) the fewest-rows check needs 38 candidates, the first clique 67, `lift`
50 (4.5 s) and `reference` 729. The audit declines the `lift` variants (see [Audit](#manual-audit)).

`python3 tools/make-aspq.py` writes the three project files from one source (`--check` compares
them; `--qasp DIR` also writes every instance as a qasp file). `python3 tools/aspq-check.py
instances` counts the quantified answer sets of every instance by brute force (no solver: the
answer sets of a level are the least models of its reducts, guessed on the atoms that occur
negatively or in a choice), `minmax` does the same for the Minmax Clique instances on the graph
itself, and `random N [--depth D] [--loops] [--qasp PATH]` compares random programs with every
variant of the loop and with pyqasp. pyqasp 0.0.1 (github.com/MazzottaG/pyqasp) gives the same
counts on every instance written in its syntax and on random programs in which no atom is the head
of both a choice rule and a normal rule and no inner rule has an outer head (`--plain`); on the
others it differs (`{ a; b }. b :- a.` has 3 answer sets, pyqasp counts 2), while clingo on P2 ∪
fix_P1(M1) agrees with the brute force.

## For agents

### Workflow

1. Start from a library example close to the problem (`examples/<id>.json`), or from `starter`.
2. Write the four fragments: domains and derived rules in `shared`; the candidate guess and
   `#show` in `abstraction`; `glue(T)` for every atom the check reads; in `check`, rules that have
   an answer set exactly when the candidate is wrong, plus `relevant(T)` for the atoms each
   counterexample depends on. Put the problem's input in instances (`example` plus a few small
   ones), not in `shared`.
3. Pick a template (Shape 1 unless rule refinements are needed); set constants small.
4. Run it headless (below) or in the page. Fix validation problems first (they name fragment, line
   and column).
5. Run the same project with the Reference run template. Equal solution counts on small instances
   (with `--solutions all`, both exhausted) are the soundness check. Fewer solutions than the
   reference means `relevant/1` marks too few atoms.
6. Audit the project on small instances (`node tools/audit.mjs <project> --json`). An unsound
   verdict names a lost solution and the atoms it differs on from the candidate; mark one of them
   relevant (or fix the refine part) and audit again.
7. Give every instance its `expected.solutions` and check them all:
   `node tools/run.mjs <project> --instance all --solutions all`.
8. Only then increase the constants or add larger instances (a suite in `suites` measures how the
   run time grows: `node tools/bench.mjs <project> --suite NAME`).

### Headless runner

```sh
node tools/run.mjs <project.json | library id> [-c name=value] [--solutions N|all]
                   [--seconds N] [--trace N] [--instance ID|all] [--variant NAME]
                   [--record FILE] [--record-steps POLICY[:N]] [--json] [--quiet]
```

It uses the same engine, validation and runtime as the page. Output: one `Solution n: atoms` line
per solution, `log:` and clingo lines, then `Outcome: ...; exhausted: ...` and `Solutions: ...;
candidates: ...; counterexamples: ...; clauses: ...; time: ... s`, then `Refinements: N (from
counterexamples ..., from cores ..., blocks ...)` and one line per link. Validation problems are printed
as `fragment:line:col: error: message`. Exit code 0 when the run ends without an error, 1 on a
problem or error, 2 on bad usage. With a time limit above 0, a run that does not stop by itself (a
raw Lua loop without `rt.tick()`) is ended `N + 2` s after the start with `Outcome: limit (the run
did not stop ...)` and exit code 1, like the page's backstop. `--instance ID` runs one instance
(`-c` still wins over its constants); `--instance all` prints one line per instance with its count
and `as expected` or `MISMATCH: expected N`, and exits with 1 on a mismatch. An unknown instance or
variant exits with 2. Example: `node tools/run.mjs tutorial-first-run --quiet`.

### Audit tool

```sh
node tools/audit.mjs <project.json | library id> [--link G] [--limit N] [-c name=value]
                     [--instance ID] [--variant NAME] [--seconds N] [--json]
                     [--symbolic [--no-fewest]] [--space NAME --bound K [--from K0]]
```

Runs the [audit](#manual-audit) headless. Prints the counts and the verdict, with the witness when
it is unsound; `--json` prints the verdict event. Exit code 0 sound, 1 unsound or error, 2 bad
usage (also: nothing to audit), 3 candidate or time limit. `--symbolic` runs the
[symbolic audit](#manual-audit-modes) (`--seconds` is its budget, default 60; `--no-fewest` takes
any witness): exit 3 for `budget`, 4 for `unsupported`. `--space NAME --bound K` checks the space
for k = 1..K (or `--from K0`), one line per k, and stops at the first k that is not sound.

### Python checker

```sh
python3 tools/cegarcheck.py <project.json> [--mode auto|block|clause|clauses|core|expand]
        [--instance ID] [--variant NAME] [-c name=value] [--solutions N|all] [--optimal] [--cex NAME=pred/arity] [--show]
```

Runs a project with Python clingo (`pip install clingo`) where the page's engine is not available.
It copies the runtime's link semantics for one abstraction, one check and one link, in a
solve-check-refine loop (Shape 2); the mode is read from the loop script, and `--mode block` is the
reference run. Raw Lua and scripts with more solvers or links are refused, and so are statements
it does not model (`track`, `def`, `keep`, `flip`/`without`/`above`/`below`, model reads, externals,
an optimal abstraction, a stop after the first accepted candidate, several expanded parts,
accepting without blocking): the error names the statement. `C.core.minimal` and `on partial`
are modelled (the latter is ignored: it prunes, it does not change the solutions). Only solution counts of
exhausted runs compare with the page. `--variant` applies a variant first (without it,
`settings.variant`); `tools/certcheck.py` takes the variant (and instance) from the proof log's
header, so a log of a variant run is checked against that variant.

### Several checks: multicheck.py

```sh
python3 tools/multicheck.py <project.json> [--instance ID] [--variant NAME] [-c name=value] [--limit N] [--json]
```

A brute-force reference for loops with one abstraction and several checks, each linked from the
abstraction (`boolean-game`, `abduction-two-checks`, `minimal-reasons`, `lang-two-stage`, also single
checks): it enumerates every candidate on the interface atoms of all links and asks each check
(`if not C.solve(...)` marks a witness check). It ignores the loop's refinements, so its count is the
ground truth for an exhausted run. Chains, searches of a check and optimisation are refused.

### Driving the page

- The page sets `body[data-ready="true"]` when the engine is ready.
- `window.cegarplay` is the app object: `project` (the loaded project), `collect()` (the project
  with the editors' current text), `setProject(p)`, `control.run()`, `control.state`
  (also `#run-status[data-state]`), `stats.S` (last `S` event).
- Open a project file (Project, Open file), or open `?example=<id>`.

## Troubleshooting

| Symptom | Cause and remedy |
| --- | --- |
| `link G: the glue fragments derive no glue/1 atom` | Wrap the interface atoms as `glue(T)`, or add `legacy` to the link for `cegar.py` files. The glue fragments are solved on their own: they need the domains (include `shared`). |
| `the refinement made no progress: the same candidate came back` | Shapes 2 and 3: the refinement did not change the abstraction. In a refine part, a head without `k` (later steps are silently ignored), or a clause that does not mention the candidate's atoms. |
| Fewer solutions than the Reference run | `relevant/1` marks too few atoms: a clause also removes good candidates. Mark more atoms. See [tutorial-weak-relevant](?example=tutorial-weak-relevant). |
| More candidates than expected in Shape 1 | clasp's default enumeration keeps refinement clauses weakly; try `options "--enum-mode=record"` on `A`. |
| Every candidate is rejected | An empty (or too weak) check has an answer set for every candidate. The check must be unsatisfiable when the candidate is correct. |
| clingo stopped unexpectedly | The engine trapped: in raw Lua, a broken clingo call or an error in a callback (see the hard rules). In a loop script this should not happen; report it with the project. |
| `refinement does not exclude the candidate` | A clause given to `reject` has a literal that is true under the candidate. Build clauses with `G.clause`, `G.block`, `G.core`. |
| `... the candidate is no longer valid (it belongs to an earlier step)` | A candidate `M` was stored and used after its `on candidate` call; the solver has moved on and its values are gone. Store `G(M)`, `M.atoms(p/n)` or a counterexample instead. |
| `D.solve: the assumption maxf(150) is an #external atom fixed to false; ...` | clingo fixes an `#external` atom without a value to false, so the assumption would make the solve unsatisfiable. Declare it `#external maxf(B) : nmax(N), B = 0..N. [free]` to assume it, or set it with `D.set(...)`. See [Growing programs and externals](#manual-growing-programs-and-externals). |
| `A.solve: the assumptions of G are for solver C` | `G(M)` was passed to a solver that is not `G`'s target. Solve the target (`C.solve(assume G(M))`). |
| `unsafe variable 'Y' in bar(Y).` | A variable of the rule occurs in no positive body literal. Add a domain atom such as `num(Y)`. |
| The run ends with outcome `limit` | Time (default 60 s) or candidate limit; raise it in the Loop tab, or set 0. |
| A cost is too small; two `#minimize` statements interfere | clingo sums a `#minimize` over distinct tuples: with `{ C,J : cost(J,C) }` and `{ V,M : est(M,V) }`, the tuples (2,1) of both count once. Add a tag to each statement: `{ C,J,cost : ... }`, `{ V,M,est : ... }` (`benders-tardiness`). |
| `G.block needs a total candidate; ...` (also `G.clause`, `G.above`, `G.below`, `G.lift`) | Inside `on partial`, a clause about the candidate's own values would cut completions that are solutions. Use a core or `G.clause(X)`; see [Checks on partial candidates](#manual-checks-on-partial-candidates). |
| `for: expected a list, got ...` | `for` walks lists only: write `X.atoms(p/n)` for the atoms of a model, `C.core` for a core. |
| `flip: the atom is not in the list` | `E.flip(a)` and `E.without(a)` need an element of `E`. The atoms of a clause (`G.core(C)`, `G.block(M)`) are literals of the solver it refines, not assumptions of `C`; walk `C.core` or `E` itself. |
| Seeds give the same statistics | Tick **Randomized search** (Loop tab, or **randomized** under Run options), or give randomising solver options (`--rand-freq=0.05`, `--sign-def=rnd`). |
| `-t` rejected | Threads need a cross-origin isolated page and the Threads box in the Loop tab. |
