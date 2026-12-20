Day 009 from memory - Stash: put unfinished work in a drawer
Date - 20/12/2026

1. The commands I remember, in order (no looking)
   1. git status — check modified, staged, and untracked files before shelving work.
   2. git stash push -m "<wip note>" — save tracked changes onto the stash stack with a clear label.
   3. git stash — quick shorthand to stash tracked modifications and clean the working tree.
   4. git stash -u — include untracked files (such as new drafts) in the stash.
   5. git stash -a — include ignored files too when debugging build artifacts (use carefully).
   6. git stash list — inspect every saved entry with its stash@{n} index and branch context.
   7. git stash show -p stash@{0} — review the exact diff inside the top stash before restoring.
   8. git stash apply — copy stash@{0} back into the working tree while keeping it on the stack.
   9. git stash pop — apply stash@{0} and drop it from the stack once it lands cleanly.
   10. git stash branch <branch-name> stash@{0} — spin a stash off into a new branch to resolve conflicts safely.
   11. git stash drop stash@{0} — remove a single outdated stash entry.
   12. git stash clear — wipe the entire stash stack when you are sure nothing is needed.

2. After checking with Day 009 in the Hub

   Missed - Any course-specific flags, `git stash --staged` examples, or exact Day 009 hub phrasing not in my initial recall (confirm once Day 009 is open).
   Wrong - Assuming bare `git stash` captures untracked files or creates a normal branch commit; right version: bare `git stash` only shelves tracked changes (`-u` is needed for untracked files), and stash entries are stored as special commit-like objects under `refs/stash` rather than advancing `main`.
   Why it matters - Stashed changes live in Git's internal object/ref store (`stash@{n}`), not in your working folder or branch history, so separating tracked vs. untracked WIP and verifying with `git stash list` prevents accidental data loss.
