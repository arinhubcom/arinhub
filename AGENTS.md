# Repository rules

These rules apply to every change here. People and AI agents follow them alike.

The `main` ruleset enforces part of them: it blocks direct pushes, needs a pull request with every thread resolved, and requests a Copilot review.

## Changes go through pull requests

- Make each change on its own branch from the latest `origin/main`; never commit or push to `main`.
- Keep each pull request to one change.
- Leave the merge to a person; an AI agent never merges into `main`.

## Before each commit and pull request

- Follow [`content/AGENTS.md`](content/AGENTS.md) for every change under `content/`, including its checks before each commit.
- Run Vale on a changed root `AGENTS.md` too: `mise x vale@3.29.0 -- vale AGENTS.md`.
- Check each new fact in its official source, and link that source.
- Read your whole diff (`git diff origin/main...HEAD`) and fix what you find.
- Keep secrets, email addresses, and local paths out of every file and the pull request text.
- Write each commit message and the pull request title as a [Conventional Commit](https://www.conventionalcommits.org/), such as `docs: add the grill-me guide`.

## Open the pull request

- Open the pull request as ready for review; Copilot skips drafts unless "Review draft pull requests" is on.
- Say in the pull request what changed, why, and how you checked it.
- Check the Copilot request right after you open it: `gh pr view <number> --json reviewRequests,reviews`.
- Request a Copilot review if Copilot is in neither list: `gh pr edit <number> --add-reviewer @copilot`.

## Resolve the Copilot review

- Treat the review as done when Copilot has posted it and every Copilot comment has a reply.
- Reply to each Copilot comment: fix it in the same pull request, or say why you decline it.
- Resolve each thread you fixed with `gh api graphql` and the `resolveReviewThread` mutation.
- Leave a declined thread open; the person who merges resolves it or asks for a change.
- Request a new Copilot review after any push that changes more than the lines a comment pointed to.
- Hand the pull request to a person with a comment when no Copilot review arrives within 30 minutes.

## Sources

- [GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)
- [Configuring code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)
