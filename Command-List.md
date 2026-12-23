<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tw.py` 0.6.1, printed from the tool's own help.

| command | what it does |
|---|---|
| [`detect`](#detect) | stacks and runners found in DIR |
| [`parse`](#parse) | TRX / NUnit / JUnit XML / Jest-Vitest JSON -> one summary; --before compares with an earlier report: new failures, tests gone, tests no longer run; --roots: the folders of the two checkouts, when there are two |
| [`run`](#run) | run the detected suite with report flags, parse, rerun failures |
| [`slow`](#slow) | slowest tests from reports |
| [`changed`](#changed) | changed lines without coverage (diff-cover if installed) |
| [`lint`](#lint) | never-failing or truthy-only asserts, mock-only tests, sleeps, vague names, Python objects built with the constructor skipped |
| [`plan`](#plan) | source files worth testing first: risk words times past fixes and changes |
| [`perf`](#perf) | is it slower? runs CMD in turn in the old version (a worktree at REF) and here, until the noise allows an answer; times CMD, or reads the metrics JSON it writes to {}; exit 1 slower, 0 not, 2 unsure, with the number of runs that would settle it; --setup fetches what git ignores into the worktree, such as installed packages |
| [`oldfail`](#oldfail) | prove a test fails on the old code and passes on the fix, no git stash |
| [`newfail`](#newfail) | run a check (lint, validator, test run) at REF and on the working files, or compare two saved outputs; report only the findings the edit added |
| [`model`](#model) | walk every state of a guard/effect table: deadlocks, actions that never fire, the shortest path to each broken rule, a Mermaid state chart; --mutants drops each guard part and effect and names rules no drop breaks |
| [`crap`](#crap) | Python functions by CRAP = CC^2\*(1-cov)^3 + CC (CC only without coverage) |
| [`dupes`](#dupes) | near-duplicate Python functions by structural Jaccard |
| [`pairwise`](#pairwise) | all-pairs case table with if/forbid constraints and a coverage check |
| [`polluter`](#polluter) | which test leaves PATH behind (one by one), or which earlier test makes TEST fail (halving, about log2(n) runs); exit 1 found, 0 clean, 2 alone |
| [`stress`](#stress) | run a fast solution against a trusted slow one on generated inputs, smallest sizes first; checkers tokens, exact, lines, icase, unordered, real:EPS; exit 1 with the first counterexample, 0 all agree |
| [`shrink`](#shrink) | the smallest version of a failing input, or the hunks between two versions that are enough to break GOOD, that still fail the same way (\[--match RE\]); runs the command up to 1,000 times, 200 for a change (\[--max-runs N\]) |
| [`bisect`](#bisect) | \[--match RE\] \[--dir D\] \[--timeout 600\] \[--json\] the commit that broke a test, without a version known to pass: a temporary worktree goes back in time, and the tests that --cmd or --bring names come along as they are now; --setup runs in each checkout (installed packages); exit 1 when it is not sure |
| [`suspect`](#suspect) | the functions that failing pytest tests run and passing ones mostly do not; a test that has not ended after --timeout seconds is ended and has failed |
| [`weight`](#weight) | lines git tracks in tests, test support and implementation, and with --base the net test lines a change adds; advisory flags, exit 0 |
| [`spec`](#spec) | what a function is for, without its body: signature, documentation, class, callers; write tests from this, because tests written from the body copy its bugs |
| [`badmodel`](#badmodel) | stand in for the language model CMD asks (Ollama, OpenAI, Anthropic, or a program such as claude with --cli), answer badly 12 to 17 ways, and list the replies that it takes for a yes; exit 1 when any, 2 when its output is neither yes nor no |
| [`invented`](#invented) | random numbers returned as measurements (a stubbed latency, accuracy or coverage) in JavaScript, TypeScript and Python; exit 1 when any |
| [`hunt`](#hunt) | bug-hunt strategy ledger: picks strategies by what found bugs in this product before (Thompson sampling), records runs, bugs and lessons |
| [`serve`](#serve) | start servers (exit 2 if a port is already in use), wait for their ports, run COMMAND, kill the server process trees, exit with COMMAND's code (2 if a port never opens) |

## Options for every command

```text
usage: tw.py [-h]
             {detect,parse,run,slow,changed,lint,plan,perf,oldfail,newfail,model,crap,dupes,pairwise,polluter,stress,shrink,bisect,suspect,weight,spec,badmodel,invented,hunt,serve} ...

