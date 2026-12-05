# AGENTS.md

Principles for anyone changing this repo. Each one can be changed when you find a better one.

1. One home per fact. Behaviour lives in code, versions in one pin, live state on the box. Text that repeats a fact is generated and CI fails on drift.
2. Hand-written text says why. No numbers, versions or paths.
3. Promises to callers are tested as promises, against the built artifact. The contract of what we promised lives outside this repo and is checked at every release.
4. Encode lessons in structure. A repeated correction becomes a check that refuses, not another sentence.
5. Fix the root cause. A guard is a fix only when the state it guards is legitimate.
6. Prove it works on the real artifact before calling it done. A fix carries one focused test that fails without it.
7. Change the smallest reversible thing, in review too: fix real shortcomings with the smallest change, decline nits and out-of-scope ideas in one line and list them as follow-ups, and cut first if review grew the diff. This fork leads; its upstream is unmaintained and receives nothing from us.
8. The live tree holds only what runs. Retire old versions in one change, once the rollback window is closed.

## Changes and reviews

9. Disagree with evidence (file:line, test, output), never agree just to end a review.
10. A PR title and description say what the user saw and why it changed, not an inventory of edits.

## Hard gates

Not up for interpretation.

- A release needs the owner's approval of the exact image.
- Scan the exact bytes you ship.
- No outward action without consent.
- No secrets in the repo.

## This repo

MCP server and typed client for the bexio API. This fork leads. Its upstream is unmaintained: never push to it or open anything there. Disable push on the upstream remote in your clone.

### Why a tag is a release

A version tag starts the release workflow. It builds and pushes the image to the registry and creates the GitHub release. So tagging is releasing: get the owner's approval of the exact image first, and scan that image, not the source tree. CI alone builds without pushing.

### Tests

The promise is the set of tools and actions we expose and what each does to the caller's data. The suite pins that set against the API spec, and the smoke test starts the built CLI over stdio. The documentation check verifies links, anchors and JSON examples; run it before you open a pull request. The coverage document is generated from the registry. Regenerate it, never edit it by hand.

### Write modes

Unlike the read-only build we run in production, this one keeps write modes. Changing what a mode can do changes a promise. Treat it as one: test it as one and say so in the pull request.

### Dependencies

Runtime dependencies are pinned exactly, so a bump is a deliberate, reviewed change. Do not loosen a pin to make something pass.
