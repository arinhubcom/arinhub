# GitHub settings

This page records how this repository is set up on GitHub: the ruleset that guards `main` and how Copilot code review works with it. The working rules for people and AI agents are in [`AGENTS.md`](AGENTS.md).

## The `main` ruleset

A repository ruleset named `main` (ID `28331950`) guards the default branch. It was created on 2026-11-29 and is active.

| Setting | Value | Effect |
| ------- | ----- | ------ |
| Target | Default branch (`~DEFAULT_BRANCH`) | Applies to `main` |
| Bypass list | Empty | Nobody can skip the rules, admins included |
| `deletion` | On | Nobody can delete `main` |
| `non_fast_forward` | On | Nobody can force push to `main` |
| `pull_request` | 0 approvals | Changes reach `main` only through a pull request |
| `required_review_thread_resolution` | `true` | A pull request merges only when every review thread is resolved |
| `copilot_code_review` | On | Copilot is asked to review each new pull request |
| `review_on_push` | `false` | Copilot does not review later pushes on its own |
| `review_draft_pull_requests` | `false` | The automatic review skips draft pull requests |

GitHub also turned on `require_extra_approval_for_unattributed_changes`, which is on by default and in public preview. When Copilot opens a pull request that isn't attributed to a person, the ruleset needs one more approval than configured. The setting has no effect when a ruleset needs zero approvals, so it changes nothing here.

To see or change the ruleset:

- Open **Settings > Rules > Rulesets > main** on GitHub.
- Read it with `gh api repos/arinhubcom/arinhub/rulesets/28331950`.
- Read the rules that apply to `main` with `gh api repos/arinhubcom/arinhub/rules/branches/main`.

## Copilot code review

Copilot code review is an AI review that GitHub runs on a pull request. In this repository, the `main` ruleset asks for it.

- **When it runs:** once, when a pull request opens as ready for review. Later pushes get no review unless someone asks again.
- **Why only once:** each review uses Copilot quota, so `review_on_push` stays off to keep the cost low.
- **What it posts:** a review with the state `COMMENTED`. It may hold inline comments or none. It never approves, so it does not count toward approvals.
- **What it sees:** each review records the commit it read in `commit_id`. A review asked for on one commit does not cover later commits.
- **Its login:** `copilot-pull-request-reviewer[bot]` in the REST API, and `copilot-pull-request-reviewer` in `gh pr view`.
- **How to ask again:** run `gh pr edit <number> --add-reviewer @copilot`. The same command asks for a first review or a new one.

What GitHub does not enforce:

- GitHub does not wait for the Copilot review before a merge. If Copilot has not posted yet, there are no threads, so the thread rule passes.
- GitHub does not check that Copilot saw the latest commit.

`AGENTS.md` covers both gaps with rules: settle open questions before you open the pull request, wait for the review, answer every comment, and ask again after later pushes.

What we saw on pull requests #3 and #4:

- The review came about 3 to 4 minutes after the pull request opened.
- `gh pr view <number> --json reviewRequests` was empty on pull request #4 one minute after it opened, and stayed empty after each request. It does not show whether Copilot was asked.

## Sources

- [REST API endpoints for rules](https://docs.github.com/en/rest/repos/rules)
- [GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review)
- [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review)
- [Configuring code review by GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review)
- [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
