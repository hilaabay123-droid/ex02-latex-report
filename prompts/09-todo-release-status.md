# 2026-11-26

## Original prompt

````text
Update TODO.md in the GitHub repository hilaabay123-droid/ex02-latex-report. Save my prompts for this task in prompts/ and push the changes to main.

0. Request access if blocked
   - If your environment blocks a required GitHub operation, such as clone, pull, or push, use the available approval mechanism to ask me to authorize that operation. Tell me which command is blocked and why it needs access.
   - If GitHub authentication is missing or the account does not have write access, ask me to sign in through GitHub's normal authentication flow or to confirm that my account has write access to this repository, as appropriate. Do not ask me to paste a password or token into the chat.
   - If you cannot request approval from your environment, tell me exactly what I need to approve or run in my regular PowerShell window. Wait for my response, then resume from the blocked step.

1. Clone or update the repository
   - If you are already in a checkout of this repository, use it. If an ex02-latex-report folder exists, verify that its origin points to the correct repository and use it.
   - Otherwise, run:
     gh repo clone hilaabay123-droid/ex02-latex-report
     cd ex02-latex-report
   - Confirm that the working tree is clean, the current branch is main, and there are no unpushed local commits. Then run:
     git pull --ff-only origin main
   - If any of these checks fail, stop and report the issue. Preserve existing local work.

2. Save my prompts
   - Inspect prompts/ and follow its naming conventions. Create a Markdown file with the next available number, such as prompts/09-todo-release-status.md if 09 is available.
   - Save this full prompt under a dated heading. Append any follow-up instructions I send for this task in chronological order, preserving their wording and language. Redact any credentials or access tokens before saving.
   - Update the prompt index if one exists.

3. Update TODO.md
   - Add a short "Release status" table near the top with the columns Task ID, Status, and Evidence. Use relative links to the relevant files or reports.
   - Review the unchecked tasks for the LaTeX template, figures, chapters, and README. Mark a task complete only when the evidence supports its acceptance check. If the deliverable exists but the check is unverified, record that distinction and leave the check open.
   - Split T10.3 into T10.3a for publishing main.pdf and T10.3b for creating a release tag. Check each status independently. If there is no release tag, leave that task open.
   - Correct outdated chapter filenames throughout TODO.md. For example, replace 08-financials.tex with 08-finance.tex. Preserve the other task IDs and leave unverified human checks open.

4. Verify, commit, and push
   - Check the relative links, review the diff, and run git diff --check.
   - Stage only TODO.md, the new prompt file, and the prompt index if updated.
   - Commit with the message "Update TODO release status and document prompts".
   - Run git push origin main. Do not force-push or create a tag.
   - Verify that the commit reached remote main. Report the commit hash, GitHub links to the updated TODO.md and prompt file, and a short summary of which tasks were closed and which remain open. If the push fails, report the exact error and whether the commit exists locally.
````

## Follow-up 1

```text
I signed in to GitHub. Please continue from the clone step
```

## Follow-up 2

```text
The clone succeeded. The repository is at C:\biu01\HW2\ex02-latex-report. Please continue with the original task
```

## Follow-up 3

```text
Pull succeeded
```
