testwright is an agent plugin for testing of every kind, in any language or stack: unit, integration, end-to-end, property, mutation, snapshot, visual, game, data, API, and manual or exploratory testing. It has one skill, `testwright`, and one standard-library script, `scripts/tw.py`. This wiki describes 0.1.0.

It works on two levels. The general method applies anywhere: plan tests by risk, run the suite into one summary, check that the tests could fail, pin legacy code before a refactor. The specific notes are per stack. Version 0.1.0 has notes and `tw.py` support for C#/.NET, Unity, TypeScript/npm, Python and Roblox Luau. Those are the first stacks it knows, not its limit: when it meets a new stack it records what it learned in its LEARNINGS and references.

The script measures, and the skill tells the agent what to do with the numbers.

## Pages

- [Installation](Installation): add the plugin to Claude Code.
- [Getting started](Getting-Started): the first three things to ask for.
- [Commands](Commands): the `tw.py` commands in use, with options and exit codes.
- [Command list](Command-List): every command of `tw.py` 0.5.0 with its options, from the tool's own help.
- [How the plan ranks files](How-The-Plan-Ranks-Files): the risk patterns and scoring.
- [Stacks and runners](Stacks-And-Runners): what `detect` finds and what `run` will start.
- [Recipes](Recipes): worked runs on the repository's own fixtures.
- [FAQ](FAQ)
- [Versions and upgrading](Versions-And-Upgrading)
- [Development](Development): tests, evals and releases.
