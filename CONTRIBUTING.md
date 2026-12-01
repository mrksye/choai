# Contributing to choai

Thank you for wanting to make choai better. This page exists so that the time
you put in lands somewhere, rather than in a pull request that cannot be taken.

## Open an issue first

Before writing code, open an issue describing what you want to change and why.
One issue per change: a bug, a feature, a translation — each on its own.

This is not a formality. choai holds a few design rules firmly (below), and
some ideas that look natural from the outside collide with them. An issue is
where that is found out in a paragraph rather than after a week of work. Wait
for a reply on the issue before starting; if the answer is yes, the issue is
also where the shape of the change gets agreed.

An issue on its own is a complete contribution. You do not have to write the
code: if the change fits, the maintainer may simply implement it, and a clear
description of what you need and why is often the most useful thing you can
send. Say in the issue whether you would like to implement it yourself.

Small fixes — a typo, a broken link, a wrong word in a translation — can go
straight to a pull request.

## One pull request per issue

A pull request does one thing and names the issue it closes. Several
improvements bundled into one pull request cannot be reviewed as one, and
cannot be taken in part without unpicking them. If your work grew into several
changes, open several issues and several pull requests.

Do not include changes the issue did not ask for: build tooling, deployment
workflows, development environments, formatting of untouched code.

## No binaries

Do not commit `apps/web/public/hledger.wasm` or `src/core/hledger/ghc-jsffi.mjs`
rebuilt on your machine, or any other compiled artifact. A binary cannot be
reviewed, and the one browsers download has to be built from source the
maintainer can see. If your change needs the engine rebuilt — a change under
`wasm/` — send the source change, and the maintainer rebuilds and commits the
engine.

## The rules a change is held to

The full statement is in [`CLAUDE.md`](CLAUDE.md); these are the ones most
often run into.

- **Nothing hledger does not have is added.** The books must mean the same to
  `hledger -f main.journal` as they do in choai, long after choai is gone. No
  files, entries or state that exist only when this app reads the journal.
- **The text is what is true.** Every write is offered to hledger first and
  kept only if it reads. New ways of writing to the books are a design
  decision, held by `apps/web/tests/boundary.test.ts`.
- **Upstream must stay followable.** hledger's own source is not patched.
- **Japan-specific work lives in `apps/web/src/editions/jp/`**, under the
  rules in [`apps/web/src/edition/README.md`](apps/web/src/edition/README.md).
  Core does not know any edition exists.
- **Vite and Bun only.** No npm, pnpm or yarn in scripts or documentation.

## Before sending

From `apps/web`:

```sh
bunx tsc -b      # the typecheck; there is no linter
bun run test     # the pure functions
bun run e2e      # if the change touches what window.choai answers or writes
```

## License

choai is GPL-3.0-or-later. By contributing you agree that your contribution is
published under the same licence.
