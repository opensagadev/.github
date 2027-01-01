# Contributing to opensaga

The opensaga repos are matching decompilations of games and the tools for them. This page has what holds in every repo.
A repo with rules of its own has its own `CONTRIBUTING.md`, which then replaces this one.

## Before the first change

Read the "Contributing" section of the repo's README and the pages it links in `docs/`. They say how to set the repo up
and which rules its source follows. The rules also apply to AI agents.

## Never commit

- Game files of any kind: the original program, its DLLs or data, or parts of them.
- Disassembly or decompiler dumps, or a Ghidra project.
- Anything from leaked or confidential sources.

Everyone brings their own copy of a game and puts it in `res/orig/`, which Git ignores.

## A pull request in a decompilation

1. Set the repo up as its README says, with its Git hooks, and commit through them, without `--no-verify`.
2. Run the repo's check before the commit. In the Visual C++ decompilations that is `make proof`, in saga the
   pre-commit hook and the matching report. It formats, compares with the original, and brings `matching.json` and the
   numbers in the README up to date.
3. A function that matched must still match. A function that is close but not exact is welcome: it is recorded as
   such, and someone can finish it.
4. Keep a pull request to one file or one subject. It is merged as one commit, so its title is the commit's subject.
5. The required checks must be green. They compile the source and compare it with what is recorded of the original,
   without the game. A comment on the pull request lists the functions it gains and loses.

## The shared tools

What every game uses is in [decomp-tools](https://github.com/opensagadev/decomp-tools). A change that only one game
needs belongs in that game's repo.
