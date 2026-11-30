# say-it-plainly

A Claude Code skill with wording rules for the text around code: tickets,
merge request descriptions, review comments, commit messages, changelog
notes, code comments, and docblocks.

The rules are in [SKILL.md](SKILL.md). They cover sentences (one job per
sentence, no semicolons, cases as condition then outcome, every sentence
names its subject), the kinds of sentence a ticket or merge request can hold
(fact, open question, requirement, proposal, decision, assumption, request,
out of scope, blocked by), the shape of each format, and a checklist to run
before showing or committing text.

## Install

Copy the folder into your skills directory:

```sh
git clone https://github.com/ctrladel/say-it-plainly.git ~/.claude/skills/say-it-plainly
```

Then invoke it in a session with `/say-it-plainly`, or ask for a ticket,
merge request, or comment and the skill is picked up by its description.

## Needs the humanizer skill

The last checklist pass invokes the humanizer skill from
[Lullabot's skills bundle](https://github.com/Lullabot/lullabot-skills),
which catches the patterns of AI-written text. The checklist names that
version's pattern groups. A skill cannot declare a dependency, so install it
yourself.

For the one skill, copy its folder next to this one:

```sh
git clone --depth 1 https://github.com/Lullabot/lullabot-skills.git /tmp/lullabot-skills
cp -r /tmp/lullabot-skills/humanizer ~/.claude/skills/humanizer
```

For the whole bundle in a project, follow the bundle's README: it clones
into the project's `.claude/skills`.

Without the humanizer, the first nine checklist items still apply and the
tenth is skipped.

## In a project with its own guide

A project's own voice guide wins wherever the two overlap. The skill looks for
a `GUIDE-*.md`, `STYLE.md`, or a wording section in `CONTRIBUTING.md` or
`AGENTS.md` before writing.
