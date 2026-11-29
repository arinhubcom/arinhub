# Repository rules

These rules apply to every change here. People and AI agents follow them alike. Pages under `content/` also follow [`content/AGENTS.md`](content/AGENTS.md).

## Changes go through pull requests

- Make each change on its own branch from the latest `origin/main`; never commit or push to `main`.
- Bring a change into `main` only through a pull request that Copilot has reviewed.
- Keep each pull request to one change, so a reviewer reads one thing at a time.

## Before you open a pull request

- Check each changed page under `content/` with the rules and checks in [`content/AGENTS.md`](content/AGENTS.md).
- Check each new fact in its official source, and link that source.
- Read your whole diff (`git diff origin/main...HEAD`) and fix what you find.
- Keep secrets, email addresses, and local paths out of every file and the pull request text.
- Write each commit message and the pull request title as a [Conventional Commit](https://www.conventionalcommits.org/), such as `docs: add the grill-me guide`.

## Open the pull request

- Open the pull request ready for review, not as a draft; Copilot skips drafts unless "Review draft pull requests" is on.
- Say in the pull request what changed, why, and how you checked it.
- Ask Copilot for a review if none starts on its own: `gh pr edit <number> --add-reviewer @copilot`.

## Resolve the Copilot review

- Wait for the Copilot review to finish before anyone merges the pull request.
- Reply to each Copilot comment: fix it in the same pull request, or say why you decline it.
- Resolve each thread you fixed; leave a declined thread open for a person to decide.
- Ask Copilot for a new review with the same command after a large fix; it reviews a pull request only once by default.
- Leave the merge to a person; an AI agent never merges into `main`.

## Sources

- [GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review)
- [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)
- [Configuring automatic code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/configure-automatic-review)
