<!--
Follow AGENTS.md for the title and the body.
Never retell the diff line by line. Split the pull request when it holds more than one change.
Delete an optional section you leave empty. Delete each HTML comment once you fill its section.
-->

## Summary

<!--
Exactly four bullets, from the reader's view:
- **Symptom:** what readers or contributors could not do, or what was wrong.
- **Cause:** why, in plain words.
- **Fix:** what the pages or rules now do.
- **Also:** side changes a reviewer should know about, or `None`.
No file paths here.
-->

- **Symptom:**
- **Cause:**
- **Fix:**
- **Also:**

## Changes

<!--
One `- **Topic:** what now happens` bullet per topic, never per file.
Move a change that does not serve the Summary to another pull request.
-->

## Watch out

<!--
Pitfalls the diff does not show. Write one `- **<file or area>:** <pitfall>` bullet each.
Write `- Nothing beyond the diff.` when there is none.
-->

## Reviews

<!--
One bullet per review that AGENTS.md asks for, in its order. Say what it found and what you changed.
- **simplify:**
- **Rules check:** the diff against AGENTS.md and content/AGENTS.md.
- **code-review:**
- **security-review:** or why it did not run.
- **Re-review of fixes:**
-->

## Decisions

<!--
Optional. One `- **<question>:** <decision and reason>` bullet each:
advisor verdicts, declined findings, alternatives rejected.
-->

## Tests

<!--
Use only these labels, in this order. Drop the empty ones:
- **Vale:** the command and its result.
- **Mermaid:** each changed diagram renders.
- **Links:** each new or changed link resolves.
- **Manual:** where you checked and what you saw.
- **Not run:** what was not checked, and why.
- **Test scenario:** the walk result, or `not applicable: <reason>`.
-->

## Checklist

<!--
Merge gates. Tick an item only with its evidence. Tick a gate that does not apply as `not applicable: <reason>`.
With no linked issue, gates 1 and 3 do not apply.
-->

- [ ] Issue checklist fully met
  - Check: each linked issue's `## Checklist`. It passes when each item is ticked or moved to a follow-up issue.
- [ ] Copilot review resolved
  - Check: the Copilot threads. It passes when Copilot posted its latest review, each thread has a reply, and fixed threads are resolved. After a handover with no review, the person decides.
- [ ] Test scenario walked by local agent, all pass
  - Check: each linked issue's Test scenario. It does not apply when the issue has none.
- [ ] Human review approved or not needed
  - Check: the human reviews. It passes when no reviewer still requests changes and each thread has a reply.

Once all four are ticked, the person who merges acts on each declined thread. Then they merge.

## GH

<!--
One bullet per issue: `- Closes #N`, `- Part of #N`, or `- No linked issue`.
-->
