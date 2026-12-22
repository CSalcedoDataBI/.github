# Contributing

Default guide for the public repositories under
[CSalcedoDataBI](https://github.com/CSalcedoDataBI). **If a repository has its own
`CONTRIBUTING.md`, that one wins** — it usually carries the concrete commands for
checking a change, which this guide cannot know.

## Telling me what you think

You do not need to write code to help. If you used something here, an opinion is
the most useful thing you can give back. Open an issue in the repository and pick
one of three short forms:

- **Bug** — something does not work the way it should.
- **Idea / feature request** — something to add or change, or just what you think.
- **Question** — how something works, or whether it fits your case.

Each one takes a minute, and **Spanish is welcome too**. If a repository has its
own forms, use those.

## What belongs in the issue tracker

An issue in a public repository is public the moment it exists, and it is one of
the first things a visitor sees. The tracker is not a private to-do list that
happens to live on GitHub.

> **If you would not publish it, it is not an issue.**

That covers more than secrets. A launch checklist, a note to publish a post, a
reminder to tag a release, a task about a different property — none of those tell
a visitor anything, and together they tell them something wrong: that the
repository is the by-product of a campaign rather than a thing being built.

Three specific ways it leaks, all of which have happened here:

- **Naming something that is not public.** A tool, a skill, or a repository the
  reader cannot open. They cannot act on it and cannot find it.
- **Referencing another repository's issue by bare number.** `#201` resolves to
  *this* repository, so it points a visitor at the wrong thing or at nothing.
- **Filing the maintainer's own notes in Spanish.** The issue list is read by
  whoever finds the repository, not only by the person who filed it. Visitors are
  still welcome to write in Spanish (see [Language](#language)): this is about
  internal notes, not about people asking or reporting.

Internal work still needs tracking — it belongs on a private board as a draft
item, which never touches the repository:

```bash
gh project item-create <board> --owner <owner> --title "..." --body "..."
```

And note what closing does not do: **a closed issue stays visible and indexed.**
Closing tidies the open list; it does not unpublish anything. Something that
should never have been public has to be deleted, which is irreversible — so the
cheap moment to make this decision is before filing, not after.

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

Code, commits and pull requests are in English, so that anyone who finds the
repository can take part. **Issues and messages to the maintainer can be in
Spanish if you prefer** — it is his first language, and it will not count against
your contribution. A question in Spanish beats a question never asked.

## Licence

By contributing you agree that your contribution is published under that
repository's licence (almost always MIT). If you are contributing on behalf of an
employer, make sure you are allowed to.

## Conduct

The [code of conduct](CODE_OF_CONDUCT.md) applies. Reports to
**contacto@csalcedodatabi.com**.
