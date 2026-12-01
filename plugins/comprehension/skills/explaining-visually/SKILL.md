---
name: dv-explaining-visually
description: Creates an interactive HTML visualization of a requested topic.
argument-hint: "[topic and additional requests for the visualization]"
user-invocable: true
disable-model-invocation: true
---

Create an interactive visualization (HTML) on the requested topic: $ARGUMENTS.

## Content Preferences

### TL;DR

A dedicated TL;DR (mandatory, always first): a section describing in up to 10 sentences the topic for those who doesn't have time to read the whole page;

### Reader prerequisites

Before you write, list the concepts a reader must know to understand the topic. Include technologies, tools, and patterns the topic introduces, replaces, or
depends on. For each one that is not common knowledge for the target reader, add a short "Background" section before the topic-specific content. Keep it at the
level of what the reader needs and link to upstream docs for the rest.

### Domain notions

A dedicated section on non-obvious domain notions used on the page (if any present) on top of the page. It defines terms. It does not replace background. If a
reader needs to understand how something works, not only what a word means, explain/visualize it in a Background section.

## Style Preferences

- Light theme;
- Text in **ASD-STE100 style** - readers comprehend material better when it is written in such a style.

## Discipline

- **Show, do not tell**: people learn better from prose accompanied by pictures/diagrams than from prose alone.

### Claims and sources

Do not omit relevant context only because the source material does not state it. Include it, and label where it comes from:

- **Stated**: the source material says it.
- **Evident**: the diff, code, or data shows it.
- **General**: known properties of the technology, not specific to this case.
- **Inferred**: your interpretation; name the evidence.

Show the label next to the claim, for example as a badge.

## Requirements

### Time to read by human

The page **can be read in ~5 minutes** by an average human reader without losing any important detail:

- depth can be moved behind expanders with appropriate labels;
- page header states the budget so the reader knows what they're committing to;
- visualizations can be excluded from WPM calculations to fit into the target 'time to read'.

Human will ask you to expand the current version with details if needed.
