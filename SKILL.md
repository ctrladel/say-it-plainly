---
name: say-it-plainly
description: Wording rules for the text around code. Use when writing or editing a ticket, an issue, a merge request or pull request description, a review or issue comment, a commit message, a changelog note, a code comment, or a docblock. Sentence rules (one job per sentence, no semicolons, cases as condition then outcome, every sentence names its subject), the shape of each format, and the humanizer pass as the last gate. A project's own voice guide wins where the two overlap.
compatibility: Needs the humanizer skill from github.com/Lullabot/lullabot-skills for the last checklist pass.
allowed-tools:
  - Read
  - Write
  - Edit
---

# Say it plainly

Rules for everything a person reads that is not code: tickets, merge request
descriptions, review comments, commit messages, changelog notes, code comments,
and docblocks. One standard, so a ticket and the comment that closes it read
the same.

The rules come from a maintainer's review feedback over several months and
agree with the Google developer documentation style guide, GOV.UK content
design, Strunk and White, Ousterhout on comments, and Wikipedia's catalogue of
AI writing tells. Where this file is silent, those decide.

## Before writing

1. Look for the project's own writing rules:
   - a voice guide (a `GUIDE-*.md`, `STYLE.md`, or a wording section in
     `CONTRIBUTING.md` or `AGENTS.md`)
   - project skills in `.claude/skills/` that cover the same text, e.g., a
     PR description or a review skill
   - a template, e.g., `.github/pull_request_template.md`

   Their structure, length limits, labels, and rules win over this file
   wherever they overlap. The sentence rules and sentence kinds here still
   apply inside that structure.
2. Name the reader. A ticket is read by whoever picks it up cold. A merge
   request by a reviewer and, later, by someone bisecting. A comment by the
   author of the line. A code comment by the next person to change the code.
   Write for that one reader.
3. Decide what the text is for. A ticket asks for a change. A merge request
   says what changed. A comment makes one point. A code comment records a
   gotcha. A text that does more than its job is cut back to it.
4. Decide how much authority the text has. Docs, code comments, and
   docblocks are authoritative: they state what the code does. A ticket and a
   merge request are not. A ticket reports and proposes. A merge request
   offers a change that a reviewer can still turn down. See
   [Sentence kinds in tickets and merge requests](#sentence-kinds-in-tickets-and-merge-requests).
5. For a merge request, read the linked ticket first. Then go through the
   draft one sentence at a time:
   - The ticket says it: delete the sentence, or replace it with a link.
   - A reason that depends on an open question in the ticket: keep one line
     that names the question.

## Sentence kinds in tickets and merge requests

Every sentence in a ticket or a merge request is one of these kinds, and its
wording says which. A reader should never have to guess whether a sentence is
settled, suggested, or still waiting on someone.

| Kind | What it is | Wording |
|---|---|---|
| Fact | What happens now, or what someone saw | Present tense, stated plainly |
| Open question | What nobody knows yet | A question, with who was asked and when |
| Requirement | What the work must meet once agreed | "must" |
| Proposal | A suggested change or approach | "should", or a **Proposed fix** heading |
| Decision | A proposal someone with the authority accepted | Who decided, when, and what is still pending |
| Assumption | A working rule until an open question is answered | "Until X answers, ...", tied to that question |
| Request | Something a named person has to do | The person's name, then an imperative |
| Out of scope | Something a reader might expect, left out on purpose | What is left out, and who owns it instead, or that nobody plans it |
| Blocked by | An order the work depends on | The item waited on, and what waits: start, merge, test, or release |

Examples:

- Fact: "The import stores each name as the export sends it."
- Open question: "Does the export mask the names of minors? The vendor was
  asked on 11/25."
- Requirement: "A person aged 0 to 17 must not show a name on the page."
- Proposal: "The import should replace the name with the mask text."
- Decision: "The product owner decided on 11/27 that status `7` shows as a
  fatality. The client hasn't confirmed it."
- Assumption: "Until the vendor says how ages are written, an age that isn't a
  whole number hides the name."
- Request: "Sam: confirm whether the export masks the names of minors."
- Out of scope: "Names in the free-text narrative are out of scope. The client
  decides in TICKET-83 whether to edit the narrative."
- Blocked by: "Start after TICKET-66 merges, because this ticket changes code
  in that PR." "Merge after #2880, because this branch is built on it."
  "The code can start now. Testing needs #2844 and #2845 merged first."

| Instead of (in a ticket) | Write |
|---|---|
| The import replaces the name of a person aged 0 to 17. | The import should replace the name of a person aged 0 to 17. |
| Status `7` shows as a fatality. | The product owner decided that status `7` shows as a fatality. The client hasn't confirmed it. |
| The age rule fails closed. | Until the vendor says how ages are written, an age that isn't a whole number hides the name. |

Rules for the kinds:

- A proposal is never written in the present tense, as if the code already
  does it.
- Acceptance criteria are requirements. A suggested approach is a proposal.
  The person who picks up the work can choose another approach, but must meet
  the requirements.
- An assumption names the open question it waits on. When the question is
  answered, the assumption is the first thing to check.
- An out of scope line says who owns the left-out part. Without an owner, it
  reads as a fact about the code.
- A blocked by line goes near the top, right after the opening summary. The
  tracker's own link (e.g., Jira's "is blocked by", or a merge request's base
  branch) says what the work waits on. The sentence adds only what the link
  can't: which part waits, and why.

