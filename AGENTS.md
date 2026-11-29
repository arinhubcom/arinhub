# Repository rules

These rules apply to every change here. People and AI agents follow them alike.

The `main` ruleset enforces some of them. It blocks direct pushes, needs a pull request with all threads resolved, and asks Copilot for a review. [`GITHUB.md`](GITHUB.md) describes it.

## Changes go through pull requests

- Make each change on its own branch from the latest `origin/main`; never commit or push to `main`.
- Keep each pull request to one change.
- Leave the merge to a person; an AI agent never merges into `main`.
- Merge only after the latest Copilot review is done, as "Resolve the Copilot review" defines it.
- Let the person decide alone when a pull request was handed over because no Copilot review came.

## Before each commit and pull request

- Follow [`content/AGENTS.md`](content/AGENTS.md) for every change under `content/`, including its checks before each commit.
- Run Vale on changed Markdown files in the root and in `.github/` too: `mise x vale@3.29.0 -- vale sync` once, then `mise x vale@3.29.0 -- vale *.md .github/*.md`.
- Check each new fact in its official source, and link that source.
- Read your whole diff (`git diff origin/main...HEAD`) and fix what you find.
- Keep secrets, email addresses, and local paths out of every file and the pull request text.
- Write each commit message and the pull request title as a [Conventional Commit](https://www.conventionalcommits.org/), such as `docs: add the grill-me guide`.

## Review before you open the pull request

- Run each review below as a skill if your agent has it. If not, start a subagent with the same task and diff range.
- Run `simplify` first and alone on the whole branch diff (`origin/main...HEAD`); keep the fixes it makes.
- Check the diff against every rule in this file and in `content/AGENTS.md`.
- Run `code-review` at medium effort on the whole branch diff, without automatic fixes, and fix each finding.
- Run `security-review` as well when the change touches secrets, permissions, GitHub settings, or workflows.
- Review only your fixes once more, from the reviewed commit to `HEAD`; run this re-review once per pull request.
- Ask an advisor agent to decide a technical choice, a finding you want to defer, and each finding from the re-review.
- List each review in the pull request: what it found and what you changed.

## Open the pull request

- Settle every open question before you open the pull request. Opening it starts the one Copilot review the ruleset asks for.
- Ask an advisor agent to settle each open question before you ask the person.
- Ask the person only what the advisor leaves open, with your agent's question tool, such as `AskUserQuestion` in Claude Code.
- Put the open questions in your reply and stop if you have no question tool; never open the pull request.
- Finish the change first, so few pushes come after that review.
- Open the pull request as ready for review; the ruleset's automatic Copilot review skips drafts.
- Fill in each required section of the [pull request template](.github/pull_request_template.md), so it says what changed, why, and how you checked it.
- Update the pull request text after each later push, so it still matches the change.
- Wait for the Copilot review the `main` ruleset asks for; do not request one yourself meanwhile.
- Check for it with `gh pr view <number> --json reviews`; its login starts with `copilot-pull-request-reviewer`.
- Request a Copilot review only if none comes within 10 minutes of the pull request going ready: `gh pr edit <number> --add-reviewer @copilot`.

## Resolve the Copilot review

- Treat the review as done when Copilot has posted its latest review and each of its comments has a reply.
- Reply to each Copilot comment: fix it in the same pull request, or say why you decline it.
- Resolve each thread you fixed with `gh api graphql` and the `resolveReviewThread` mutation.
- Leave a declined thread open; the person who merges resolves it or asks for a change.
- Ask Copilot for a new review after each push that follows its review, unless the push only applies its own suggestions.
- Hand the pull request to a person, with a comment, if no Copilot review comes within 30 minutes of your last request.

## Sources

- [GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)
- [Configuring code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)
