---
name: pr-review-workflow
description: Reviewing a dd-trace-java PR — run /code-review, re-resolve line numbers at the head SHA before posting, then post one COMMENT review in English with only the relevant findings.
type: working-style
---

1. Run `/code-review <PR number>`. It runs in the background. Relay the findings to the user in Spanish, ranked, and say they were not verified by hand.
2. **Do not trust the line numbers it reports.** On PR #14084, the lines it gave were line positions in the `gh pr diff` output, not file lines (e.g. 971/1110 for code that sits at about 454/820 in the file). Before commenting, find the real line at the PR head:
   `gh api "repos/DataDog/dd-trace-java/contents/<path>?ref=<headRefOid>" -H "Accept: application/vnd.github.raw" | grep -n <anchor>`.
   The line must be inside a diff hunk on the `RIGHT` side.
3. Post only after the user agrees. Use **one** review with `event: COMMENT`, never approve or request changes. Write it in English, and include only the findings worth discussing. Pre-existing issues are labelled as such. Leave out minor nits. Use `gh api -X POST repos/DataDog/dd-trace-java/pulls/<n>/reviews --input <json>` (heredoc JSON with `commit_id`, `comments[].path/line/side`).

See the global entry on PR review threads via `gh api` for replying to existing threads.