testwright CLI (standard library only).

Commands:
  detect [DIR]                  stacks and runners found in DIR
  parse FILE... [--before F... [--roots OLD NEW]] [--json]
                                TRX / NUnit / JUnit XML / Jest-Vitest JSON -> one summary; --before compares with
                                an earlier report: new failures, tests gone, tests no longer run;
                                --roots: the folders of the two checkouts, when there are two
  run [DIR] [--reruns N]        run the detected suite with report flags, parse, rerun failures
  slow FILE... [--top N]        slowest tests from reports
  changed COVERAGE [--base REF]
                                changed lines without coverage (diff-cover if installed)
  lint PATH...                  never-failing or truthy-only asserts, mock-only tests, sleeps, vague names,
                                Python objects built with the constructor skipped
  plan [DIR]                    source files worth testing first: risk words times past fixes and changes
  perf --cmd CMD (--base REF [--setup CMD] | --against CMD) [--tolerance 10] [--max-runs 30] [--timeout 600]
                                is it slower? runs CMD in turn in the old version (a worktree at REF) and here, until
                                the noise allows an answer; times CMD, or reads the metrics JSON it writes to {};
                                exit 1 slower, 0 not, 2 unsure, with the number of runs that would settle it;
                                --setup fetches what git ignores into the worktree, such as installed packages
  perf RUN... --golden G [--history H] [--tolerance PCT] [--bless]
                                compare the metrics JSON of one or more runs to a golden, append to a history file
  oldfail FILE... --cmd CMD [--base REF]
                                prove a test fails on the old code and passes on the fix, no git stash
  oldfail --restore [--dir D]   put the files back after an oldfail that was killed halfway
  model TABLE [--mermaid OUT] [--mutants] [--max-states N] [--json]
                                walk every state of a guard/effect table: deadlocks, actions that never
                                fire, the shortest path to each broken rule, a Mermaid state chart;
                                --mutants drops each guard part and effect and names rules no drop breaks
  crap [PATHS] [--coverage FILE] [--threshold 30] [--top N] [--json]
                                Python functions by CRAP = CC^2*(1-cov)^3 + CC (CC only without coverage)
  pairwise MODEL.json|- [--seed N] [--json]
                                all-pairs case table with if/forbid constraints and a coverage check
  dupes [PATHS] [--threshold 0.82] [--min-lines 4] [--json]
                                near-duplicate Python functions by structural Jaccard
  serve --server CMD --port N [--server CMD --port N ...] [--timeout S] -- COMMAND...
                                start servers (exit 2 if a port is already in use), wait for
                                their ports, run COMMAND, kill the server
                                process trees, exit with COMMAND's code (2 if a port never opens)
  newfail --cmd CMD [--base REF] [--match RE] | newfail --before F --after F
                                run a check (lint, validator, test run) at REF and on the working files,
                                or compare two saved outputs; report only the findings the edit added
  polluter TESTS... --cmd "pytest {}" (--exists PATH | --victim TEST) [--json]
                                which test leaves PATH behind (one by one), or which earlier test makes
                                TEST fail (halving, about log2(n) runs); exit 1 found, 0 clean, 2 alone
  stress --gen "GEN {seed} {size}" --a FAST --b SLOW [--seeds N] [--sizes LO:HI] [--check C]
                                run a fast solution against a trusted slow one on generated inputs,
                                smallest sizes first; checkers tokens, exact, lines, icase, unordered,
                                real:EPS; exit 1 with the first counterexample, 0 all agree
  shrink FILE --cmd "python app.py {}" | shrink --diff GOOD [BAD] --cmd CMD [--setup CMD] [--keep PATH...]
                                the smallest version of a failing input, or the hunks between two versions
                                that are enough to break GOOD, that still fail the same way ([--match RE]);
                                runs the command up to 1,000 times, 200 for a change ([--max-runs N])
  bisect --cmd "pytest tests/test_x.py::test_y" [--good REF] [--bad REF] [--bring PATH...] [--setup CMD]
         [--match RE] [--dir D] [--timeout 600] [--json]
                                the commit that broke a test, without a version known to pass: a temporary worktree
                                goes back in time, and the tests that --cmd or --bring names come along as they are
                                now; --setup runs in each checkout (installed packages); exit 1 when it is not sure
  suspect --cmd "pytest tests/test_x.py" [--dir D] [--top 8] [--timeout 600] [--json]
                                the functions that failing pytest tests run and passing ones mostly do not;
                                a test that has not ended after --timeout seconds is ended and has failed
  weight [DIR] [--base REF] [--cap 400] [--share 50] [--top N] [--json]
                                lines git tracks in tests, test support and implementation, and with
                                --base the net test lines a change adds; advisory flags, exit 0
  spec FILE::NAME... [--callers 12] [--json]
                                what a function is for, without its body: signature, documentation, class, callers;
                                write tests from this, because tests written from the body copy its bugs
  badmodel --cmd CMD --yes REPLY [--no REPLY] [--acts RE] [--cli NAME] [--env NAME] [--only CASE...] [--json]
                                stand in for the language model CMD asks (Ollama, OpenAI, Anthropic, or a program
                                such as claude with --cli), answer badly 12 to 17 ways, and list the replies that
                                it takes for a yes; exit 1 when any, 2 when its output is neither yes nor no
  invented PATH... [--all] [--mixed] [--json]
                                random numbers returned as measurements (a stubbed latency, accuracy or
                                coverage) in JavaScript, TypeScript and Python; exit 1 when any
  hunt init|pick|record|variant|report|catalog [--ledger F]
                                bug-hunt strategy ledger: picks strategies by what found bugs in this
                                product before (Thompson sampling), records runs, bugs and lessons
