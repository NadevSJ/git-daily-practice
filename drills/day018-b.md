Day 009 from memory - Stash: put unfinished work in a drawer
Date - 20/12/2026

1. The commands I remember, in order (no looking)
   1. git status — check modified and untracked files before stashing.
   2. git stash push -m "<wip note>" — save tracked changes onto the stash stack and clean the working tree.
   3. git stash -u — include untracked files in the stash when a new file is not yet staged.
   4. git stash list — see all saved stashes with their stash@{n} indexes and messages.
   5. git stash show -p stash@{0} — inspect the exact patch inside the top stash before applying it.
   6. git stash apply — copy the top stash back into the working tree while keeping it in the stack.
   7. git stash pop — apply the top stash and drop it from the stack once clean.
   8. git stash branch <branch-name> stash@{0} — turn a stash into a dedicated branch if it conflicts with current work.
   9. git stash drop stash@{0} — delete a single outdated stash entry.
   10. git stash clear — wipe every saved stash entry (use with caution).

2. After checking with Day 009 in the Hub

   Missed - Any exact Day 009 hub aliases, short forms (like bare git stash), or course-specific examples not in my recall list (confirm once Day 009 is open).
   Wrong - Assuming plain git stash saves untracked files or behaves like a commit; right version: plain git stash only shelves tracked changes (use -u for untracked files), and stash entries live in Git's ref/object store under refs/stash, not on a branch commit.
   Why it matters - Stashed changes sit in Git's internal stash storage (commit-like objects referenced by stash@{n}, not in your working folder or branch history), so knowing what is tracked vs. untracked prevents lost WIP or accidental drops.