In a merge request, the diff is a fact. "This change replaces the name of a
person aged 0 to 17" is accurate. A choice the change makes that a reviewer
has to agree to is named as a choice: "This change treats an age of 0 as a
minor, because 0 can also mean an empty field."

## Sentences

**Say it from the reader's side, not the implementation's.**

| Instead of | Write |
|---|---|
| The default sort applies to a request whose URL names no sort. | The default sort is used when a visitor has not picked one. |
| Left as suggested, it is the field and the direction. | Defaults to the field and direction, e.g., `title-asc`. |

**Plain sentence shape.** Subject, verb, object. No chain of relative clauses,
no "A needs B with C, D, and E", no chain of "with" clauses. When a sentence
needs a list inside it, make the list.

**One job per sentence.** A sentence that states a rule and gives an example is
two sentences. No semicolons, ever: a semicolon joining two places, two cases,
two actors, or two audiences is a split. A colon introduces a list, a table, a
code block, or a value. It never joins two clauses.

**No tacked-on clause.** A second idea after a comma or an "or" at the end of a
sentence is its own sentence, or it goes.

**No lists of three.** Three items in a sentence ("extend, style, or search
another API") is the AI tell. Name the one or two that matter, or make a real
list of everything. Three real things are a list, not a tell.

**Delete sentences that do no work.** If the text above already says it, or the
reader can see it, cut it. A sentence that heads off a confusion nobody has
goes too.

**Lead with the short version, then the detail.** One opening sentence a reader
can stop after. Then a break. Then the specifics. Do not number things that are
not steps.

**Prefer an example to an explanation.** "e.g., `title-asc`" beats a sentence
about the format.

**Never compare against something the reader cannot see.** "Other", "else",
"however", "regardless", "all of them", and "the rest" make the reader build a
list in their head. Say the thing itself.

| Instead of | Write |
|---|---|
| Anything else / any other value | any value |
| for all of them | that applies to every layout |

**Explain or drop a parenthesis.** A parenthesis that is neither a full
condition nor a full example is written as a sentence or left out.

**Link text names the target.** "see [Result elements]", never "see [here]".

**The serial comma.** "a keyword field, a facet, sorting, results, and a pager."

**Present tense.** In docs, code comments, and docblocks: what the code does
now. No "will", no history, no "now". In a ticket, the present tense is for
facts only. A proposal uses "should".

## Describing behaviour

**Cases go in a list.** More than two conditions means one case per line, each
in the same shape.

**Condition, then outcome.** One condition per line or sentence, never two.
The situation first, then what happens, then why if it needs a why.

**Say what happens, not what something is.** "A sort that is a field the
endpoint sorts by is that field" tells the reader nothing. Write the result:
"the field and direction named".

**Every sentence names its subject.** No "it", "that one", "the former", or
"neither" reaching back across sentences.

**A paragraph keeps one subject.** When the next sentence is about something
else, start a paragraph.

**Clarity before brevity.** A longer text read once beats a short one that has
to be decoded.

**One concrete example when a rule involves values.** A format with variants
gets an example that uses the variants, not one minimal entry.

**The cold-read test.** Someone who has not seen the code should be able to say
back what the text says after one read. If they could not, restructure before
rewording. One actor per sentence. The point in the first words, never reached
for at the end.

| Instead of | Write |
|---|---|
| With both sort and order, a sort that is a field the endpoint sorts by is that field, and only another sort that is an option's alias is that option. A sort alone that is an alias is that option, otherwise it gets the default order. | How a request's sort is read:<br>- sort and order: the field and direction named. A sort that is not a field but is an option's alias is that option.<br>- sort only: the option with that alias, otherwise the field in the default direction. |

## Words

**One word, one meaning.** If a term is used for two things in the same text,
rename one of them.

**Use the standard term when there is one.** "Key" and "Label" are understood.
Do not decorate them ("Machine name", "Label shown to visitors") and do not
coin one ("a plain rule" for a rule outside any `@layer` made the reader ask
what a plain rule is).

**Name the product.** Write its full name, not "the components" or "the tool".
Describe what the product does, not the general case.

**Describe only your own behaviour.** No claims about what another module,
library, or team's code does, even when true today. A claim about someone
else's code goes stale without you knowing.

**A reader's word, not an implementer's.** "Has", not "holds". "Can search",
not "searches", for an ability. "Click" for buttons, "pick" for selects,
"enter" for text fields. Numerals for values and step numbers, words for counts
in prose up to nine.

**No empty intensifiers.** "Real", "genuinely", "actually", "truly" come off
unless they draw a contrast ("not a styling nit, a logic bug").

## Formatting

- Interface labels are **bold**: "Click **Add index**".
- Stored values, keys, parameters, and code are `code`.
- Quotes are for text the reader types or reads as a value in prose.
- An example value is introduced with "e.g.," and a comma after it. A sentence
  starts with "For example,". "i.e." is not used.
- "URL" in prose. Names in code keep their own case.
- Sentence-case headings. No emoji. No bold on whole sentences. No bullet that
  opens with a bold label and a colon.
- No em dashes. A comma, a period, or a colon does the job.

## Shapes

Each format has one shape. The sentence rules above apply inside it.

### Commit message

The subject is a plain statement of the change, under about 70 characters, no
trailing period. The body, when there is one, says what changed and why, not
how the work went. The issue reference goes where the project puts it (on the
merge request for a multi-commit branch, in the subject for a commit that
lands alone).

| Instead of | Write |
|---|---|
| Fix bug in facet (round 2 of review fixes) | Range facet: a cleared input no longer applies the old bound |
| Now also checks the alias when parsing sort | Read a sort option's alias as that option |

### Merge request or pull request description

Read as a maintainer wrote it. What changed, what to check, nothing about how
the work was done.

Link the ticket. Don't restate it. The background, the open questions, and
the reasons for the rule belong to the ticket. A copy in the merge request
drifts as soon as either text is edited. The merge request says only what the
ticket can't:

- what this change does, and where in the code
- the choices the change makes that the ticket left open
- what the reviewer should check, and how to test

A project's merge request template doesn't change this. Each template heading
follows the same rule. A heading with nothing new gets one line that points to
the ticket, or the heading is removed if the template allows it.

When a reviewer needs a point from the ticket, link to it or name it in one
line, e.g., "The open question on the ticket about masked names still
applies."

A merge order or a dependency on another merge request goes at the top, before
the summary, because it changes what the reviewer does.

- Title: the change in one line.
- One line naming the ticket the change implements, e.g., "This change adds
  the name rule of TICKET-87 to the crash import." Behaviour the ticket
  already specifies isn't described again.
- Choices the ticket left open, when there are any, as a list. Each one says
  what the change does and why, e.g., "This change treats an age of 0 as a
  minor, because 0 can also mean an empty field."
- What changed, by area, as short lists.
- Upgrade notes, when a site or a caller has to do something, as a checklist.
  When the change has none of the common upgrade steps, e.g., no config
  change and no update hook, say so in one line. A reviewer checks for both,
  and the line says their absence is on purpose.
- Testing: what to run or click. For what to expect, point to the ticket's
  acceptance criteria, and list only results the ticket doesn't cover.
- Follow-ups, when there are any, as a list.

Never: review rounds, fix waves, counts of tests or assertions, screenshot
paths, per-task history, "adversarial", a narrative of the session, or a copy
of the ticket's background or open questions.

### Ticket or issue

The title is the symptom as a reader sees it, or the change in one line. Not a
question, not a wish.

The body, in this order:

- What happens. One or two sentences, the symptom first, stated as fact.
- What should happen, as a proposal: "should", or a **Proposed fix**
  heading. The person who picks the ticket up can still choose another fix.
- How to see it. Numbered steps, one action each, from a state the reader can
  reach. The exact input and the exact output.
- Where it is, when known: a path, a line, a commit, a version.
- Open questions, when there are any, as a list. Each one says who was asked
  and when.

A blocked by line goes right after "What happens", so whoever picks up the
ticket sees it before planning. Acceptance criteria are requirements and use
"must".

A known cause goes on its own line after the steps, as a statement. A guess at
the cause is left out. No "it would be great if", no "I think maybe", no
apology for filing.

| Instead of | Write |
|---|---|
| Facet is kind of broken sometimes? | Range facet applies the old bound after an input is cleared |
| It would be great if the date facet could handle times. | Add a time-of-day granularity to the date facet |

### Review or issue comment

One concern per comment. The point first, then the evidence, then the ask as
an imperative.

- Quote the line or the output. Do not describe it.
- Say what the line does and what it should do.
- Say the fix if there is one. A question is for something the author knows
  and the reviewer does not, never a softened instruction.

No opener ("Just a thought", "Not sure if this matters, but", "Great work
here"), no closer ("Let me know what you think", "Happy to discuss"), no
praise before the point and no apology after it. A comment that agrees with the
author says "Agreed" and stops.

| Instead of | Write |
|---|---|
| I was wondering if maybe this could be an issue when the value is empty? Not sure though. | `_parseRangeValue('')` returns `{from: 0}` here and the slider jumps to 0. Return null for an empty value, as `_parseBoundText` does. |

#### Severity

Every review concern has a severity. Sort the concerns into these groups, in
this order:

| Group | What belongs in it |
|---|---|
| Critical | Data loss, a security hole, a broken site, or a change that can't ship as it is |
| High | A bug in normal use, or a missed requirement of the ticket |
| Medium | A bug in an edge case, or a gap in tests or docs a reviewer would expect |
| Low | Wording, naming, or a cleanup. The author can skip it. |

- An inline comment starts with its group, e.g., "High: `_parseRangeValue('')`
  returns `{from: 0}` here...". This is the one place a comment opens with a
  label and a colon.
- A concern that isn't tied to one line goes in the summary, under its group.
- A project rule about which groups to post, or where to put the low ones,
  wins, e.g., a rule that sends low concerns to a follow-up ticket.

#### Review summary

The summary is the body of the review. It is read before the inline comments.

- Open with the verdict in one sentence: approve, approve with concerns, or
  changes needed. A Critical or High concern means the review doesn't approve.
- Then one or two sentences on what was checked, e.g., "Ran the unit tests and
  the steps to test, and tried an empty case number and a repeated `caseno`."
- Then the groups, in severity order, with only the groups that have
  concerns. Under each group, one line per concern: where it is and a short
  label, e.g., "`OldSiteRedirect.php:244`: a hyphenated case number finds no
  report." Don't repeat the text of the inline comment.
- A concern that has no line of its own gets its full text here, under its
  group.
- No praise, no thanks, and no closer.

### Changelog note

What a site or a caller will see, and what to do, in one or two sentences.
Standard practice is not spelled out as a procedure. The entry is about the
product, not the commit.

| Instead of | Write |
|---|---|
| Refactored facet range parsing to be more robust. | A range facet reads `2026-01-01..2026-03-31` as dates. A site that stored timestamps in the facet URL re-saves the facet. |

### Code comment and docblock

A comment is read by the next person to change the code. It tells them what
they could not work out from the code.

- A gotcha or a motivation, and nothing else. Why the code is shaped this way,
  or what will bite if it is changed. If the code already says it, no comment.
- No history: nothing about how it used to work or what changed.
- No references to specs, plans, tasks, reviews, or tickets. Say the rule.
- No account of the process: what was tried, who decided, which test caught it.
- No claims that go stale: "the one place that format is read" is false the
  day someone adds a second.
- Nothing about one person's machine.
- One or two lines. A comment that needs a paragraph means the code needs a
  better name or a smaller function.

A docblock says what the method returns and when, in the present tense. A test
docblock says what behaviour is checked. A class docblock says what the thing
does and what a subclass overrides. Not intent, not effort.

| Instead of | Write |
|---|---|
| A stored '' becomes 0, which the element reads the same way it read dialogBreakpoint="" before | (nothing, or the rule as it stands today) |
| Now also checks the alias | Checks the alias |
| Spec §4.6: thumbs cannot cross | A thumb stops at the other thumb. |

## How to propose wording

- Show the exact text, before and after, in a table. Never describe a wording
  change in the abstract.
- Give one recommendation. If there is a real choice, show at most three
  options with the difference stated.
- Check the result where it will be read. Text that reads well in a message
  can read badly on a form or in a diff.
- When a later decision reverses an earlier one, update every place the old
  wording appears.

## Checklist before showing or committing text

1. Does the text do only its format's job? For a ticket or a merge request:
   is each sentence one of the sentence kinds, and does its wording say which?
   Is a blocked by line near the top? For a merge request: was each sentence
   checked against the linked ticket, and does none of them repeat it? Does
   each template heading add something the ticket doesn't have?
2. Could the reader act on it without knowing how the code is built?
3. Does every noun mean one thing in this text, and is it the project's word?
4. Is there an "other", "else", "all", "any", "also", "too", or "the rest" with
   nothing visible to refer to?
5. Is each sentence doing one job, and does each sentence earn its place?
6. Labels bold, values and keys code, examples with "e.g.,", URL uppercase,
   serial comma, no semicolons, no em dashes.
7. Does it describe this product's own behaviour and stay silent about others'?
8. For a comment: a gotcha or a motivation, with no history, no spec reference,
   and no claim about code elsewhere?
9. Cold read: cases in a list, each as condition then outcome, every sentence
   naming its subject. Could someone who has not seen the code say it back?
10. Humanizer pass: invoke the `humanizer` skill and check the text
    against the pattern catalogue (content, language, style, communication,
    filler, conversational patterns, and the explicit em dash pass). Its
    "personality and soul" section does not apply: this voice has no opinions,
    first person, or humour. Three tells the catalogue lacks:
    - a sentence built as a mirror ("a change made on either page shows on
      the other", "the same in both") reads as machine even when true. Say the
      half the reader uses.
    - a terse rule followed by two parallel illustrations.
    - a sentence that ends on a possessive ("The look of the track is the
      site's").
