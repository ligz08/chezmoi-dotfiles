# Pull request descriptions

## Help the reader understand the PR

A PR description exists to help two readers understand the change quickly:
the reviewer judging it today,
and a teammate — often yourself — reading history six months later.
Write what makes their job easier,
not what feels thorough or satisfying to write.

## Say what the diff cannot

Both readers already have the diff.
Spend your words on what reading the code will not tell them:
the problem, the motivation, the rationale behind non-obvious choices, and the impact.
Treat those as angles to reach for when they help,
not fixed sections to invent filler for when a few plain sentences will do.
Let the PR stand on its own merits;
do not lean on another PR it was ported from to explain why it belongs here.

## Describe your thinking, not your edits

Explain what you had in mind when making the change,
not a play-by-play of what you touched.
When a summary helps orient the reader on a larger change,
keep it at the level of shape — "split component A into B and C" — rather than listing moved files, renamed symbols, or bumped flags that the diff already shows.

## Show impact and verifiable validation

Ground impact and validation in evidence another person can open and inspect,
such as a linked CI run, benchmark, or committed test.
Unverifiable claims from your own shell — "pytest passed locally" — ask for trust without adding evidence;
leave them out, or turn them into a check that runs where the reviewer can see it.
