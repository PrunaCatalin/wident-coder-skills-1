---
name: subagents
description: Hand long reading to task children so a short answer comes back, or a long one is written to a file.
---

# Subagents

Hand work to a `task` child when doing it yourself would fill your context.
What you read stays in your context for the rest of the turn. A child reads
in its own context, and only its answer comes back.

## When

- More than about ten pages, or about 5 000 tokens, to learn what a document
  or a set of files says.
- Independent units — documents, topics, folders: one `task` call with them
  in `jobs`. As many run at once as there are workers; the rest wait. Two
  jobs that write files each get their own git worktree. The report names it
  (`Worktree:`). Read that folder, not the open one.
- Not for a few lines, one search, or work that depends on decisions you are
  still making. A child costs its own prompt before it reads anything.
- Hand out the reading first, then keep working on what you already know.

## How the result comes back

Choose before you write the brief.

- **Short — memory.** A fact, a count, a list of IDs, a verdict, a few
  quotes: role `explore`. The brief says what to answer and a limit (at
  most about 30 lines). No file.
- **Long — disk.** An extract, the requirements of a chapter, a conversion
  to Markdown: role `extract`. The brief names one file, for example
  `analysis/notes/<document>.md`. The child writes it as it reads and
  answers with the path, a few lines on what it holds, and an outline
  (`heading — lines N–M`). You then read only the lines you need. Never the
  whole extract at once, and never the source again.

Say in the brief that a long text must not be pasted back into the answer.

## The brief

A child knows only its brief. Each one names:

1. The sources: exact paths, and pages or sections when it is not the whole file.
2. The question, or what to extract, in full.
3. Where the result goes: "answer in at most N lines" or "write `<path>`".
4. The language to write in. IDs, numbers, and quotes stay as the source has them, with the page or the line.
5. For a file: write it in the first few steps, extend it with `edit`, and end with "Still to extract:" if it stops early.

A child has 28 tool steps. One job is about 20 pages of a PDF, or one chapter.

## After each `task`

- A child that stops early is resumed on its own file up to twice before you
  are told. The result says "Finished after N resumption(s)" when that
  closed it.
- Trust the disk. The result names the files written, or says none were.
  A job still **partial** or **failed** is yours: a new job on the same
  file, continuing from its "Still to" line, or you finish it. Never the
  same brief from the start, and never leave it half done.
- Keep a list, in the plan file when there is one, of what was extracted
  where, so a later step can find it.