Exit codes: 0 ok, 1 failures/findings, 2 usage or tool error, or no answer possible.

positional arguments:
  {detect,parse,run,slow,changed,lint,plan,perf,oldfail,newfail,model,crap,dupes,pairwise,polluter,stress,shrink,bisect,suspect,weight,spec,badmodel,invented,hunt,serve}

options:
  -h, --help            show this help message and exit
```

## detect

Stacks and runners found in DIR

<details><summary>Usage and options</summary>

```text
usage: tw.py detect [-h] [dir]

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
```

</details>

## parse

TRX / NUnit / JUnit XML / Jest-Vitest JSON -> one summary; --before compares with an earlier report: new failures, tests gone, tests no longer run; --roots: the folders of the two checkouts, when there are two

<details><summary>Usage and options</summary>

```text
usage: tw.py parse [-h] [--json] [--before BEFORE [BEFORE ...]] [--roots OLD NEW]
                   files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --json
  --before BEFORE [BEFORE ...]
  --roots OLD NEW
```

</details>

## run

Run the detected suite with report flags, parse, rerun failures

<details><summary>Usage and options</summary>

```text
usage: tw.py run [-h] [--reruns RERUNS] [--json] [dir]

positional arguments:
  dir

options:
  -h, --help       show this help message and exit
  --reruns RERUNS
  --json
```

</details>

## slow

Slowest tests from reports

<details><summary>Usage and options</summary>

```text
usage: tw.py slow [-h] [--top TOP] files [files ...]

positional arguments:
  files

options:
  -h, --help  show this help message and exit
  --top TOP
```

</details>

## changed

Changed lines without coverage (diff-cover if installed)

<details><summary>Usage and options</summary>

```text
usage: tw.py changed [-h] [--base BASE] [--dir DIR] [--json] coverage

