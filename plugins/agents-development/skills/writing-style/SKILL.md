---
name: dv-writing-style
description: "Write, edit or review prose in Simplified Technical English (ASD-STE100) without AI writing patterns. Use when writing or editing a prompt, an agent, a skill, a doc or a README, rewriting text to STE, or reviewing the prose of a diff."
argument-hint: "[file path | folder | text]"
---

# dv-writing-style

Edit prose to Simplified Technical English and remove AI writing patterns. Scan the text for the rules below, then rewrite. Keep the meaning and the tone.

## Limits

If a rule conflicts with a limit, keep the limit.

- Keep the meaning. Do not add, remove or weaken a fact, a rule, a number or a condition.
- Do not change code, commands, field names, enum values, paths, URLs, CLI output or quoted error text. Code blocks and diagrams keep their symbols.
- Keep the exact form of a named term, also in prose: its spelling, its capital letters and its spaces. A named term is a name that the project gives to one thing, for example "Session ID", "Execution environment" or "M1 handoff". `CLAUDE.md`, a SessionStart banner label or the heading that defines the term shows its form. Do not change the case to fit the sentence: write "the Session ID", not "the session id". Rule 28 does not apply to a named term.
- Keep the words of each heading that another file cites. Change only its case, so that its anchor stays the same. To find the citations, search the repo for the file name followed by `#` or `§`.
- Keep each section number, step number and check number that a script, a test or a doc refers to.
- In a code comment, keep the line wraps and the comment style of the file.

## Rules

### Sentences

1. Limit a procedural sentence to 20 words and a descriptive sentence to 25 words. A code token, a path or a number counts as one word.
2. Write an instruction as a direct command. Put a condition before its action: "If the task fails, restart it", not "Restart the task if it fails".
3. If one condition controls several actions, keep all the actions in that conditional step.
4. Put one instruction or one idea in each sentence. If the reader must read a sentence two times, split it.
5. Use active voice. Name the actor, unless the actor is unknown or not important.
6. Write full sentences, with their articles and verbs. Spell out abbreviations.
7. Give each paragraph one topic. Start with its main point. Use no more than six sentences.
8. Do not use contractions.

### Words

9. Use the plain word: "use", not "utilize" or "leverage". Write "analyze", not "perform an analysis of". Write "is" or "has", not "serves as", "stands as", "boasts" or "features".
10. Use one name for each thing, and repeat it in the same form. If the project has a named term for the thing, use that term with its capital letters (see Limits).
11. Do not use these words: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
12. Remove filler. Write "to", not "in order to". Delete "it is important to note that".
13. Remove an adverb, or use a stronger verb.
14. Use one hedge at most in a sentence, and make it "may".

### Content

15. Tell what a thing does. Name the mechanism or the number. Delete a sentence that states no fact about this project.
16. Do not use a metaphor, an aphorism, personified code or a figurative verb when a literal phrase exists: "the DAG run succeeds", not "the DAG is green".
17. Do not use abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word. A project term that names a real thing, such as the Claude Code harness, is not a metaphor.
18. Do not use vague attributions, such as "experts believe". Name the source, or delete the claim.
19. Do not end a sentence with an "-ing" phrase that adds no fact, such as "ensuring that..." or "highlighting...".
20. Do not write "not just X, but Y". State the point.
21. Do not group ideas in threes only for rhythm.
22. Write "from X to Y" only when X and Y are on a real scale.
23. Do not end with a general conclusion. State the specific plans or facts.
24. Do not use chatbot phrases, such as "I hope this helps!" or "Let me know if...". Do not start with praise or agreement. Give the answer.

### Punctuation and format

25. Do not use em dashes, en dashes, hyphens as dashes or arrows (`→`) in prose. Do not use parentheses in their place. Use a period or a comma.
26. Put a colon only before a list or an example. Do not use a colon to join two sentences. Do not use semicolons.
27. Write a heading as a short noun phrase, or as a command for a procedure step. Use sentence case and no end period. Put qualifiers in the first sentence under the heading, not in the heading.
28. Do not use bold or capital letters for emphasis. Do not make each proper noun or acronym bold.
29. Do not start a line with a bold label and a colon that only repeat the line. A bold lead-in that ends in a period and adds a new fact is permitted.
30. Use straight quotes. Do not use decorative emojis.
31. Keep Markdown simple. Do not overuse lists or tables.
32. Write each paragraph and each list item on one line, with no hard wraps.
33. Put literal values in code format: field names, enum values, commands and CLI output.
34. For a path to a different file, use a repo-root path in backticks, such as `docs/workflow.md`. Do not use chains like `../../../docs/`.

## Examples

| Before | After |
|---|---|
| The archive step — not the load step — gzips each file. | The archive step gzips each file. The load step does not. |
| **Append:** a new table follows the existing names. | On an append, a new table uses the same form as the existing names. |
| This was verified against the CI template. | The CI template `.gitlab-ci-loaders-submodule-template.yml` shows this. |
| The failure is loud, not silent. | The task fails, and Airflow marks the DAG run as failed. |
| In order to prevent this, it is important to stream the members. | To prevent this, stream the members. |
| `context.py` → `SqlQueryWrapper._wrap_query()` calls `.format()`. | `SqlQueryWrapper._wrap_query()` in `context.py` calls `.format()`. |
| The table is dropped by the cleanup job. | The cleanup job drops the table. |
| The hook prints the session id of the run. | The hook prints the Session ID of the run. |
| Run the purge job, but only after the DE approves it, and when the table has partial data. | If the table has partial data and the DE approves, run the purge job. |
