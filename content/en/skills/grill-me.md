---
title: "Grill me: let your AI interview you before it starts work"
description: "The grill-me skill turns a loose idea into clear decisions. Instead of guessing what you want, the AI asks you sharp questions until nothing is left unsaid. This guide explains what it is, how to start it in Google Antigravity and other AI tools, and three everyday examples."
date: 2026-11-28
tags: ["skills", "grill-me", "antigravity", "beginners"]
---

# Grill me: let your AI interview you before it starts work

**Perex:** You ask an AI for help. It answers fast, sounds sure of itself, and gets it wrong. It didn't know what you meant, and it didn't ask. The `grill-me` skill reverses that: before the AI does anything, it interviews you, one sharp question after another, until your idea is clear enough to act on. This guide is for you if you've never heard of it.

> **Have you ever had to explain the same thing to an AI three times?**
> Or got a perfect answer to the wrong question? Grill me fixes that before it happens.

## In one minute

| | Question | Short answer |
|---|---|---|
| 🤔 | What is it? | A command that makes the AI ask *you* questions before it acts. |
| 🎯 | What do I get? | Clear decisions, fewer wrong turns, and a plan you can defend. |
| ⌨️ | How do I start it? | Type `/grill-me` followed by your idea. |
| 🧑‍🍳 | Is it only for programmers? | No. It works for business ideas, writing, trips, and life decisions too. |
| ⏱️ | How long does it take? | A few rounds of questions; a normal session has around four. |
| 🛑 | When does it stop? | When no open questions are left. |

## What "grilling" means

To "grill" someone is to ask them a lot of hard questions, like a reporter or a strict teacher. That sounds unpleasant, but here it works in your favor. Each question finds a decision you hadn't made yet, so the AI doesn't have to guess it for you.

Normally the AI works like this:

```mermaid
flowchart LR
    A(["You: a vague<br/>request"]) --> B(["AI guesses<br/>what you mean"])
    B --> C(["Fast answer,<br/>often off target"])
    C --> D(["You explain<br/>again and again"])
    D --> B
```

With `grill-me`, the order changes:

```mermaid
flowchart LR
    A(["You: a vague<br/>idea"]) --> B(["AI asks<br/>sharp questions"])
    B --> C(["You decide,<br/>one point at a time"])
    C --> B
    C --> D(["A clear idea<br/>you can act on"])
```

## Where it comes from

