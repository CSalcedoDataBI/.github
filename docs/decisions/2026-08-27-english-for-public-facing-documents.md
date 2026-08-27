# English for public-facing documents, Spanish for everything else

- **Date:** 2026-08-27
- **Status:** accepted
- **Scope:** every public repository under `CSalcedoDataBI`
- **Supersedes at account level:** `dax-for-agents`'s own
  [language decision](https://github.com/CSalcedoDataBI/dax-for-agents/blob/main/docs/decisions/2026-08-25-english-as-the-repository-language.md),
  which reached the same conclusion for one repository. Nothing there is
  reversed; this generalises it and adds the parts that decision did not cover.

## The question

The maintainer's first language is Spanish, the blog and the audience are
Spanish, and much of the existing material is Spanish. The plugins and skills are
moving to English. Which language do the documents in a public repository use?

## The decision

The question is not "English or Spanish". It is **who reads this next, and do
they get to choose whether to read it?**

| Document | Its reader | Language |
|---|---|---|
| `SKILL.md`, agent instructions, `CLAUDE.md`, prompts | A model, and whoever debugs the model | **English** |
| `README`, `CONTRIBUTING`, `SECURITY`, `CODE_OF_CONDUCT`, gate output, CI messages | A stranger who arrived from GitHub | **English** |
| Blog posts, the website, social posts | The audience, which is Spanish-speaking | **Spanish** |
| Decision records, internal notes, working logs | The maintainer, six months later | **Spanish** |

The line runs through the *document*, not the repository. A public repository with
an English README and a Spanish decision record is not inconsistent — those are
different readers.

## Why

**A policy its reader cannot read is not a policy.** `SECURITY.md` has a very
specific reader: someone who has just found a vulnerability and is deciding what
to do with it. If they cannot read the reporting instructions, they do not write
to you — they open a public issue. The failure is not that the document looks
inconsistent; it is that the policy stops working exactly when it is needed.

The same argument applies to a code of conduct. A rule nobody can read does not
govern anything.

**Skill bodies are a separate case with a separate reason.** Models are trained
predominantly on English technical text, and the instructions are read by the
model rather than by a person.

## The exception that is easy to get wrong

**A skill's `description` field is not part of "the body".** It is what decides
whether the skill *triggers*, and it triggers by matching what the user actually
types. A maintainer who types *"captura del README"* needs those Spanish words in
the description, whatever language the body is in.

So: English body, and trigger phrases in **both** languages in the description.
This is not sloppiness — it is the only thing that makes the skill answer its
primary user. It is also measurable: `skill-creator` ships a description optimiser
that runs a set of realistic queries and reports the trigger rate.

## Declared exceptions

A rule with no exceptions gets broken quietly. These are broken on purpose, and
listing them is what keeps the rest of the rule enforceable.

### `ubl-star` stays in Spanish

Its README, and the repository's own documents, remain in Spanish. Not oversight —
a decision, for two reasons that do not apply to the other repositories:

1. **The subject is jurisdictional.** It reads UBL 2.1 electronic invoices under
   Colombia's DIAN mandate. The people who need it are working inside a Spanish
   regulatory vocabulary — *factura electrónica*, *representación gráfica*,
   *documento legal* — and translating those terms makes the text less precise,
   not more accessible.
2. **The audience is not "whoever finds it on GitHub".** Unlike the plugins,
   which anyone with Claude Code can install, this one is only useful to someone
   already inside a Spanish-speaking e-invoicing regime. English would widen the
   door onto a room nobody else is trying to enter.

The test in this document is *"who reads this next, and do they get to choose
whether to read it?"*. For `ubl-star` the honest answer is: a Spanish-speaking
practitioner. The rule points at Spanish here, so following the rule is what
produces the exception.

What still applies: the account's default `SECURITY.md` and `CODE_OF_CONDUCT.md`
are inherited in English, because a security report can come from anywhere. If
`ubl-star` ever publishes its own, they may be Spanish.

## What was rejected

**Translating the existing Spanish material wholesale.** Expensive, and mostly
pointless: notes, logs and decision records are read by their author.

**Publishing both languages side by side.** Two versions of a policy diverge. Fix
an email address in one and the other is quietly lying. If both are ever needed,
one is normative and the other says at the top that it is a courtesy translation
and that the normative version governs any conflict.

## The compensation

Each public-facing document states in plain words that **writing to the maintainer
in Spanish is welcome**. It costs a line and it removes the real risk this decision
introduces: a Spanish-speaking reporter who stays quiet rather than attempt
English.
