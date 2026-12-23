| Version | Date | Notes |
|---|---|---|
| 0.6.0 | 2026-12-22 | [spec](Commands#spec), [badmodel](Commands#badmodel) and [perf --cmd](Commands#perf). [serve](Commands#serve) exits 2 when its port is already in use. [lint](Commands#lint) finds Python objects built with the constructor skipped, so a gate on `lint` can turn red. The skill's rule for a red test now says that the test may be the wrong side. |
| 0.5.0 | 2026-12-22 | [bisect](Commands#bisect) names the commit that broke a test, without a version known to pass. |
| 0.4.0 | 2026-12-22 | [suspect](Commands#suspect) and [shrink](Commands#shrink). `plan` counts past fixes and recent changes, so its order and scores differ from 0.3.0 in a git repository. |
| 0.3.1 | 2026-12-22 | `--help` explains every command; `parse --before` tells a repaired test from a deleted or skipped one; `oldfail --restore` brings your files back after a killed run. |
| 0.3.0 | 2026-12-22 | `invented` finds random numbers returned as measurements; `model --mutants` names the rules that cannot fail. |
| 0.2.0 | 2026-12-12 | Bug hunt mode, `hunt`. |
| 0.1.0 | 2026-11-21 | First release: the `testwright` skill, `tw.py` (detect, parse, run with reruns, slow, changed, lint, plan) and references for dotnet, unity, js, python, luau, quality, legacy and games. |

The versions in between are in the CHANGELOG. To update an installed copy, pull the repository (or copy the new files into your plugin) and restart Claude Code. The [CHANGELOG](https://github.com/m4bwav/testwright/blob/main/CHANGELOG.md) lists every change.
