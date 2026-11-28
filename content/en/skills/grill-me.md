---
title: "Grill me: let your AI interview you before it starts work"
description: "The grill-me skill turns a loose idea into clear decisions. This guide explains what it is, how to start it in Google Antigravity and other AI tools, and shows three everyday examples."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-28
sidebar:
  label: "🔥 Skill: Grill me"
  order: 1
---

You ask an AI for help. It answers fast, sounds sure of itself, and gets it wrong. It didn't know what you meant, and it didn't ask. The `grill-me` skill, a saved set of instructions for your AI, reverses that: before the AI does anything, it interviews you, one sharp question after another, until your idea is clear enough to act on. This guide is for you if you've never heard of it.

> **Have you ever had to explain the same thing to an AI three times?**
> Or got a perfect answer to the wrong question? Grill me fixes that before it happens.

## In one minute

| | Question | Short answer |
|---|---|---|
| 🤔 | What is it? | A command that makes the AI ask *you* questions before it acts. |
| 🎯 | What do I get? | Clear decisions, fewer wrong turns, and a plan you can defend. |
| ⌨️ | How do I start it? | Type `/grill-me` followed by your idea. |
| 🧑‍🍳 | Is it only for programmers? | No. It works for business ideas, writing, trips, and life decisions too. |
| ⏱️ | How long does it take? | A few rounds of questions in the original; one question after another in Antigravity. |
| 🛑 | When does it stop? | When no open questions are left. The original then asks you to confirm it understood you; Antigravity goes on with the task. |

## Words you'll meet

| Word | Meaning |
|---|---|
| 🚀 Antigravity | Google's AI app for building software; it also comes as a CLI and as editor extensions. |
| 🗺️ Plan mode | A setting in some AI tools where the AI writes a plan first instead of acting straight away. |
| 🧩 Skill | A saved set of instructions that teaches an AI assistant one job, such as interviewing you. |
| ⌨️ Slash command | A word that starts with `/`, such as `/grill-me`, that you type to start a skill or a built-in command. |
| 💻 CLI | A program you use by typing commands in a text window, called a terminal, instead of clicking. |
| 🤖 Claude Code | Anthropic's AI assistant that you talk to in a terminal or an editor, and that can work on your files. |
| 📁 Repository | A folder of files whose history is tracked, usually with Git and often shared on GitHub. |
| 🧠 Model | The AI "brain" behind a tool; some models are stronger than others. |
| 🔌 Plugin | An add-on that installs one or more skills into your AI tool. |
| 📦 `npx` | A command that downloads and runs a small helper program, here the skills installer. |
| 📄 `CLAUDE.md` | A text file of standing instructions that Claude Code reads when a session starts. Your global one, `~/.claude/CLAUDE.md`, applies in every project; a project's own one applies only there. |

## What "grilling" means

To "grill" someone is to ask them a lot of hard questions, like a reporter or a strict teacher. That sounds unpleasant, but here it works in your favor. Each question finds a decision you hadn't made yet, so the AI doesn't have to guess it for you.

Normally the AI works like this:

```mermaid
flowchart LR
    A("You: a vague<br/>request") --> B("AI guesses<br/>what you mean")
    B --> C("Fast answer,<br/>often off target")
    C --> D("You explain<br/>again and again")
    D --> B
```

With `grill-me`, the order changes:

```mermaid
flowchart LR
    A("You: a vague<br/>idea") --> B("AI asks<br/>sharp questions")
    B --> C("You decide,<br/>one point at a time")
    C --> O{"Anything<br/>still open?"}
    O -- "yes" --> B
    O -- "no" --> D("A clear idea<br/>you both share")
```

## Where it comes from

