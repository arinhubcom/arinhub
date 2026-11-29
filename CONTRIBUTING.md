# Contributing to arinhub

Thanks for taking the time to contribute. Every clear bug report, docs fix, and new page makes this project better.

Repository: [arinhubcom/arinhub](https://github.com/arinhubcom/arinhub).

Target branch: `main`.

Czech version: [`CONTRIBUTING.cs.md`](CONTRIBUTING.cs.md).

## You need an AI agent

You can't bring a change into `main` without an AI coding agent, such as Claude Code.

The agent runs the checks, opens the pull request, and works through the Copilot review. It follows the rules in [`AGENTS.md`](AGENTS.md). You make the decisions and do the merge.

## How a change reaches `main`

Every change takes the same path. The `main` ruleset blocks any other way in; [`GITHUB.md`](GITHUB.md) describes it.

```mermaid
flowchart TD
    A("You describe the change<br/>to the agent") --> B("Agent makes a branch<br/>from origin/main")
    B --> C("Agent makes the change<br/>and runs the checks")
    C --> D{"Do the checks pass?"}
    D -- no --> C
    D -- yes --> E{"Are all open<br/>questions settled?"}
    E -- no --> F("An advisor agent settles them;<br/>you decide what it<br/>leaves open")
    F --> C
    E -- yes --> P("Agent runs simplify and<br/>checks the rules")
    P --> Q("Agent runs code review,<br/>plus security review<br/>if needed, and fixes")
    Q --> R("Agent reviews<br/>its fixes once")
    R --> S{"Does the re-review<br/>find anything?"}
    S -- yes --> T("An advisor agent decides;<br/>the agent applies it")
    T --> G("Agent opens the pull request<br/>as ready for review")
    S -- no --> G
    G --> H("The ruleset asks Copilot<br/>for one review")
    H --> I{"Does Copilot leave<br/>comments?"}
    I -- yes --> J("Agent fixes or declines<br/>each comment, replies,<br/>and resolves fixed threads")
    J --> K{"Did the push change more<br/>than Copilot suggested?"}
    K -- yes --> L("Agent asks Copilot<br/>for a new review")
    L --> I
    K -- no --> M("You resolve the threads<br/>the agent declined")
    I -- no --> M
    M --> N("You merge<br/>into main")
```

1. You describe the change to the agent.
2. The agent makes a branch from the latest `origin/main`.
3. The agent makes the change and runs the checks until they pass.
4. An advisor agent settles each open question; you decide only what it leaves open, before the pull request opens.
5. The agent runs `simplify` and checks the diff against the rules.
6. The agent runs a code review, plus a security review when needed, and fixes each finding.
7. The agent reviews its fixes once. An advisor agent decides each finding of that re-review.
8. The agent opens the pull request as ready for review.
9. The `main` ruleset asks Copilot for one review.
10. The agent replies to each Copilot comment: it fixes it or says why it declines it. It resolves the threads it fixed.
11. The agent asks for a new review after any push beyond Copilot's own suggestions.
12. You resolve the threads the agent declined.
13. You merge the pull request into `main`.

## Development setup

1. Clone the repository.
2. Install [mise](https://mise.jdx.dev/), which runs the pinned Vale version.
3. Download the Vale styles once: `mise x vale@3.29.0 -- vale sync`.
4. Start your AI agent in the repository folder, so it reads `AGENTS.md`.

## Checking your changes

The agent runs these checks before it opens a pull request:

- Pages under `content/` follow [`content/AGENTS.md`](content/AGENTS.md).
- Vale passes on the Markdown files in the root, in `.github/`, and in `content/`.
- Each new fact links its official source.
- `simplify`, a code review, and one review of the fixes run as [`AGENTS.md`](AGENTS.md) describes.

## Reporting issues

Search the existing issues first. For a wrong or unclear page, name the page and quote the part that's wrong. Discuss a large change in an issue before you start.

## Pull requests

Keep each pull request to one change. Fill in the [pull request template](.github/pull_request_template.md): what changed, why, and how it was checked. Settle every open question before the pull request opens, because the automatic Copilot review runs only once.

## Beyond code

Code is only one way to help. You can fix a typo, suggest clearer wording, check a fact against its source, or translate a page.
