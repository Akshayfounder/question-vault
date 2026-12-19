# Question Vault

## Tagline

Paste a question bank. Drill it. Keep what you get wrong coming back.

## The problem

A question bank that lives in a PDF, a coaching handout or a chat message is readable but not drillable. To practise it you retype questions into a flashcard app, or you re-read the handout and call that revision. Neither tells you which questions you have actually earned.

## What it does

Paste the text. Question Vault parses it into a deck: stem, lettered options, and the answer line. Anything that does not parse is skipped, with a count, rather than guessed at.

Drilling is one question at a time. A right answer pushes the question out on a doubling interval; a wrong answer brings it back ten minutes later inside the same session, so the miss gets repaired before you stop. The deck view shows what is in the vault, what is due now, first-try accuracy, and the six questions you are weakest on.

## How it works

Plain HTML, CSS and JavaScript in one file. Local storage for persistence. No dependencies, no build step, no backend, no database, no network call, no key.

The parser is deliberately strict: a block becomes a question only if it has at least two options and an answer that matches one of them. Everything else is counted as skipped.

## Why no model

It would be easy to bolt on question generation. It is the wrong thing to bolt on here. A generated question that is subtly wrong teaches the wrong answer, and a study tool that guesses is worse than one that does not. This tool starts from questions the learner already trusts and only schedules them.

## What's next

Import from CSV, a per-section view so a weak chapter can be drilled alone, and a printable sheet of what is due tomorrow.

## Try it

Open `index.html`, press **Load an example**, then **Parse and import**, then **Start drilling**.