The skill was created by **Matt Pocock**. He publishes it, together with related skills, in his open [`mattpocock/skills`](https://github.com/mattpocock/skills) repository and explains it on [AI Hero](https://www.aihero.dev/skills-grill-me). Google built a version straight into its **Antigravity** app as the [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/).

How the two versions differ:

| | Original (AI Hero, Matt Pocock) | Google Antigravity |
|---|---|---|
| 📦 Setup | Install the skills package into your AI tool | Built in; nothing to install |
| ❓ Question style | Asks in **rounds**: every question it can ask right now, at once | Asks **one question at a time** |
| ⭐ Suggested answers | Each question is numbered and ends with the AI's recommended answer | Each question lists choices, with the best one first and marked "(Recommended)" |
| 🔍 Looks things up | Yes, when it can; finding facts is the AI's job, and no project is needed | Yes; it reads your project first and only asks what the files can't answer |
| 💾 After the interview | Waits for you to confirm it understood you; nothing is saved (it is "stateless") | Continues with your task |
| 🗺️ Planning | Keep "plan mode" off, so the AI keeps asking instead of rushing to a plan | Combine with `/plan` to get a written plan you approve first |
| 🌍 Best for | Any idea: business, writing, life decisions, software | Tasks inside a project in Antigravity |

## How a session works

1. **You start it.** You type the command. The original is built so the AI never starts it by itself.
2. **The AI looks for answers it can find alone.** Facts are its job; decisions are yours. In Antigravity, it first reads your project. Your usual permissions still apply, so it may ask before it runs anything.
3. **It asks questions.** In the original, it asks a round of everything it can ask now. In Antigravity, it asks one question with suggested answers.
4. **You answer, push back, or say "I don't know".** Each answer shapes the next question.
5. **It stops when nothing is open.** In the original, it asks you to confirm it understood you, and you walk away with a clear idea. In Antigravity, the AI continues with the task.

```mermaid
flowchart TD
    S("You type<br/>/grill-me + your idea") --> E("AI checks what<br/>it can find alone")
    E --> Q("AI asks the questions<br/>it can ask right now")
    Q --> A("You answer, push back<br/>or say I don't know")
    A --> O{"Any open<br/>questions left?"}
    O -- "yes" --> Q
    O -- "no" --> V{"Using the<br/>original skill?"}
    V -- "yes" --> C("You confirm the AI<br/>understood you")
    C --> R("You leave with<br/>a clear idea")
    V -- "no" --> T("Antigravity: the AI<br/>goes on with the task")
```

Why the questions come in a sensible order: the AI only asks what it can ask *now*. It won't ask "what color should the shop sign be?" before you've decided whether you're opening a shop at all.

## How to start it

| Where | What to do |
|---|---|
| 🚀 Antigravity app | Type `/grill-me` and your task in the message box. Choose an answer, then **Submit** or **Skip**. Close the card (X) to stop. |
| 💻 Antigravity CLI | Type `/grill-me` and your task. Pick with the arrow keys and Enter or a number, choose **Write-in…** for your own answer, press Esc to skip. |
| 🗺️ Antigravity, with a plan | Type `/plan /grill-me` and your task. You get the interview first, then a plan to approve. |
| 🤖 Claude Code | Install once: `claude plugin install mattpocock-skills@claude-plugins-official`. Then type `/mattpocock-skills:grill-me` and your idea; Claude Code puts the plugin's name in front of its skills. |
| 🧰 Other AI tools | Install with `npx skills@latest add mattpocock/skills`. When it asks which skills to take, pick both `grill-me` and `grilling`, because `grill-me` hands the work to `grilling`. Then type `/grill-me`. |

With the original installed, the helper skill `grilling` can also start by itself when you ask the AI to stress-test your thinking or use the word "grill".

If you type `/grill-me` with no task in Antigravity, the AI looks around your project and asks what you want to work on.

Prefer one question at a time with the original? Its docs suggest adding this line to your *global* `CLAUDE.md` file, so it applies everywhere and not only in one project:

```text
When grilling, ask one question at a time.
```

## When to use it, and when not

| Situation | Use grill-me? |
|---|---|
| 💡 You have an idea but haven't thought it through | ✅ Yes, this is its main purpose |
| ⚖️ You must choose between several options | ✅ Yes |
| 🧱 A big or risky change you can't easily undo | ✅ Yes |
| 🕳️ You want someone to find the holes in your plan | ✅ Yes |
| 📋 You already know exactly what you want, in detail | ❌ No, just ask for it |
| 🎨 "How should it look?" or "How should it feel?" | ❌ No, try a quick draft or sketch first, then come back |
| 🏔️ A huge project with hundreds of decisions | ⚠️ Split it into smaller pieces first, then grill each piece |

## Tips for a good session

| Tip | Why |
|---|---|
| 🗣️ Push back | If you answer "agreed" to everything, the AI made the decisions, not you. |
| 🤷 Say "I don't know" | It's a real answer, and better than a guess presented as a fact. |
| 🆕 Start in a fresh conversation | Old messages can steer the questions the wrong way. |
| 🧠 Use the best model you have | Good questions depend on the AI knowing how things usually go wrong. |
| 🔢 Count rounds, not questions | With the original, forty questions in four rounds is a normal session. |

You know it's working when you disagree at least once, when you end up somewhere you didn't expect, and when you could explain each decision to someone who wasn't there.

## Three everyday examples

The conversations below are shortened and use the original's round format: numbered questions, each with the AI's recommended answer after the ➡️ arrow. Each question is worded so "yes" accepts that answer, so you can reply by number, for example "1 yes, 2 no, here's why". Antigravity asks the same kind of questions, but shows each one alone on a card, with a few answer choices, the "(Recommended)" one first, and a field for your own answer.

### Example 1: Starting a weekend cake business 🎂

**Input:**

```text
/grill-me I want to sell homemade cakes on weekends to earn some extra money.
```

**First round from the AI:**

```text
❓ Q1 - Customers: Should you bake mainly birthday cakes ordered
by families nearby?
➡️ Yes: one order, one cake, nothing goes to waste.

❓ Q2 - Capacity: Should you bake at most 4 cakes per weekend?
➡️ Yes, so baking stays fun and your weekend stays yours.

❓ Q3 - Rules: Will you tell me your country and town, so I can
look up the rules for selling food made at home?
➡️ Yes; the rules differ from place to place, and checking
them is my job, not yours.
```

**Your answer:** "1 yes. 2 yes. 3 yes, here's my town."

**Next round from the AI:** it reports the rules it found for your town and asks whether you'll meet them before the first paid order. Because Q1 is settled, it now asks whether customers pick up or you deliver, how many days ahead people must order, how you handle allergies, and how you find your first five customers. You answer each one: orders 7 days ahead, nut-free only on request, and delivery on your own street.

**Output:**

```text
Your plan in short:
- Custom birthday cakes for local families.
- At most 4 cakes per weekend, ordered at least 7 days ahead.
- Pick-up, or delivery on your own street only.
- Each order form lists allergens; nut-free on request only.
- Before the first paid order: meet the local rules I found
  for selling homemade food.
- First customers: a post in the neighborhood group and 3 trial
  cakes for friends in exchange for photos and reviews.

Did I get this right? Confirm, or tell me what to change.
```

**How it helped:** You learned the local rules before you sold a single cake, and you set a weekly limit that protects your weekends.

### Example 2: Planning a family trip 🧳

**Input:**

```text
/grill-me Plan a week-long summer holiday for our family of four.
```

**First round from the AI:**

```text
❓ Q1 - Travel time: Should the trip take at most about 4 hours
door to door?
➡️ Yes; shorter journeys are easier with children.

❓ Q2 - Budget: Should you agree on a total budget before you book?
➡️ Yes, and keep 10% aside for surprises.

❓ Q3 - Afternoons: Should each family member pick one "must-do"
activity before you leave?
➡️ Yes; it stops daily arguments about what to do.
```

**Your answer:** "1 yes, and our younger child (6) gets car-sick, the older one is 10. 2 yes. 3 yes, last year we argued every afternoon."

**Next round from the AI:** because of the car-sickness, it asks whether you'll go by train. Because the children are 6 and 10, it asks whether a beach with shallow water suits you, and whether you want an apartment with a kitchen. You answer yes to all three.

**Output:**

```text
Trip brief:
- Beach destination within about 4 hours by train (no long car rides).
- Apartment with a kitchen, close to a shallow beach.
- Total budget agreed before booking, with 10% kept for surprises.
- Each family member picks one "must-do" activity before departure,
  so there's a plan for every afternoon.
- Next step: compare three places that match these points.

Did I get this right? Confirm, or tell me what to change.
```

**How it helped:** One question turned last year's afternoon arguments into a simple rule, before anyone started packing.

### Example 3: Switching careers 💼

**Input:**

```text
/grill-me I'm a shop manager and I'm thinking about becoming a nurse.
```

**First round from the AI:**

```text
❓ Q1 - First-hand look: Should you spend a few days in a hospital
or care home before you decide?
➡️ Yes; seeing the work beats imagining it.

❓ Q2 - Money: Should you plan for at most one year on a lower
income while you study?
➡️ Yes; a limit you set now keeps the plan safe.

❓ Q3 - Shifts: Nursing often includes night and weekend shifts.
Can your home life handle them?
➡️ Yes, if someone at home can cover the evenings; if not,
we'll look at day-time roles.
```

**Your answer:** "1 yes, I've never seen the work up close. 2 yes, one year is my limit. 3 yes, my partner can cover the evenings."

**Next round from the AI:** with a one-year limit, it asks whether part-time study while you keep working fits, and whether your experience managing people could lead to a ward or clinic role later.

**Output:**

```text
Decision so far:
- Not ready to quit yet: you haven't seen the work up close.
- Step 1: spend two days volunteering or job-shadowing in a care home.
- Step 2: list part-time nursing courses near you, with length and cost.
- Step 3: talk to two nurses about shifts and stress.
- Decide again in 3 months, with real facts instead of guesses.

Did I get this right? Confirm, or tell me what to change.
```

**How it helped:** Instead of a big leap based on a feeling, you got three small, safe steps that will tell you if nursing really suits you.

## Sources

- Google Antigravity documentation: [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/)
- AI Hero: [`grill-me` skill](https://www.aihero.dev/skills-grill-me)
- Matt Pocock: [`mattpocock/skills` on GitHub](https://github.com/mattpocock/skills), including [`grill-me/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) and the [`grilling/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) it hands the work to
- Claude Code docs: [overview](https://code.claude.com/docs/en/overview), [`CLAUDE.md` memory](https://code.claude.com/docs/en/memory) and [plugins](https://code.claude.com/docs/en/plugins)
- npm docs: [`npx`](https://docs.npmjs.com/cli/commands/npx)
