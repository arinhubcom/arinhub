---
title: "Grill me: let your AI interview you before it starts work"
description: "The grill-me skill turns a loose idea into clear decisions. This guide explains what it is, how to start it in Claude Code, Antigravity, and other AI tools, and shows three everyday examples."
tags: ["skills", "antigravity", "matt", "interview"]
lastUpdated: 2026-11-29
sidebar:
  label: "🔥 Skill: Grill me"
  order: 1
---

You ask an AI for help. It answers fast, sounds sure, and gets it wrong, because it never asked what you meant. The `grill-me` skill, a saved set of instructions for your AI, flips that. Before the AI does anything, it interviews you until your idea is clear. This guide is for you if you've never heard of it.

> **Have you ever got a perfect answer to the wrong question?**
> Grill me stops that before it starts.

## A quick taste

You type your idea after the command:

```text
/grill-me I want to sell homemade cakes on weekends to earn some extra money.
```

The AI answers with questions like this one, each with its own suggestion:

```text
❓ Q1 - Customers: Should you bake mainly birthday cakes ordered
by families nearby?
➡️ Yes: one order, one cake, nothing goes to waste.
```

You reply `1 yes`, or you push back. A few rounds later, you have a plan you chose yourself. Example 1 below shows the whole session.

## In one minute

| | Question | Short answer |
|---|---|---|
| 🤔 | What is it? | A skill that makes the AI ask *you* questions before it acts. |
| 🎯 | What do I get? | Clear decisions, fewer wrong turns, and a plan you can defend. |
| ⌨️ | How do I start it? | Type `/grill-me` followed by your idea. |
| 🧑‍🍳 | Is it only for programmers? | No. It works for business ideas, writing, trips, and life decisions. |
| 🔁 | How does it ask? | In rounds: every question it can ask now, each with a suggested answer. |
| 🛑 | When does it stop? | When nothing is open and you confirm it understood you. |

## What "grilling" means

To "grill" someone is to ask them many hard questions, like a reporter would. Here that works for you. Each question finds a decision you hadn't made yet, so the AI doesn't have to guess it.

Normally the AI works like this:

```mermaid
flowchart LR
    A("You: a vague<br/>request") --> B("AI guesses<br/>what you mean")
    B --> C("Fast answer,<br/>often off target")
    C --> D("You explain<br/>again and again")
    D --> B
```