positional arguments:
  coverage

options:
  -h, --help   show this help message and exit
  --base BASE
  --dir DIR
  --json
```

</details>

## lint

Never-failing or truthy-only asserts, mock-only tests, sleeps, vague names, Python objects built with the constructor skipped

<details><summary>Usage and options</summary>

```text
usage: tw.py lint [-h] [--json] paths [paths ...]

positional arguments:
  paths

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## plan

Source files worth testing first: risk words times past fixes and changes

<details><summary>Usage and options</summary>

```text
usage: tw.py plan [-h] [--top TOP] [--json] [dir]

positional arguments:
  dir

options:
  -h, --help  show this help message and exit
  --top TOP
  --json
```

</details>

## perf

Is it slower? runs CMD in turn in the old version (a worktree at REF) and here, until the noise allows an answer; times CMD, or reads the metrics JSON it writes to {}; exit 1 slower, 0 not, 2 unsure, with the number of runs that would settle it; --setup fetches what git ignores into the worktree, such as installed packages

<details><summary>Usage and options</summary>

```text
usage: tw.py perf [-h] [--golden GOLDEN] [--cmd TEST_CMD] [--base BASE] [--against AGAINST]
                  [--setup SETUP] [--dir DIR] [--max-runs MAX_RUNS] [--timeout TIMEOUT]
                  [--history HISTORY] [--tolerance TOLERANCE] [--bless] [--json]
                  [run ...]

positional arguments:
  run

options:
  -h, --help            show this help message and exit
  --golden GOLDEN
  --cmd TEST_CMD
  --base BASE
  --against AGAINST
  --setup SETUP
  --dir DIR
  --max-runs MAX_RUNS
  --timeout TIMEOUT
  --history HISTORY
  --tolerance TOLERANCE
  --bless
  --json
```

</details>

## oldfail

Prove a test fails on the old code and passes on the fix, no git stash

<details><summary>Usage and options</summary>

```text
usage: tw.py oldfail [-h] [--cmd TEST_CMD] [--base BASE] [--dir DIR] [--json] [--restore]
                     [files ...]

positional arguments:
  files

options:
  -h, --help      show this help message and exit
  --cmd TEST_CMD
  --base BASE
  --dir DIR
  --json
  --restore
```

</details>

## newfail

Run a check (lint, validator, test run) at REF and on the working files, or compare two saved outputs; report only the findings the edit added

<details><summary>Usage and options</summary>

```text
usage: tw.py newfail [-h] [--cmd TEST_CMD] [--base BASE] [--dir DIR] [--match MATCH]
                     [--before BEFORE] [--after AFTER] [--json]

options:
  -h, --help       show this help message and exit
  --cmd TEST_CMD
  --base BASE
  --dir DIR
  --match MATCH
  --before BEFORE
  --after AFTER
  --json
```

</details>

## model

Walk every state of a guard/effect table: deadlocks, actions that never fire, the shortest path to each broken rule, a Mermaid state chart; --mutants drops each guard part and effect and names rules no drop breaks

<details><summary>Usage and options</summary>

```text
usage: tw.py model [-h] [--mermaid MERMAID] [--mutants] [--max-states MAX_STATES] [--json] table

positional arguments:
  table

options:
  -h, --help            show this help message and exit
  --mermaid MERMAID
  --mutants
  --max-states MAX_STATES
  --json
```

</details>

## crap

Python functions by CRAP = CC^2\*(1-cov)^3 + CC (CC only without coverage)

<details><summary>Usage and options</summary>

```text
usage: tw.py crap [-h] [--coverage COVERAGE] [--threshold THRESHOLD] [--top TOP] [--json]
                  [paths ...]

positional arguments:
  paths

options:
  -h, --help            show this help message and exit
  --coverage COVERAGE
  --threshold THRESHOLD
  --top TOP
  --json
```

</details>

## dupes

Near-duplicate Python functions by structural Jaccard

