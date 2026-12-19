# Question Vault

Paste a question bank. Drill it. Keep what you get wrong coming back.

Most banks live in a PDF, a coaching handout, or a chat message: readable, not drillable. Question Vault turns pasted multiple-choice text into a deck you can actually practise, in one HTML file with no dependencies, no build step, no backend and no model.

## Run it

    open index.html

## Use it

1. Paste questions. The expected shape is a stem, options lettered A) to H), and an `Answer: X` line. Blank line between questions.
2. Press **Parse and import**. Anything that does not parse is skipped, never guessed at.
3. Press **Start drilling**. Right answers push the question out (1, 2, 4, 8, 16, 21 days). A wrong answer brings it back in ten minutes, inside the same session.
4. **Export JSON** if you want the deck and its history somewhere else.

## What it deliberately does not do

It does not write questions and it does not call a model. Generating a question is a different job with a different failure mode: a plausible question that is subtly wrong is worse than no question, because you practise the wrong thing. This tool starts from questions you already trust and makes them drillable.

There is no account, no sync, no network call. Everything lives in this browser's local storage.

## Notes

- The example deck is synthetic.
- Duplicate questions are detected by content hash and not imported twice.
