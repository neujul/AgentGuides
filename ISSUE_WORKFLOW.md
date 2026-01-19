# Standard Issue Workflow

This workflow is used across projects for consistent issue tracking and execution.

## 1) Always check online issues first
- Before starting any work, list open issues from GitHub.

## 2) Clarify before implementation
- If an issue is unclear, ask questions before making changes.

## 3) One issue at a time
- You choose which issue to work on next.
- I ask for approval before starting each issue.

## 4) Branch + approval + merge
- Create a feature branch for the issue (use `feature/issue-<number>-<short-name>`).
- Implement changes.
- I test as much as possible.
- Before approval, I summarize the change and recommend what you should test.
- Merge only after your approval.
- Close the issue with a brief resolution comment.

## 5) Issue creation standards
- Create a GitHub issue for every user-requested change.
- Ensure issue formatting is correct (Markdown, no literal \n).
- Use body files or here-strings to avoid formatting issues.

## 6) When closing without changes
- Close the issue with comment: "Closing without changes per request."

## How to reuse in other projects
- Copy this file into your project (optional), or just keep it local as the process guide.
- To apply it in a new repo:
  1. Tell me the repo path.
  2. Tell me which issue to work on next.
  3. I will follow this workflow end-to-end.

## Human Usage Guide (Quick Start)
1. Open the GitHub issues page for the repo.
2. Pick the next issue you want done and tell me the issue number.
3. If the issue needs clarification, answer my questions.
4. Review my change summary and run the suggested tests.
5. Approve or request adjustments.
6. After approval, I merge and close the issue.

## When to Open New Issues
- When you want a new feature or fix that isn't already listed.
- When you spot a bug or a usability problem.
- When you want a refactor or a documentation improvement.

## Recommended Issue Content
- Summary
- Current behavior
- Desired behavior
- Rationale
- Acceptance criteria
- Implementation notes
- Testing steps