With `grill-me`, the order changes: the AI asks first, and you decide. [How a session works](#how-a-session-works) shows the steps.

## Where it comes from

**Matt Pocock** created the skill. He publishes it with related skills in his open [`mattpocock/skills`](https://github.com/mattpocock/skills) repository, a shared folder of files on GitHub. He explains it on [AI Hero](https://www.aihero.dev/skills-grill-me).

Google built its own version into Antigravity, its AI app for building software. This guide follows the original; [If you use Antigravity](#if-you-use-antigravity) lists what's different there.

## How a session works

```mermaid
flowchart TD
    S("You type<br/>/grill-me + your idea") --> E("AI looks up<br/>facts it can find")
    E --> Q("AI asks a round<br/>of questions")
    Q --> A("You answer, push back<br/>or say I don't know")
    A --> O{"Any open<br/>questions left?"}
    O -- "yes" --> Q
    O -- "no" --> C("You confirm the AI<br/>understood you")
    C --> R("You leave with<br/>a clear idea")
```

1. **You start it.** The AI never starts `grill-me` by itself.
2. **It looks up facts.** Facts are the AI's job; decisions are yours.
3. **It asks a round.** Every question it can ask now, numbered, each with a suggested answer.
4. **You answer.** Agree, push back, or say "I don't know."
5. **It checks with you.** When nothing is open, you confirm it understood you. Nothing is saved.

Why this order works: the AI asks only what it can ask *now*. It won't ask about the shop sign before you've decided to open a shop.

## How to start it

| Where | What to do |
|---|---|
| 🤖 Claude Code | Install once: `claude plugin install mattpocock-skills@claude-plugins-official`. Then type `/mattpocock-skills:grill-me`. |
| 🧰 Other AI tools | Run `npx skills@latest add mattpocock/skills`, pick `grill-me` and `grilling`, then type `/grill-me`. |
| 🚀 Antigravity | Nothing to install; see [If you use Antigravity](#if-you-use-antigravity). |

Claude Code is Anthropic's AI assistant. It puts a plugin's name in front of the plugin's skills, so the command is longer there. A plugin is an add-on that installs skills. `npx` is a command that downloads and runs a small helper program.

Prefer one question at a time in Claude Code? The original's docs suggest adding this line to your global `CLAUDE.md`. That's a file of standing instructions Claude Code reads in every project:

```text
When grilling, ask one question at a time.
```

`grill-me` hands its work to a second skill, `grilling`, so install both. Once installed, `grilling` can also start by itself. That happens when you ask the AI to stress-test your thinking or use the word `grill`.

## When to use it, and when not

| Situation | Use grill-me? |
|---|---|
| 💡 You have an idea but haven't thought it through | ✅ Yes, this is its main purpose |
| ⚖️ You must choose between several options | ✅ Yes |
| 🧱 A big or risky change you can't easily undo | ✅ Yes |
| 🕳️ You want someone to find the holes in your plan | ✅ Yes |
| 📋 You already know exactly what you want, in detail | ❌ No, just ask for it |
| 🎨 "How should it look?" or "How should it feel?" | ❌ No, make a quick sketch first, then come back |
| 🏔️ A huge project with hundreds of decisions | ⚠️ Split it into smaller pieces, then grill each one |

## Tips for a good session

| Tip | Why |
|---|---|
| 🗣️ Push back | If you answer "agreed" to everything, the AI made the decisions, not you. |
| 🤷 Say "I don't know" | It's a real answer, and better than a guess presented as a fact. |
| 🆕 Start in a fresh conversation | Old messages can steer the questions the wrong way. |
| 🗺️ Keep plan mode off | In plan mode the AI rushes to write a plan instead of asking. |
| 🧠 Use the best model you have | The model, the AI's "brain," decides how good the questions are. |
| 🔢 Count rounds, not questions | Forty questions in four rounds is a normal session. |

You know it's working when you disagree at least once and end up somewhere you didn't expect. At the end, you could explain each decision to someone who wasn't there.

## Three everyday examples

These conversations are shortened. Each question is worded so "yes" accepts the suggestion after the ➡️ arrow. So you can reply by number, for example `1 yes, 2 no, here's why`.

### Example 1: starting a weekend cake business 🎂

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

**Next round from the AI:** it reports the rules for your town and asks if you'll meet them before the first paid order. Now that Q1 is settled, it also asks about pick-up or delivery, how early people must order, allergies, and first customers.

**Your answer:** orders 7 days ahead, pick-up or delivery on your own street, and allergens listed on the order form, with nut-free only on request. For first customers, a post in the neighborhood group and 3 trial cakes for friends.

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
  cakes for friends.

Did I get this right? Confirm, or tell me what to change.
```

**How it helped:** you learned the local rules before you sold a single cake, and you set a weekly limit that protects your weekends.

### Example 2: planning a family trip 🧳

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

**Next round from the AI:** because of the car-sickness, it asks whether you'll go by train. Because the children are 6 and 10, it asks about a shallow beach and an apartment with a kitchen.

**Your answer:** yes to all three.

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

**How it helped:** one question turned last year's afternoon arguments into a simple rule, before anyone started packing.

### Example 3: switching careers 💼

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

**Next round from the AI:** with a one-year limit, it asks whether part-time study fits while you keep working. It also asks whether your experience managing people could lead to a ward or clinic role later.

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

**How it helped:** instead of a big leap on a hunch, you got three small, safe steps that show if nursing suits you.

## If you use Antigravity

Antigravity is Google's AI app for building software. It also comes as a command-line tool, which you use by typing in a terminal window. It also comes as editor extensions, add-ons for code editors. Its `/grill-me` command is built in, so there's nothing to install.

| What | In Antigravity |
|---|---|
| ❓ Questions | One at a time, on a card with a few answer choices. |
| ⭐ Suggestion | The best choice comes first, marked **(Recommended)**. |
| 🔍 Looking things up | It reads your project first and asks only what the files can't answer. |
| 🛑 The end | No confirmation step; it goes straight on with your task. |
| 🗺️ Planning | Type `/plan /grill-me` and your task: first the interview, then a plan to approve. |
| 🔐 Permissions | Your usual permissions apply, so it may ask before it runs anything. |

In the app, choose an answer or write your own, then **Submit** or **Skip**. Close the card (X) to stop. In the command-line tool, pick with the arrow keys and Enter, or type a number. Choose **Write-in…** for your own answer, or press Esc to skip. With no task, `/grill-me` looks around your project and asks what you want to work on.

## Words you'll meet

| Word | Meaning |
|---|---|
| 🚀 Antigravity | Google's AI app for building software, also as a command-line tool and editor extensions. |
| 🤖 Claude Code | Anthropic's AI assistant for the terminal or an editor; it can work on your files. |
| 📄 `CLAUDE.md` | Instructions Claude Code reads at start; the global `~/.claude/CLAUDE.md` covers every project. |
| 💻 Command-line tool | A program you use by typing commands in a terminal instead of clicking. |
| 🧠 Model | The AI "brain" behind a tool; some are stronger than others. |
| 📦 `npx` | A command that downloads and runs a small helper program. |
| 🗺️ Plan mode | A setting where the AI writes a plan first instead of acting. |
| 🔌 Plugin | An add-on that installs one or more skills into your AI tool. |
| 📁 Repository | A folder of files with a tracked history, usually shared on GitHub. |
| 🧩 Skill | Saved instructions that teach an AI assistant one job, such as interviewing you. |
| ⌨️ Slash command | A word starting with `/`, such as `/grill-me`, that starts a skill or command. |

## Sources

- Google Antigravity documentation: [`/grill-me` command](https://antigravity.google/docs/commands/grill-me/), checked 2026-11-28
- AI Hero: [`grill-me` skill](https://www.aihero.dev/skills-grill-me), checked 2026-11-28
- Matt Pocock: [`mattpocock/skills` on GitHub](https://github.com/mattpocock/skills), including [`grill-me/SKILL.md`](https://github.com/mattpocock/skills/blob/fcf0071560d32913c9d4f820e0d7ca467c881619/skills/productivity/grill-me/SKILL.md) at commit `fcf0071` and the [`grilling/SKILL.md`](https://github.com/mattpocock/skills/blob/7739eaed7f8f3915437a8def198a6d0d7206dbc7/skills/productivity/grilling/SKILL.md) at commit `7739eae`, which it hands the work to; checked 2026-11-28
- Claude Code docs: [overview](https://code.claude.com/docs/en/overview), [`CLAUDE.md` memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), and [plugins](https://code.claude.com/docs/en/plugins), checked 2026-11-28
- npm docs: [`npx`](https://docs.npmjs.com/cli/commands/npx), checked 2026-11-28
