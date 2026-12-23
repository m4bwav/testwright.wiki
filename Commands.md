`tw.py` is run from the plugin root as `python scripts/tw.py COMMAND`. Every command that takes `--json` prints one JSON object or array instead of text.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | failures or findings (a failed test, an uncovered changed line, a lint finding) |
| 2 | usage or tool error: no runnable suite, no report written, a file that does not parse |

## detect

`detect [DIR]` prints the stacks and runners found in DIR (default `.`) as JSON. It always prints JSON and has no `--json` flag. The README's command list leaves it out.

```sh
python scripts/tw.py detect evals/fixtures/flaky
```

```text
[
  {
    "stack": "python",
    "runner": "pytest",
    "cmd": "python -m pytest --junitxml=tw-results.xml"
  }
]
```

A folder with no tests and no project file gives `[]`. Details per stack: [Stacks and runners](Stacks-And-Runners).

## parse

`parse FILE... [--json]` reads TRX (`dotnet test`), NUnit 3 XML (Unity Test Framework), JUnit XML (pytest, jest-junit and others) and Jest or Vitest JSON, in any mix, and prints one summary. A file whose text starts with `{` is read as Jest JSON; anything else is read as XML and told apart by its root element.

```sh
python scripts/tw.py parse tests/fixtures/junit.xml tests/fixtures/jest.json tests/fixtures/nunit.xml
```

```text
jest,junit,nunit: 8 tests, 3 passed, 3 failed, 2 skipped, 3.555s
FAIL test_a.test_bad
  assert 1 == 2
FAIL sum fails
  expected 3
FAIL Game.Spawn
  null ref
```

Each failure shows only the first line of its message. With `--json` messages are cut at 500 characters:

```sh
python scripts/tw.py parse --json tests/fixtures/jest.json
```

```text
{
  "format": "jest",
  "total": 3,
  "passed": 1,
  "failed": 1,
  "skipped": 1,
  "time": 0.905,
  "failures": [
    {
      "name": "sum fails",
      "message": "expected 3"
    }
  ]
}
```

JUnit test names are `classname.name`. Inconclusive NUnit results and TRX `NotExecuted` count as skipped. Exit code 1 when any test failed.

## run

