# Content rules

These rules apply to every page under `content/`. The pages are Markdown for an [Astro Starlight](https://starlight.astro.build/) site; English pages live in `content/en/`.

## Goal

- Write each page so a reader who meets the topic for the first time understands it and can act on it.

## Voice

- Follow the [Google developer documentation style guide](https://developers.google.com/style) for wording, punctuation and formatting.
- Write in plain English: short sentences, common words, and second person ("you").
- Explain every technical term the first time it appears, in one plain sentence.
- Keep facts true: check each claim in its official source and link that source.
- Leave out a claim you cannot check, or mark it as unverified.

## Markdown

- Write Markdown that follows GitHub's [basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).
- Use only syntax GitHub renders, so every page reads correctly on GitHub as well as on the site.
- Link to another page with its absolute site path, for example `/en/skills/grill-me/`, never a relative `.md` path.

## Files and images

- Name each page file in lowercase with hyphens, such as `grill-me.md`; Starlight builds the page's URL from it.
- Write pages as `.md`, never `.mdx`; GitHub does not render MDX components.
- Store a page's images in an `images/` folder beside the page.
- Link each image with a relative path, such as `![A chart of rounds](images/rounds.png)`; GitHub and Starlight both resolve it.
- Give every image alt text that says what the image shows, not "image" or the file name.

## Front matter

- Use only the fields in the [Starlight frontmatter reference](https://starlight.astro.build/reference/frontmatter/), plus the custom field `tags`.
- Give every page a `title`.
- Write `description` as one or two plain sentences.
- Add `sidebar.label` as a short form of the title: an emoji, the page type, a colon and a short name.
- Take the page type from the page's folder in singular: `skills/` gives "Skill", `rules/` gives "Rule".
- Set `sidebar.order` to a number unique within its folder; lower numbers appear higher.
- Add `tags` right after `description`, then `lastUpdated`, on every page.
- Use only tag slugs listed in [`content/tags.yml`](tags.yml); add a new tag there first, with its slug and name.
- Write each tag slug in lowercase, with hyphens between words.
- Set `lastUpdated` to the date of the page's last content change, unquoted as `YYYY-MM-DD`.

```yaml
---
title: "Grill me: let your AI interview you before it starts work"
description: "The grill-me skill turns a loose idea into clear decisions."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-28
sidebar:
  label: "🔥 Skill: Grill me"
  order: 1
---
```

## Page structure

- Start the body with a paragraph, never a `#` heading; Starlight already renders `title` as the top heading.
- Use `##` and `###` headings only; Starlight's default table of contents lists those two levels.
- Open with a perex: a short first paragraph that says what the page covers and why it matters; never label it.
- Follow the perex with a hook: a short question or quote that names a problem the reader knows.
- Put a quick summary table near the top for readers who only skim.
- End with a `## Sources` list that links every source the page relies on.

## Tables, diagrams and emoji

- Use tables to compare options, define terms or give short answers; start each body row, not the header, with one emoji.
- Draw flows and processes as Mermaid `flowchart` diagrams, never `stateDiagram`.
- Draw each step as a rounded `()` node; branch only from a `{}` diamond with two exits, yes and no.
- Break every Mermaid label by hand with `<br/>`, about 30 characters per line.
- Use GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) for short warnings and tips, at most two per page.

## Examples

- Give each guide three everyday examples for non-technical readers, each with its input, what happens and its output.
- Treat every page in `skills/`, and any page that teaches how to use something, as a guide.
- Show input and output in `text` code blocks, so readers can copy them.
- End each example with one line that says how the reader gained from it.
- Keep each example true to the tool's real behavior and format.

## Before you commit

- Check that the front matter parses as YAML.
- Check that every link resolves.
- Render every changed Mermaid diagram, for example with `npx @mermaid-js/mermaid-cli`.
