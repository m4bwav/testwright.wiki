`tw.py plan` reads every `.cs`, `.ts`, `.tsx`, `.js`, `.mjs`, `.py`, `.luau` and `.lua` file under the folder. It skips `.git`, `node_modules`, `bin`, `obj`, `Library`, `Temp`, `.venv`, `venv`, `__pycache__`, `dist`, `build`, `Packages`, `Logs`, `UserSettings` and any folder starting with a dot, and stops after 20,000 files.

## Which files count as tests

A file is a test when its name matches the test-file pattern [lint](Commands#lint) uses, or when its folder path contains `test` anywhere (case-insensitive). Test files are not ranked, so a source file under a folder such as `contests/` is never ranked either.

## The patterns

Each pattern is counted case-insensitively in the file's text, capped at 5 matches, and multiplied by its weight:

| Risk label | Weight | Matches words such as |
|---|---|---|
| money or economy | 5 | price, payment, money, currency, gold, coin, purchase, refund, balance, wallet, invoice |
| saves and persistence | 5 | save, load, serialize, deserialize, PlayerPrefs, DataStore, persist, migration |
| data loss | 4 | delete, remove, drop, truncate, overwrite, rmtree, unlink |
| security | 4 | auth, password, token, permission, secret |
| randomness (seed it to test) | 2 | random, seed, `Random.`, `Math.random` |
| concurrency | 2 | async, await, `Task<`, Coroutine, thread, lock |
| public surface | 1 | a line that starts with `public` or `export` |

A file that matches nothing is not listed, unless git shows that it needed a fix before.

## Untested files score double

A file is marked `tested` when its name without extension appears inside the joined names of the test files (`payment` inside `test_payment`). Otherwise it is `NO TEST` and its score is doubled. The match is a substring, so a short name such as `io` is marked tested by an unrelated `test_ratio`.

## Past fixes and changes

In a git repository the score is then multiplied by `1 + recent fixes + changes in the last year / 5`. A file that needed fixes tends to need them again, and so does one that changes often.

- A fix is a commit whose subject has a word such as fix, bug, crash, regression, broken, incorrect or wrong, and none such as typo, docs, test, lint, CI or format. A commit that touches more than 15 source files is a sweep and does not count.
- A fix counts 1 when it is as new as the newest commit, half after a year, a quarter after two. Commits older than six years are not read.
- Time runs back from the newest commit and not from today, so a repository at rest still ranks its files.
- With `--json` each row has `fixes` and `changes_year`.

Over 12 public repositories, at dates in the past, the first ten files took 49% of the fixes that came in the year after; ranked by words alone it was 32%.

## Example

```sh
python scripts/tw.py plan evals/fixtures/shop --top 5
```

```text
  60  NO TEST  payment.py  (money or economy, 0 past fixes, 1 changes in a year)
  36  NO TEST  models.py  (money or economy, 0 past fixes, 1 changes in a year)
  36  NO TEST  save.py  (saves and persistence, 0 past fixes, 1 changes in a year)
```

The score ranks files; it is not a coverage target. The skill reads the top ten and skips getters, framework glue and generated code.
