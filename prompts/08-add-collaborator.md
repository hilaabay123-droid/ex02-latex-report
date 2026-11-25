Save this prompt to prompts/08-add-collaborator.md, then execute it.
Add my teammate Shirel Giladi as a collaborator with write (push) access:
gh api -X PUT repos/hilaabay123-droid/ex02-latex-report/collaborators/ShirelGiladi -f permission=push
Then confirm the invitation was sent (gh api repos/hilaabay123-droid/ex02-latex-report/invitations).
Commit and push the prompt file.