<details><summary>Usage and options</summary>

```text
usage: tw.py dupes [-h] [--threshold THRESHOLD] [--min-lines MIN_LINES] [--json] [paths ...]

positional arguments:
  paths

options:
  -h, --help            show this help message and exit
  --threshold THRESHOLD
  --min-lines MIN_LINES
  --json
```

</details>

## pairwise

All-pairs case table with if/forbid constraints and a coverage check

<details><summary>Usage and options</summary>

```text
usage: tw.py pairwise [-h] [--seed SEED] [--json] model

positional arguments:
  model

options:
  -h, --help   show this help message and exit
  --seed SEED
  --json
```

</details>

## polluter

Which test leaves PATH behind (one by one), or which earlier test makes TEST fail (halving, about log2(n) runs); exit 1 found, 0 clean, 2 alone

<details><summary>Usage and options</summary>

```text
usage: tw.py polluter [-h] --cmd TEST_CMD [--exists EXISTS] [--victim VICTIM] [--dir DIR] [--json]
                      tests [tests ...]

positional arguments:
  tests

options:
  -h, --help       show this help message and exit
  --cmd TEST_CMD
  --exists EXISTS
  --victim VICTIM
  --dir DIR
  --json
```

</details>

## stress

Run a fast solution against a trusted slow one on generated inputs, smallest sizes first; checkers tokens, exact, lines, icase, unordered, real:EPS; exit 1 with the first counterexample, 0 all agree

<details><summary>Usage and options</summary>

```text
usage: tw.py stress [-h] [--gen GEN] [--a A_CMD] [--b B_CMD] [--seeds SEEDS] [--sizes SIZES]
                    [--check CHECK] [--timeout TIMEOUT] [--save SAVE] [--json]

options:
  -h, --help         show this help message and exit
  --gen GEN
  --a A_CMD
  --b B_CMD
  --seeds SEEDS
  --sizes SIZES
  --check CHECK
  --timeout TIMEOUT
  --save SAVE
  --json
```

</details>

## shrink

The smallest version of a failing input, or the hunks between two versions that are enough to break GOOD, that still fail the same way (\[--match RE\]); runs the command up to 1,000 times, 200 for a change (\[--max-runs N\])

<details><summary>Usage and options</summary>

```text
usage: tw.py shrink [-h] --cmd TEST_CMD [--diff REF [REF ...]] [--match MATCH] [--out OUT]
                    [--unit {auto,json,text}] [--setup SETUP] [--keep KEEP [KEEP ...]]
                    [--max-runs MAX_RUNS] [--timeout TIMEOUT] [--dir DIR] [--json]
                    [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --cmd TEST_CMD
  --diff REF [REF ...]
  --match MATCH
  --out OUT
  --unit {auto,json,text}
  --setup SETUP
  --keep KEEP [KEEP ...]
  --max-runs MAX_RUNS
  --timeout TIMEOUT
  --dir DIR
  --json
```

</details>

## bisect

\[--match RE\] \[--dir D\] \[--timeout 600\] \[--json\] the commit that broke a test, without a version known to pass: a temporary worktree goes back in time, and the tests that --cmd or --bring names come along as they are now; --setup runs in each checkout (installed packages); exit 1 when it is not sure

<details><summary>Usage and options</summary>

```text
usage: tw.py bisect [-h] --cmd TEST_CMD [--good GOOD] [--bad BAD] [--bring BRING [BRING ...]]
                    [--setup SETUP] [--match MATCH] [--dir DIR] [--timeout TIMEOUT] [--json]

options:
  -h, --help            show this help message and exit
  --cmd TEST_CMD
  --good GOOD
  --bad BAD
  --bring BRING [BRING ...]
  --setup SETUP
  --match MATCH
  --dir DIR
  --timeout TIMEOUT
  --json
```

</details>

## suspect

The functions that failing pytest tests run and passing ones mostly do not; a test that has not ended after --timeout seconds is ended and has failed

<details><summary>Usage and options</summary>

