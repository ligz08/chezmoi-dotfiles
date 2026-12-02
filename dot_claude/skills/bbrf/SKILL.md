---
name: bbrf
description: Be brief. Apply when writing or reviewing anything a person will read — documentation, READMEs, design and spec docs, comments, docstrings, commit messages, PR descriptions, and replies. Use before presenting written work, and when asked to shorten, tighten, or audit writing.
---

# Be brief

## Code is a better spec than prose

Code is checkable, testable, and cannot drift from itself. Markdown and comments restate it and rot. Where code can hold a definition, let it; name the symbol and stop.

## Write for the reader three years out

Ask what that reader gets from a sentence. Most of what feels worth saying today is context they will already have, or noise they will have to see past.

## Your reader is at least as intelligent as you are

Give enough to work it out, not enough to follow along. Over-specifying insults the reader and buries the part they actually needed.

## Write to help the reader, not because it felt good to write

A sentence earns its place by changing what the reader knows or does. The restatement of the line above, the worked example of something already plain, the clever aside, the flourish you liked — those serve the writer. Cut them.

## Do not cleft

A cleft splits one clause in two to front part of it: "it is X that Y", "what Y does is X", "X is what/where/when Y does". The plain clause is shorter and says the same. Cleft to contrast or to correct: if every sentence is focused, none is.

## Save backticks for code

Use backticks for literal code, flags, and paths that would misread as prose.
Numbers, units, deltas, and component names read fine as plain text;
if half the sentence is in monospace, nothing stands out.

## Journey or state

Write what is. A journey — what it used to be, what was tried, how it got here — needs a reason to be on the page, and usually does not have one.

## Enforce what is right; do not guard what might go wrong

Say the rule. Do not spend a paragraph on a mistake nobody is likely to make; a reader who would not have made it now has to read past it.

## Say it so it does not rot

Counts, line numbers, versions, and "today" all go stale on their own. Write the sentence that stays true, or leave the fact where it maintains itself.

## Pull request descriptions

When writing or revising a PR description, read [references/pull-requests.md](references/pull-requests.md).

