# Contributing

Default guide for the public repositories under
[CSalcedoDataBI](https://github.com/CSalcedoDataBI). **If a repository has its own
`CONTRIBUTING.md`, that one wins** — it usually carries the concrete commands for
checking a change, which this guide cannot know.

## Before writing code

**Open an issue first for anything beyond a typo.** Not bureaucracy: it is
cheaper for both of us to disagree about scope in three sentences than after you
have spent an afternoon on something that does not fit.

Small and obvious fixes — a broken link, a wrong number, an example that no
longer runs — need no issue. Send them.

## Before asking for review

Most of these repositories carry checks you can run locally: look at the README or
at `.github/workflows/` to see which, and how. They exist so that review is about
whether a change is **right**, rather than whether it is **broken**.

If they are red, do not ask for review yet. And if you cannot tell why they fail,
say so in the pull request — that is useful information about the tooling, not a
failing of yours.

## What tends to get merged

- A fix that arrives with the case that proves it. A number in a commit message
  is worth more than an adjective.
- A change that leaves the project smaller or clearer than it found it.
- Documentation that removes a question somebody actually asked.

## What tends not to

- A refactor with no behaviour change and no measurement behind it.
- A new dependency for something the standard library already does.
- A change that widens what the repository is for.

None of those are a rejection of you — they are scope decisions, and they are
easier to make before the work than after.

## Commits

Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`), in English. The message
should say **why**, since the diff already says what.

## Language

Code, commits, issues and pull requests are in English, so that anyone who finds
the repository can take part. **Write to the maintainer in Spanish if you prefer**
— it is his first language, and it will not count against your contribution.

## Licence

By contributing you agree that your contribution is published under that
repository's licence (almost always MIT). If you are contributing on behalf of an
employer, make sure you are allowed to.

## Conduct

The [code of conduct](CODE_OF_CONDUCT.md) applies. Reports to
**contacto@csalcedodatabi.com**.