The skill was created by **Matt Pocock**, a developer and teacher at AI Hero. He publishes it, together with related skills, in his open [`mattpocock/skills`](https://github.com/mattpocock/skills) repository and explains it on [AI Hero](https://www.aihero.dev/skills-grill-me). Google built a version straight into its **Antigravity** app as the [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/).

The two versions share one idea but differ in the details:

| | 🧪 Original (AI Hero, Matt Pocock) | 🚀 Google Antigravity |
|---|---|---|
| 📦 Setup | Install the skills package into your AI tool | Built in; nothing to install |
| ❓ Question style | Asks in **rounds**: every question it can ask right now, at once | Asks **one question at a time** |
| ⭐ Suggested answers | Not part of the skill | Each question lists choices, with the best one first and marked "(Recommended)" |
| 🔍 Looks at your files | No; it works on any topic, no project needed | Yes; it reads your project first and only asks what the files can't answer |
| 💾 Saves files | No; it is "stateless" and leaves nothing behind | Continues with your task after the interview |
| 🗺️ Planning | Keep "plan mode" off, so the AI keeps asking instead of rushing to a plan | Combine with `/plan` to get a written plan you approve first |
| 🌍 Best for | Any idea: business, writing, life decisions, software | Tasks inside a project in Antigravity |

## How a session works

1. **You start it.** The AI never starts `grill-me` by itself; you type the command.
2. **The AI looks for answers it can find alone.** In Antigravity, it first reads your project. Your usual permissions still apply, so it may ask before it runs anything.
3. **It asks questions.** In the original, it asks a round of everything it can ask now. In Antigravity, it asks one question with suggested answers.
4. **You answer, push back, or say "I don't know".** Each answer shapes the next question.
5. **It stops when nothing is open.** In the original, you walk away with a clear idea. In Antigravity, the AI continues with the task.

```mermaid
flowchart TD
    S(["You type<br/>/grill-me + your idea"]) --> E(["AI checks what<br/>it can find alone"])
    E --> Q(["AI asks the questions<br/>it can ask right now"])
    Q --> A(["You answer, push back<br/>or say I don't know"])
    A --> O{"Any open<br/>questions left?"}
    O -- "yes" --> Q
    O -- "no" --> R(["A clear idea,<br/>or the AI starts the task"])
```

Why the questions come in a sensible order: the AI only asks what it can ask *now*. It won't ask "what color should the shop sign be?" before you've decided whether you're opening a shop at all.

## How to start it

| Where | 🛠️ What to do |
|---|---|
| 🚀 Antigravity app | Type `/grill-me` and your task in the message box. Choose an answer, then **Submit** or **Skip**. Close the card (X) to stop. |
| 💻 Antigravity CLI | Type `/grill-me` and your task. Pick with the arrow keys and Enter or a number, choose **Write-in…** for your own answer, press Esc to skip. |
| 🗺️ Antigravity, with a plan | Type `/plan /grill-me` and your task. You get the interview first, then a plan to approve. |
| 🤖 Claude Code | Install once: `claude plugin install mattpocock-skills@claude-plugins-official`. Then type `/grill-me` and your idea. |
| 🧰 Other AI tools | Install with `npx skills@latest add mattpocock/skills`, then type `/grill-me`. |

If you type `/grill-me` with no task in Antigravity, the AI looks around your project and asks what you want to work on.

Prefer one question at a time in Claude Code? The original's docs suggest adding this line to your `CLAUDE.md` file:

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
| 🔢 Count rounds, not questions | Forty questions in four rounds is a normal session. |

You know it's working when you disagree at least once, when you end up somewhere you didn't expect, and when you could explain each decision to someone who wasn't there.

## Three everyday examples

The conversations below are shortened. Real sessions have more questions.

### Example 1: Starting a weekend cake business 🎂

**Input:**

```text
/grill-me I want to sell homemade cakes on weekends to earn some extra money.
```

**What the AI asks (first round):**

```text
1. Who are you baking for: neighbors and friends, office lunches,
   or birthday and wedding orders?
2. Will you deliver, have people pick up, or sell at a local market?
3. How many cakes can you bake on one weekend without losing sleep?
4. How much should one cake earn you after you pay for ingredients?
5. Does your country require a permit or food-safety course
   for selling food made at home?
```

**What you answer:** birthday cakes for families nearby, pick-up only, about four cakes a weekend. You don't know about permits.

**What the AI asks next:** whether you take orders a week ahead or the same week, how you handle allergies, what happens when you're sick, and where you'll find your first five customers.

**Output:**

```text
Your plan in short:
- Custom birthday cakes for local families, pick-up only.
- At most 4 cakes per weekend, ordered at least 7 days ahead.
- Price set so each cake earns you a fixed amount after ingredients.
- Each order form lists allergens; nut-free on request only.
- Open question: check local rules for selling home-made food
  before you take the first paid order.
- First customers: a post in the neighborhood group and 3 trial
  cakes for friends in exchange for photos and reviews.
```

**How it helped:** You found the permit question before you sold a single cake, and you set a weekly limit that protects your weekends.

### Example 2: Planning a family trip 🧳

**Input:**

```text
/grill-me Plan a week-long summer holiday for our family of four.
```

**What the AI asks (first round):**

```text
1. How old are the children, and do they get car-sick?
2. Beach, mountains, a city, or a mix?
3. Car, train, or plane, and how far are you willing to travel?
4. What total budget would still feel comfortable?
5. What ruined a past holiday that you want to avoid this time?
```

**What you answer:** kids aged 6 and 10, the younger one gets car-sick, beach, a medium budget. Last year you spent every afternoon arguing about what to do.

**What the AI asks next:** whether the travel can take at most four hours, whether you want a pool or a quiet beach, and whether each family member could choose one activity in advance.

**Output:**

```text
Trip brief:
- Beach destination within about 4 hours by train (no long car rides).
- Apartment with a kitchen, close to a shallow beach.
- Total budget agreed before booking, with 10 % kept for surprises.
- Each family member picks one "must-do" activity before departure,
  so there's a plan for every afternoon.
- Next step: compare three places that match these points.
```

**How it helped:** The question about what ruined past trips turned last year's arguments into a simple rule, before anyone started packing.

### Example 3: Switching careers 💼

**Input:**

```text
/grill-me I'm a shop manager and I'm thinking about becoming a nurse.
```

**What the AI asks (first round):**

```text
1. What draws you to nursing: helping people, job security,
   or something else?
2. Have you spent a day in a hospital or care home to see the work?
3. How long can you live on a lower income while you study?
4. Would you study full-time, part-time, or while still working?
5. Night shifts and weekends are common. How would that fit your life?
```

**What you answer:** you want work that feels useful, you've never seen the job up close, and you can afford one year on a lower income, not three.

**What the AI asks next:** which nursing courses in your area take part-time students, whether your current skills in managing people could lead to a ward or clinic role, and who in your network works in health care.

**Output:**

```text
Decision so far:
- Not ready to quit yet: you haven't seen the work up close.
- Step 1: spend two days volunteering or job-shadowing in a care home.
- Step 2: list part-time nursing courses near you, with length and cost.
- Step 3: talk to two nurses about shifts and stress.
- Decide again in 3 months, with real facts instead of guesses.
```

**How it helped:** Instead of a big leap based on a feeling, you got three small, safe steps that will tell you if nursing really suits you.

## Sources

- Google Antigravity documentation: [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/)
- AI Hero: [`grill-me` skill](https://www.aihero.dev/skills-grill-me)
- Matt Pocock: [`mattpocock/skills` on GitHub](https://github.com/mattpocock/skills), including [`skills/productivity/grill-me/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
