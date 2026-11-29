# Content rules

These rules apply to every page under `content/`. The pages are Markdown for an [Astro Starlight](https://starlight.astro.build/) site; English pages live in `content/en/`, and Czech translations in `content/cs/`.

## Goal

- Write each page so a reader who meets the topic for the first time understands it and can act on it.

## Voice

- Follow the [Google developer documentation style guide](https://developers.google.com/style) for wording, punctuation, and formatting.
- Write in plain English: short sentences, common words, and second person ("you").
- Explain every technical term the first time it appears, in one plain sentence.
- Keep facts true: check each claim in its official source and link that source.
- Leave out a claim you cannot check, or mark it as unverified.

## Research

- Fetch the latest version of each skill, tool, and doc a guide covers; do it for each new guide and each fact change.
- Never write a guide from memory; where the latest version differs from the page, update the page.
- Read each project's discussions, issues, and release notes from the last 90 days for tips and known problems, where it has them.
- Start each tip from a discussion or issue with "Community tip:" and link its thread; never use an alert for it.
- Follow the official docs over a community tip, unless a release note, merged fix, or maintainer reply shows the docs are wrong; then link both.
- Give each source in `## Sources` its version, tag, or commit, and the date you checked it; do this for each new guide and fact change.
- Give only the date for a source that has no version.

## Markdown

- Write Markdown that follows GitHub's [basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).
- Use only syntax GitHub renders, so every page reads correctly on GitHub as well as on the site.
- Link to another page with its absolute site path, for example `/en/skills/grill-me/`, never a relative `.md` path.

## Files and images

- Name each page folder or file in lowercase with hyphens, such as `grill-me/`; Starlight builds the page's URL from it.
- Put a page that has its own files in a folder, as `index.md`, such as `skills/grill-me/index.md`.
- Write pages as `.md`, never `.mdx`; GitHub does not render MDX components.
- Store a page's images in an `images/` folder beside the page.
- Link each image with a relative path, such as `![A chart of rounds](images/rounds.png)`; GitHub and Starlight both resolve it.
- Give every image alt text that says what the image shows, not "image" or the filename.

## Video descriptions

- Describe each video of a skill page in one Markdown file directly under its `videos/` folder, named after the video, such as `skills/grill-me/videos/grill-me-antigravity.md`; give it no folder.
- Follow the description format of the `ahc-video-producer-skill` skill (private `arinhubcom/arinhub-content-skills` repository) for the `video` field and the body headings.
- Know what that format holds: in `video`, the id, language, output filename, audience, goal, target length, narrator voice, spoken-to-written token map, the app shown, scenes, demos, and sample files; in the body, `## Facts`, `## Scenes`, `## Capture notes`, and `## Sources`.
- Set `draft: true`, so Starlight leaves the page out of production builds.
- Leave the look (colours, fonts, shapes) out of the description; the skill takes it from a `frame.md`.
- Leave technical settings (size, frame rate, safe zones, captions, loudness) out too; the skill keeps them per platform in its `formats.yaml`.
- Skip `sidebar`.
- Keep every heading and label the skill's description format names, such as `## Scenes` and `**Subtitles:**`, in English, also in Czech.
- Write the narration (Voiceover and Subtitles) in the voice the description sets, such as tykání; the vykání rule covers the other prose.
- Skip the page structure, examples, and readability rules below for it; Vale skips these pages too.

## Front matter

- Use only the fields in the [Starlight frontmatter reference](https://starlight.astro.build/reference/frontmatter/), plus the custom fields `tags` and `video` (video descriptions only).
- Give every page a `title`.
- Write `description` as one or two plain sentences.
- Add `sidebar.label` as a short form of the title: an emoji, the page type, a colon, and a short name.
- Take the page type from the page's folder in singular: `skills/` gives `Skill`, and `rules/` gives `Rule`.
- Set `sidebar.order` to a number unique within its folder; lower numbers appear higher.
- Add `tags` right after `description`, then `lastUpdated`, on every page.
- Use only tag slugs listed in [`content/tags.yml`](tags.yml).
- Add a new tag to that file first; give it a slug and a name.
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

- Model each new guide's structure and depth on the [grill-me guide](en/skills/grill-me/index.md).
- Start the body with a paragraph, never a `#` heading; Starlight already renders `title` as the top heading.
- Use `##` and `###` headings only; Starlight's default table of contents lists those two levels.
- Open with a perex: a short first paragraph that says what the page covers and why it matters; never label it.
- Follow the perex with a hook: a short question or quote that names a problem the reader knows.
- Show a short sample, such as one question and its answer, right after the hook.
- Put a quick summary table near the top for readers who only skim.
- Follow one main version when a topic has several; put the other versions' differences in one section.
- Show a process once: a diagram, then one short line per step.
- Put a glossary, if any, just before `## Sources`; still explain each term where it first appears.
- End with a `## Sources` list that links every source the page relies on, as "Research" describes.

## Tables, diagrams, and emoji

- Use tables to compare options, define terms, or give short answers; start each body row, not the header, with one emoji.
- Draw flows and processes as Mermaid `flowchart` diagrams, never `stateDiagram`.
- Draw each step as a rounded `()` node; branch only from a `{}` diamond with two exits: yes and no.
- Break every Mermaid label by hand with `<br/>`, about 30 characters per line.
- Use GitHub alerts (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) for short warnings and tips, at most two per page.

## Examples

- Give each guide three everyday examples for non-technical readers, each with its input, what happens, and its output.
- Treat every page in `skills/`, and any page that teaches how to use something, as a guide.
- Show input and output in `text` code blocks, so readers can copy them.
- End each example with one line that says how the reader gained from it.
- Keep each example true to the tool's real behavior and format.

## Readability

- Check every changed page with [Vale](https://vale.sh/), set up in `.vale.ini` with the Google and Readability packages.
- Run `mise x vale@3.29.0 -- vale sync` once, then `mise x vale@3.29.0 -- vale content` before every commit.
- Fix every Vale error and warning, so each page keeps a Flesch-Kincaid grade of 8 or lower.
- Keep each page's Flesch reading ease at 70 or higher.
- Keep each sentence to 25 words or fewer, and each table cell to 15 words or fewer.
- Add a product name that Vale wrongly flags to `.vale/styles/config/vocabularies/Content/accept.txt`.

## Translations

- Put a Czech translation in `content/cs/` at the same path and filename as its English page.
- Keep the structure, `tags`, `sidebar.order`, code, commands, and links; translate the prose and other front matter.
- Set the translation's own `lastUpdated` when you change it.
- Address Czech readers in the plural (vykání), which also avoids choosing a gender.
- Write Czech with full diacritics and Czech quotation marks („…“).
- Update in-page links to the translated headings, such as `#jak-sezení-probíhá`; anchors keep diacritics.
- Know that Vale skips `content/cs/`; check Czech sentence and table-cell lengths yourself.

## Before you commit

- Check that the front matter parses as YAML.
- Check that every link resolves.
- Render every changed Mermaid diagram, for example with `npx @mermaid-js/mermaid-cli`.
