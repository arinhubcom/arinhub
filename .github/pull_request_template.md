<!--
Title: a Conventional Commit, for example `docs: add the grill-me guide`.
The body says what changed, why, and how you checked it; never retell the diff line by line.
Keep the body a one-pager; when a filled template is longer, split the pull request.
Keep secrets, email addresses, and local paths out of the body (AGENTS.md).
Update the body after each later push, so it still matches the change.
-->

## Summary

<!--
Exactly four bullets, from the reader's view:
- **Symptom:** what readers or contributors could not do, or what was wrong.
- **Cause:** why, in plain words.
- **Fix:** what the pages or rules now do.
- **Also:** side changes a reviewer should know about.
No file paths here.
-->

- **Symptom:**
- **Cause:**
- **Fix:**
- **Also:**

## Changes

<!--
One `- **Topic:** what now happens` bullet per topic, never per file.
A change that does not serve the Summary belongs in another pull request.
-->

## Watch out

<!--
Pitfalls the diff does not show, one `- **<file or area>:** <pitfall>` bullet each.
Write `- Nothing beyond the diff.` when there is none.
-->

## Reviews

<!--
One bullet per review that AGENTS.md asks for, in its order: what it found and what you changed.
- **simplify:**
- **Rules check:** the diff against AGENTS.md and content/AGENTS.md.
- **code-review:**
- **security-review:** or why it did not run.
- **Re-review of fixes:**
-->

## Decisions

<!--
Optional; delete the section when empty. One `- **<question>:** <decision and reason>` bullet each:
advisor verdicts, declined findings, alternatives rejected.
-->

## Tests

<!--
Use only these labels, in this order, and drop the empty ones:
- **Vale:** the command and its result.
- **Mermaid:** each changed diagram renders.
- **Links:** each new or changed link resolves.
- **Manual:** where you checked and what you saw.
- **Not run:** what was not checked, and why.
- **Test scenario:** the walk result, or `not applicable: <reason>`.
-->

## Checklist

<!--
Merge gates. Tick an item only with its evidence; tick a gate that does not apply as `not applicable: <reason>`.
When all four are ticked and no `- [ ]` item is open, a person can merge.
-->

- [ ] Issue checklist fully met
  - Check: each linked issue's `## Checklist`; passes when every item is ticked, or moved to a linked issue
- [ ] Copilot review resolved
  - Check: this pull request's Copilot threads; passes when each has a reply, fixed ones are resolved and declined ones answered
- [ ] Test scenario walked by local agent, all pass
  - Check: each linked issue's Test scenario; not applicable when the issue has none
- [ ] Human review approved or not needed
  - Check: this pull request's human reviews; passes when approved with each thread answered

## TODO

<!--
Work left on this pull request, one `- [ ] <outcome>` per item; delete the section when nothing is left.
-->

## GH

<!--
One bullet per issue: `- Closes #N`, `- Part of #N`, or `- No linked issue`.
-->

## Open questions

<!--
Optional; always the last section; delete the section when empty.
Settle each question before you open the pull request, as AGENTS.md says.
-->
