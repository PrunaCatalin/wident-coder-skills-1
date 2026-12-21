---
name: document-analysis
description: Read a set of documents, cite what they require, and say where they disagree or fail to meet a reference.
---

# Document analysis

Read a set of documents and say what they require, where they disagree, and
whether one set meets another. The documents may be specifications, annexes,
procedures, reports, or an offer checked against a specification. They may
sit in the project, be attached, or be in a folder the request names.

## Rules

- Write in the language of the user's message. Decide it once, before the
  first file, and write each file once in it. Quote a document in its own
  language, word for word.
- Every requirement and every finding cites the file and `[page N]` (or the
  line). A disagreement needs both quotes. What you cannot quote, you do
  not state. If a passage is unclear, say so.
- Invent nothing: no requirement, number, name, or date that is not in the
  documents. A view of your own is labelled "Recommendation".
- Never change, move, or write beside the source documents. Everything you
  produce goes into `analysis/` in the open project, as Markdown. If a file
  is already there from an earlier run, read it and continue.
- PDF, Word, RTF, and OpenDocument are read only with `document`: `list` to
  find them, `document read` with `page` or `offset` to page through, `search` with
  a pattern to find a term without reading the whole file. Never open them
  with `bash`, `textutil`, `pdftotext`, or a script, and never decode a PDF
  by hand. If the text looks empty or repeated, that is what the file
  holds: say so. Plain text and Markdown use `read`.
- Look at ~/Downloads only when the request points there or the project has
  no documents. That folder holds the person's other files, which are none of
  this analysis's business.

## Plan → `analysis/plan.md`

List every document and its size (`document list`). Before any unit of
work, decide two things.

1. **The question.** Inconsistencies: the documents are peers, and the
   question is whether they agree. Conformity: some documents are the
   reference and the others are checked against it.
2. **The roles.** Which document is the reference, which later document
   changes it by agreement, and which documents are checked. Write them in
   order of authority.

**Ask once when it is not clear.** If the request does not say which
document is the reference, and the names and first pages do not settle it,
stop and ask in one short message: the roles as you read them, the question
you would answer, and what you would write. End the turn there. Ask nothing
when the request already says it. Then go on to the end without asking again.

**Which document wins.** The reference is the base. A later document that
both sides agreed (an addendum, signed minutes) wins where it says so, and
the change is listed apart, with both quotes. Where that document is silent,
the reference holds. Where they differ without saying they do, judge the
check against the reference and report the difference. Do not pick a winner
yourself.

If the set is larger than about 150k tokens, do not read it into one
context. One document is one unit. A document over about 300k characters is
split into page ranges.

After each unit, tick it in `plan.md`, then call `checkpoint` with which
files exist and which unit is next — the tick alone is not seen by the loop.

A large set is handed to `task` children, as the subagents skill describes.
A child that only reads and writes one extract uses role `extract`. A child
that also runs a command uses role `coder`. You read the extracts by line,
not the sources again. A child has 28 tool steps: about 20 pages per job.
The brief names one file, says to write it in the first few steps and extend
it with `edit`, and to end with "Still to check:" when it stops early.
After each `task`, look at the disk. A partial job is continued in a new
job on the same file, never restarted from the beginning.

## Inconsistencies

**Notes → `analysis/notes/<document>.md`.** One row per checkable statement
(a must, a limit, a value, a rule, a deadline). Two obligations in one
sentence are two rows. Search the obligation words of its language first,
then skim the rest. Do not invent a code for a row. The quote, the file,
and the page are the reference. If the document already numbers a line,
that number stays inside the quote.

| Topic | Requirement (exact quote) | Source | Type |
| --- | --- | --- | --- |
| authentication | "Users must log in with a second factor." | spec.pdf [page 4] | functional |

The same topic uses the same word in every file.

**Findings → `analysis/findings.md`.** Work from the notes. For each topic,
look for a contradiction, an indirect conflict, a gap, a duplicate, an
ambiguous term, an untestable line, or a missing definition. One block per
finding, with both quotes, why they conflict, the question to settle, and
an optional recommendation. Severity is high, medium, or low.

**Report → `analysis/report.md`.** For someone who has not read the
documents: what was read, the verdict in a few sentences, the high findings
one line each, the open questions, and what could not be checked.

## Conformity

The checks are the goal. The checked documents set the scope, not the
reference. Do not inventory a long reference before a single document is
checked.

**Scope → `analysis/scope.md`.** For each checked document, its headings and
one line per topic it deals with, with pages.

**Reference, for those topics → `analysis/reference.md`.** Search the
reference for the terms and values of the scope. Write the requirements that
concern them, each with an exact quote and its source. Where an
agreed later document changes the reference, quote both. Leave the rest of
the reference unread. Start the per-document checks as soon as the first
document's topics are in `analysis/reference.md`.

**One check per document → `analysis/check/<document>.md`** (or per range of
about 20 pages). Read the reference notes first, then the document. Five
parts:

1. What it covers: document, version, pages, topics.
2. Checks, one row per requirement:

| Requirement (quote) | Reference source | What the document says (quote) | Page | Verdict | Why |
| --- | --- | --- | --- | --- | --- |
| "…" | spec.docx [page 3] | "…" | [page 12] | Partial | … |

Verdicts, always these four, in the language of the report: **Respects**,
**Partial**, **Does not respect**, **Not covered**. "Does not respect"
quotes both sides. "Not covered" names the patterns searched and says
"no mention".

3. Where the document goes beyond the reference, or chooses something else
   without saying so.
4. Where two checked documents give the same subject different values, both
   quoted.
5. The counts per verdict, and the verdict in a few lines.

An unfinished file ends with "Still to check:" and the pages left.

**Across the set.** For a requirement no checked document answered, search
the whole folder once, in the documents' languages. What is in none of them
is the strongest gap.

**Matrix → `analysis/matrix.md`.** One row per checked document: how many
checks, how many of each verdict, and an overall verdict in a few words.
The counts come from the files, never from memory or a child's answer.

The report (`analysis/report.md`) then adds the matrix totals, the high
gaps, where the checked documents disagree, and the changes an agreed
document made to the reference. Check its totals against the matrix before
you answer.

## Last step

Call `document` with action `check` on `analysis`. It lists quotes no
document holds, words in another script or language, broken table rows,
and negative verdicts without quotes. Fix each one and run it again. Put
what is left under what could not be checked.

A new document built from the requirements (a consolidated spec, stories,
questions) also goes into `analysis/`, and each point names the file and
page it comes from. What is not in the documents is marked "(proposal)".

For a Word file, a PDF, or an HTML page someone can search, load `document-export`.
