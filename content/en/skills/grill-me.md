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
| ⏱️ | How long does it take? | A few rounds of questions in the original; one question after another in Antigravity. |
| 🛑 | When does it stop? | When no open questions are left and you confirm the AI understood you. |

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
    C --> D(["A clear idea<br/>you confirm"])
```

## Where it comes from

The skill was created by **Matt Pocock**. He publishes it, together with related skills, in his open [`mattpocock/skills`](https://github.com/mattpocock/skills) repository and explains it on [AI Hero](https://www.aihero.dev/skills-grill-me). Google built a version straight into its **Antigravity** app as the [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/).

How the two versions differ:

| | 🧪 Original (AI Hero, Matt Pocock) | 🚀 Google Antigravity |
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
    S(["You type<br/>/grill-me + your idea"]) --> E(["AI checks what<br/>it can find alone"])
    E --> Q(["AI asks the questions<br/>it can ask right now"])
    Q --> A(["You answer, push back<br/>or say I don't know"])
    A --> O{"Any open<br/>questions left?"}
    O -- "yes" --> Q
    O -- "no" --> C(["You confirm the AI<br/>understood you"])
    C --> R(["A clear idea,<br/>or the AI starts the task"])
```

Why the questions come in a sensible order: the AI only asks what it can ask *now*. It won't ask "what color should the shop sign be?" before you've decided whether you're opening a shop at all.

## How to start it

| Where | 🛠️ What to do |
|---|---|
| 🚀 Antigravity app | Type `/grill-me` and your task in the message box. Choose an answer, then **Submit** or **Skip**. Close the card (X) to stop. |
| 💻 Antigravity CLI | Type `/grill-me` and your task. Pick with the arrow keys and Enter or a number, choose **Write-in…** for your own answer, press Esc to skip. |
| 🗺️ Antigravity, with a plan | Type `/plan /grill-me` and your task. You get the interview first, then a plan to approve. |
| 🤖 Claude Code | Install once: `claude plugin install mattpocock-skills@claude-plugins-official`. Then type `/grill-me` and your idea. |
| 🧰 Other AI tools | Install with `npx skills@latest add mattpocock/skills`. When it asks which skills to take, pick both `grill-me` and `grilling`, because `grill-me` hands the work to `grilling`. Then type `/grill-me`. |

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

The conversations below are shortened and use the original's round format: numbered questions, each with the AI's recommended answer after the ➡️ arrow. You can answer by number, for example "1 yes, 2 no, here's why". In Antigravity you see the same kind of questions one at a time, with the recommended choice marked.

### Example 1: Starting a weekend cake business 🎂

**Input:**

```text
/grill-me I want to sell homemade cakes on weekends to earn some extra money.
```

**First round from the AI:**

```text
❓ Q1 - Customers: Who are you baking for: neighbors and friends,
office lunches, or birthday orders?
➡️ Birthday orders for families nearby: one order, one cake, no waste.

❓ Q2 - Capacity: Should you cap how many cakes you bake per weekend?
➡️ Yes, start with at most 4, so baking stays fun.

❓ Q3 - Hand-over: Should customers pick cakes up from you?
➡️ Yes, pick-up only at first; delivery adds cost and risk.

Fact I checked for you: many countries require you to register
or take a food-safety course before you sell food made at home.
I can't confirm the rules where you live, so I've added it as a
task in the plan.
```

**Your answer:** "1 yes, 2 yes, 3 yes, but I'd like to deliver to my street."

**Next round from the AI:** how many days ahead people must order, how you handle allergies, what happens when you're ill, and how you find your first five customers.

**Output:**

```text
Your plan in short:
- Custom birthday cakes for local families.
- At most 4 cakes per weekend, ordered at least 7 days ahead.
- Pick-up, or delivery on your own street only.
- Each order form lists allergens; nut-free on request only.
- Before the first paid order: check your local rules for
  selling homemade food.
- First customers: a post in the neighborhood group and 3 trial
  cakes for friends in exchange for photos and reviews.

Did I get this right? Confirm, or tell me what to change.
```

**How it helped:** You found the registration question before you sold a single cake, and you set a weekly limit that protects your weekends.

### Example 2: Planning a family trip 🧳

**Input:**

```text
/grill-me Plan a week-long summer holiday for our family of four.
```

**First round from the AI:**

```text
❓ Q1 - Travelers: How old are the children, and does anyone get
car-sick?
➡️ Tell me the ages; car-sickness decides how you travel.

❓ Q2 - Type of place: Should it be a beach holiday?
➡️ Yes, a beach with shallow water suits most young families.

❓ Q3 - Budget: Should you agree on a total budget before you book?
➡️ Yes, and keep 10% aside for surprises.

❓ Q4 - Lessons: What ruined a past holiday that you want to avoid?
➡️ Name one thing; it usually becomes the most useful rule.
```

**Your answer:** "Kids are 6 and 10, the younger one gets car-sick. 2 yes. 3 yes. 4: last year we argued every afternoon about what to do."

**Next round from the AI:** now that car-sickness is known, it asks whether a train ride of up to four hours is fine, whether you want an apartment with a kitchen, and whether each person could pick one activity in advance.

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

**How it helped:** The question about what ruined past trips turned last year's arguments into a simple rule, before anyone started packing.

### Example 3: Switching careers 💼

**Input:**

```text
/grill-me I'm a shop manager and I'm thinking about becoming a nurse.
```

**First round from the AI:**

```text
❓ Q1 - Motivation: Is the main reason that you want work that
feels useful?
➡️ Yes, if that's true; it changes which jobs fit you best.

❓ Q2 - First-hand look: Have you seen the work up close, in a
hospital or care home?
➡️ No? Then do that before you decide anything big.

❓ Q3 - Money: How long could you live on a lower income while
you study?
➡️ Give a number of months; it decides full-time or part-time study.

Fact I checked for you: nursing usually includes night and weekend
shifts. I've added a question about that to the next round.
```

**Your answer:** "1 yes. 2 no, never. 3 about one year, not three."

**Next round from the AI:** whether part-time study while working fits a one-year budget, how night shifts would fit your family life, and whether your experience managing people could lead to a ward or clinic role later.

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
- Matt Pocock: [`mattpocock/skills` on GitHub](https://github.com/mattpocock/skills), including [`skills/productivity/grill-me/SKILL.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)