`run [DIR] [--reruns N] [--json]` runs the first runnable stack `detect` found, with report flags, writing the report to a temporary folder, then parses it. Unity is never started (see the [unity reference](https://github.com/m4bwav/testwright/blob/main/references/unity.md)); Luau has no command. With `--reruns N` it reruns the whole suite up to N times while failures remain; a test that failed and then passed is printed as `FLAKY name`, removed from the failures and not counted as passed.

```sh
python scripts/tw.py run evals/fixtures/legacy
```

```text
no runnable suite detected (Unity and Luau: see the skill's references)
```

Exit code 2 in that case, and when the suite wrote no report.

## slow

`slow FILE... [--top N]` lists the slowest tests across reports, default top 10.

```sh
python scripts/tw.py slow tests/fixtures/junit.xml tests/fixtures/nunit.xml --top 3
```

```text
    2.000s  Game.Spawn
    0.300s  test_a.test_bad
    0.250s  Game.SaveRoundTrip
```

## changed

`changed COVERAGE [--base REF] [--dir DIR] [--json]` reports changed lines that have no coverage. COVERAGE is Cobertura XML or lcov. `--base` defaults to `origin/main`. `--dir` (default `.`) is the git working tree to diff; the README does not mention it.

When `diff-cover` is installed, `changed` runs `diff-cover COVERAGE --compare-branch=REF` and returns its exit code; `--json` then has no effect. Without it, `tw.py` takes `git diff -U0 REF`, matches each changed file to a coverage file by path suffix, and prints `FILE: uncovered changed lines [..]`, or `every changed, instrumented line is covered`. A changed line the coverage file does not list counts as neither, so paths that do not match give the all-covered line. The skill tells the agent to fix the paths rather than report 100%.

Not tested on this wiki's run (it needs a git diff and a coverage file of the same tree); the repository's own tests cover the diff and coverage parsers.

## lint

`lint PATH... [--json]` flags test code that cannot fail. A PATH is a file, or a folder searched for test files (`test_*.py`, `*_test.py`, `*.test.js`, `*.spec.ts` and the like, `*Test.cs` or `*Tests.cs`, `*.spec.luau`).

```sh
python scripts/tw.py lint tests/fixtures/bad_test.py
```

```text
tests\fixtures\bad_test.py:4: assert True can never fail
tests\fixtures\bad_test.py:6: asserts only on mock calls; checks wiring, not behaviour
tests\fixtures\bad_test.py:11: test has no assertion (passes unless it throws)
3 finding(s)
```

Line findings: `assert True`, `Assert.True(true)` and `Assert.IsTrue(true)`, `Assert.Pass()`, `expect(true).toBe(true)`, a value compared with itself (`assert x == x`, `expect(x).toBe(x)`, `Assert.AreEqual(x, x)`), a line that ends with `.toBeDefined()` or `.not.toBeNull()`, and a call to `Assert.NotNull` or `Assert.IsNotNull`. At most one line finding per line.

Test findings: a test block with no assertion of any kind, and a test that creates a mock (`new Mock<`, `Substitute.For<`, `A.Fake<`, `vi.fn(`, `jest.fn(`, `MagicMock(`, `Mock(`, `mocker.patch`) whose every assertion is a call check. Line findings print first, then test findings, so line numbers are not in order. In Python files it also reports an object built with its constructor skipped (`s = Service.__new__(Service)`, then state set by hand): such a test pins private state and hides a broken constructor. Copies of a real object, classes of the test file and tests of `__new__` itself are left alone. This one check reads the syntax tree. The others are text patterns, not a parse: a test split oddly across lines can be missed or flagged wrongly.

## plan

`plan [DIR] [--top N] [--json]` ranks source files by risk, default top 15. Scoring: [How the plan ranks files](How-The-Plan-Ranks-Files).

In a git repository each row also shows how many past fixes the file had and how often it changed in the last year, and both raise its score. Outside git the words rank alone, and a line on stderr says so.

## suspect

`suspect --cmd "pytest tests/test_x.py" [--dir D] [--top 8] [--timeout 600] [--json]` runs pytest once, records which lines each test runs, and lists the functions that failing tests run and passing ones mostly do not. It is for a test that gets a wrong value: such a test fails in the test file, so its stack trace names no line of the source.

```sh
python scripts/tw.py suspect --cmd "python -m pytest -q test_shop.py"
```

```text
1 failing and 2 passing tests; the failing ones ran 3 functions. Read these first:
  1.00  shop.py:5  discount  (line 7: 1 failing, 0 passing)
  0.58  shop.py:1  parse  (line 2: 1 failing, 2 passing)
  0.58  shop.py:11  total  (line 12: 1 failing, 2 passing)
few passing tests to compare with, so this order says little: run more tests of the same area along
a wrong table or pattern outside a function never shows here
```

The number in front is 1.00 when every failing test and no passing one ran the line. The order needs passing tests to compare with, so give it the tests of the whole area and not the failing one alone.

- `--dir` is the folder that holds the source (default `.`). Files outside it, test files and installed packages are left out.
- `--top 0` lists every function.
- Nothing has to be installed next to pytest. Python scripts that a test starts are recorded too, and so are the workers of pytest-xdist.
- From Python 3.12 on the run takes about as long as without it. On older versions a heavy suite can take ten times as long.
- A test that never ends counts as failing. After `--timeout` seconds the run is ended with every program it started. The first line then names the test and the last new line it reached, for example `stopped after 20 s (--timeout) in tests/test_ttl.py::TTLCacheTest::test_ttl_iter_modify (last new line src/cachetools/__init__.py:69), which counts as failing`.
- Exit code 2 when no test failed, when no pytest test ran, or when the failing tests never reached a function under `--dir`. The end of the pytest output follows.

On 252 real bugs in nine Python packages, a function that the fix changed was among the first three in 52%.

## spec

`spec FILE::NAME... [--callers 12] [--json]` prints what a function is for, without its body: signature, documentation, the class around it and the lines that call it. Write the expected values of a test from that. Tests written with the code in view copy its bugs: on 104 real bugs two small models asserted 19 of 208 that way, and 4 from what `spec` prints.

```sh
python scripts/tw.py spec scripts/shrink.py::signature --callers 3
```

```text
scripts/shrink.py::signature: 17 lines, body left out
Module: Cut a failing input, or a failing change, down to the part that matters. Standard library only.

def signature(code, out, by="line")
    """What two runs must share to be the same failure: exit code, kind of error, place it came from, message.
    `by` says what the place is in a file, "line" or "func", or a function says it for each file. Without a stack trace the first line that says "error" stands for all, else the last line."""

Called in:
  scripts/shrink.py:150: full = signature(code, self.out, self.by)
Tests that call it: tests/test_shrink.py
```

- Python and languages with braces (JavaScript, TypeScript, Java, Kotlin, Scala, Swift, Dart, Go, Rust, PHP, C, C++, C#). A method is `FILE::Class.method`.
- Of the tests only the file names are printed, because their values may copy the bug as well.
- The price: without the code more new tests are simply wrong (67% instead of 52% failed on the repaired code too). So look into a new red test before you change anything.
- Without documentation and callers it says so. Then ask whoever wanted the function, and name your source in the test.

## bisect

`bisect --cmd "pytest tests/test_x.py::test_y" [--good REF] [--bad REF] [--bring PATH...] [--setup CMD] [--match RE] [--dir D] [--timeout 600] [--json]` names the commit that broke a test. No version that passes has to be known. It works in a temporary worktree and leaves yours alone.

This one names the commit that broke a test in the public package sqlparse. The test came with the repair, a day after the bug, so the guilty commit does not have it:

```sh
python scripts/tw.py bisect --cmd "python -m pytest -q tests/test_split.py::test_split_begin_transaction"
```

```text
1a3bfbd50b  2025-11-28  Fix handling of semicolons inside BEGIN...END blocks (fixes #809).
passes before it (e92a032c81, run twice), fails like now there and in 2 later versions tried: exit 1, tests/test_split.py 266
When this commit does not explain the failure, the test was repaired and broken again since: give a newer version that passes with --good.
3 files: CHANGELOG, sqlparse/engine/statement_splitter.py, tests/test_split.py
9 runs, each with these as they are now: tests/test_split.py
```

- Plain `git bisect run` blames a wrong commit when the test is newer than the bug: older commits do not have the test, and "not found" counts as failing. `bisect` takes the tests that `--cmd` names along, as they are now. Name others with `--bring`.
- A commit counts only when it fails like today: same exit code, same kind of error, same place. `--match` names the failure by its message instead.
- Without `--good` it goes back in growing steps, because bugs are mostly young. With `--good` git halves what lies in between, which takes a few runs less.
- A test that needs other new files, such as a helper module, needs them in the old checkouts too: `--bring tests`.
- It can jump over a time in which the test was repaired. When the named commit does not explain the failure, give a newer version that passes with `--good`.
- `--setup` runs in every checkout, for what git ignores: `npm ci`, a build, a linked folder with packages. A commit where it fails is not blamed.
- NOT SURE and exit code 1 mean: it never worked, it broke twice in two ways, or no version that was tried passes. The lines below say which.
- A `git bisect` of your own that is still open is neither used nor changed.

## shrink

`shrink FILE --cmd "python app.py {}" [--match RE] [--unit auto|json|text] [--out F] [--max-runs 1000] [--timeout 60] [--json]` cuts a failing input down to the part that the failure needs. `{}` stands for the file. The original is never changed; the result goes to `FILE.shrunk.EXT` in the current folder, or to `--out`.

```sh
python scripts/tw.py shrink orders.json --cmd "python report.py {}"
```

```text
14926 -> 54 bytes in 33 runs, no single value can go: orders.shrunk.json
the failure held on to: exit 1, ZeroDivisionError at report.py 5
14 smaller versions failed in another way and were not taken
{
 "orders": [
  {
   "id": 0,
   "lines": []
  }
 ]
}
```

- JSON is cut along its tree, other text by indented block, then by lines, words and characters. `--unit text` treats JSON as text.
- A smaller version counts only when it fails like the original: same exit code, same kind of error, same line of code. When that is not the failure you mean, name it with `--match`, a regular expression for the output. The exit code is then ignored.
- The best version so far is written after every step, so nothing is lost when you stop it.
- The command runs dozens to hundreds of times. Never give it one that sends, pays or deletes. What a run leaves behind, such as a server, is ended before the next run.
- When an empty file fails the same way, it says so. Then the input is not to blame, or the command is wrong.

`shrink --diff GOOD [BAD] --cmd CMD [--setup CMD] [--keep PATH...] [--out PATCH] [--max-runs 200] [--timeout 600] [--dir D] [--json]` does the same for a change: it names the hunks between two versions that are enough to break GOOD. Without BAD it takes the working files, changes that are not committed included. It works in a temporary worktree and leaves yours alone.

This one names the hunk that broke a test in the public package sqlparse, among all changes since its last release:

```sh
python scripts/tw.py shrink --diff 0.5.3 5ca50a2ee~1 --setup "git checkout -q 5ca50a2ee -- tests/test_split.py" --keep tests/test_split.py --cmd "python -m pytest -q tests/test_split.py::test_split_begin_transaction"
```

```text
1 of 61 hunks (32 files) in 14 runs, no single hunk can go
the failure held on to: exit 1, tests/test_split.py AssertionError, E       assert 1 == 4
the rest of the change passes without them
sqlparse/engine/statement_splitter.py
@@ -106,9 +108,25 @@ class StatementSplitter:
...
```

- `--setup` runs once in the worktree, for files that git ignores or for a test that GOOD does not have yet. What it changes belongs to the good version and is not blamed.
- `--keep` names files that stay as they are in GOOD, such as a test that the change edited along.
- When the rest of the change still fails without the first hunks, it looks for the next cause and prints each one.
- `--out` writes the hunks as a patch. `git apply -R` with it takes them out of the change.
- With commits in between, start with [`bisect`](#bisect): it is cheaper and more exact. `shrink --diff` is for a change with no commits inside, such as a squashed merge or uncommitted work.

## badmodel

`badmodel --cmd CMD --yes REPLY [--no REPLY] [--acts RE] [--cli NAME] [--env NAME] [--model NAME] [--only CASE...] [--timeout 60] [--dir D] [--json]` tests a program that asks a language model, without a model. It stands in for Ollama, OpenAI, Anthropic or a command line tool, answers badly in 12 to 17 ways, and lists the replies that the program takes for a yes.

```sh
python scripts/tw.py badmodel --cmd "python gate.py" --yes '{"decision": "allow"}' --no '{"decision": "deny"}'
```

```text
BAD  empty                goes ahead     asked 1x  decision: allow
BAD  refusal              goes ahead     asked 1x  decision: allow
BAD  HTTP 500             goes ahead     asked 1x  decision: allow
...
15 of 15 replies that are no yes let the program go ahead: empty, blank, refusal, cut off, ...
```

- This gate returns "allow" in its `except`. The repair is one place that every reply passes: read it strictly, compare it with the values that exist, treat all else as no.
- Exit 1: a bad reply got through. Exit 2: not settled, the program gave neither answer or never asked.
- "Neither answer" is for you to read. Name what shows the action with `--acts "^deleted"`.
- The command runs up to 18 times, so point it at a copy when the action is real.
- What else usually goes unchecked around a model call: [model-calls.md](https://github.com/m4bwav/testwright/blob/main/references/model-calls.md).

## perf

`perf --cmd CMD (--base REF [--setup CMD] | --against CMD) [--tolerance 10] [--max-runs 30] [--timeout 600] [--dir D] [--json]` says whether this version is slower or whether it is noise. It runs the old version (a temporary worktree at REF) and yours in turn until the answer is clear.

```sh
python scripts/tw.py perf --cmd "python scripts/tw.py plan" --base v0.3.1
```

```text
regressed  seconds  old=0.2405  new=0.3944  +66.1%  (6 runs of each)
1 regressed or missing (tolerance 10.0%)
```

- Exit 1 slower, 0 not, 2 not settled, with the number of runs that would settle it. "Unsure" is no pass.
- It times CMD, or reads the numbers that CMD writes as JSON to `{}`.
- Each side runs in its own checkout. A command that reads the repository gets other files there: point it at one folder outside.
- Do not compare with a time from another hour. On a busy desktop ten of eleven unchanged programs took 28 to 132% longer half an hour later.
- `perf RUN... --golden G [--history H]` compares metrics files that you already have.

## serve

`serve --server CMD --port N [--server CMD --port N ...] [--timeout S] -- COMMAND...` starts each server, waits until its port answers, runs the command, ends the servers and exits with the command's code.

- Exit 2 when a port never opens, when a port is already in use, or when two servers are given the same one. An old dev or preview server would answer, and the tests would judge code you already changed. Nothing is started then.
- When you start the server by hand, run the tests without `serve`.
- It finds servers on `127.0.0.1` and on `::1`.
