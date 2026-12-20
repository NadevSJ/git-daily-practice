Day 014 from memory - Amend: fix your last commit
Date - 20/12/2026

1. The commands I remember, in order (no looking)
   1. git status — check working tree and staged changes before amending.
   2. git log -n 3 --oneline — confirm the current HEAD commit hash and message.
   3. git add <file> — stage the forgotten or fixed file into the index.
   4. git commit --amend -m "<new message>" — replace the last commit with a new snapshot and message.
   5. git commit --amend --no-edit — fold staged fixes into the last commit while keeping its message.
   6. git show --stat HEAD — verify the amended commit's files and summary.
   7. git push --force-with-lease — safely update the remote branch if it was already pushed and nobody else moved it.
   8. git reflog -n 5 — keep the old pre-amend commit hash in sight in case I need to recover.
   9. git diff --stat HEAD~1 HEAD — double-check what changed between the previous commit and the amended HEAD.
   10. git log --oneline -5 — confirm the final linear commit history.

2. After checking with Day 014 in the Hub

   Missed - Any exact Day 014 hub-specific flags, editor-based `git commit --amend` steps, or course aliases not in my recall list (verify once Day 014 is open).
   Wrong - Treating `git commit --amend` as an in-place edit of the existing commit instead of creating a new commit object; right version: `git commit --amend` replaces `HEAD` with a new commit containing the updated tree, metadata, and hash.
   Why it matters - Amending rewrites history and changes the commit hash, so you should only amend local or unshared commits and use `git push --force-with-lease` (never blind `--force`) if it already reached `origin`.