```text
usage: tw.py suspect [-h] --cmd TEST_CMD [--dir DIR] [--top TOP] [--timeout TIMEOUT] [--json]

options:
  -h, --help         show this help message and exit
  --cmd TEST_CMD
  --dir DIR
  --top TOP
  --timeout TIMEOUT
  --json
```

</details>

## weight

Lines git tracks in tests, test support and implementation, and with --base the net test lines a change adds; advisory flags, exit 0

<details><summary>Usage and options</summary>

```text
usage: tw.py weight [-h] [--base BASE] [--cap CAP] [--share SHARE] [--top TOP] [--json] [dir]

positional arguments:
  dir

options:
  -h, --help     show this help message and exit
  --base BASE
  --cap CAP
  --share SHARE
  --top TOP
  --json
```

</details>

## spec

What a function is for, without its body: signature, documentation, class, callers; write tests from this, because tests written from the body copy its bugs

<details><summary>Usage and options</summary>

```text
usage: tw.py spec [-h] [--callers CALLERS] [--json] FILE::NAME [FILE::NAME ...]

positional arguments:
  FILE::NAME

options:
  -h, --help         show this help message and exit
  --callers CALLERS
  --json
```

</details>

## badmodel

Stand in for the language model CMD asks (Ollama, OpenAI, Anthropic, or a program such as claude with --cli), answer badly 12 to 17 ways, and list the replies that it takes for a yes; exit 1 when any, 2 when its output is neither yes nor no

<details><summary>Usage and options</summary>

```text
usage: tw.py badmodel [-h] --cmd TEST_CMD --yes YES [--no NO] [--acts ACTS] [--env ENV]
                      [--cli CLI] [--model MODEL] [--only ONLY [ONLY ...]] [--dir DIR]
                      [--timeout TIMEOUT] [--json]

options:
  -h, --help            show this help message and exit
  --cmd TEST_CMD
  --yes YES
  --no NO
  --acts ACTS
  --env ENV
  --cli CLI
  --model MODEL
  --only ONLY [ONLY ...]
  --dir DIR
  --timeout TIMEOUT
  --json
```

</details>

## invented

Random numbers returned as measurements (a stubbed latency, accuracy or coverage) in JavaScript, TypeScript and Python; exit 1 when any

<details><summary>Usage and options</summary>

```text
usage: tw.py invented [-h] [--all] [--mixed] [--json] paths [paths ...]

positional arguments:
  paths

options:
  -h, --help  show this help message and exit
  --all
  --mixed
  --json
```

</details>

## hunt

Bug-hunt strategy ledger: picks strategies by what found bugs in this product before (Thompson sampling), records runs, bugs and lessons

<details><summary>Usage and options</summary>

```text
usage: tw.py hunt [-h] [--ledger LEDGER] [--kind KIND] [-n N] [--seed SEED] [--minutes MINUTES]
                  [--bugs BUGS] [--dupes DUPES] [--false FALSE_] [--title TITLE] [--lesson LESSON]
                  [--parent PARENT] [--how HOW] [--json]
                  {init,pick,record,variant,report,catalog} [name]

positional arguments:
  {init,pick,record,variant,report,catalog}
  name

options:
  -h, --help            show this help message and exit
  --ledger LEDGER
  --kind KIND
  -n N
  --seed SEED
  --minutes MINUTES
  --bugs BUGS
  --dupes DUPES
  --false FALSE_
  --title TITLE
  --lesson LESSON
  --parent PARENT
  --how HOW
  --json
```

</details>

## serve

Start servers (exit 2 if a port is already in use), wait for their ports, run COMMAND, kill the server process trees, exit with COMMAND's code (2 if a port never opens)

<details><summary>Usage and options</summary>

```text
usage: tw.py serve [-h] [--server SERVER] [--port PORT] [--timeout TIMEOUT] ...

positional arguments:
  command

options:
  -h, --help         show this help message and exit
  --server SERVER
  --port PORT
  --timeout TIMEOUT
```

</details>
