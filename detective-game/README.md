# Detective game

A Claude plugin for playing detective cases. Say "Start a detective case", investigate, accuse and get a score. It is separate from Tilt, the other game in this repository.

This folder holds only the player's side. Cases, clues, solutions and rubrics live in a private server repository and must never be committed here.

- `plugins/detective/` – the plugin: server address and game-master skill
- `../.claude-plugin/marketplace.json` – lets people add this repository as a marketplace; it has to sit at the repository root
- `PHASE0_TEST.md` – how to test on a second account

Status: Phase 0, a connection test with no cases yet.
