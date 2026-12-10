Week 02 review in git-daily-practice
Date - 10/12/2026

The Week - Conflicts and the stash

1. Week summary
   1. Day 007 - Create a merge conflict and solve it - I can deliberately trigger a merge conflict between branches, read `<<<<<<<`, `=======`, and `>>>>>>>` blocks accurately, combine or select the required lines, strip out every conflict marker line, stage the resolved file, and complete the merge commit cleanly.
   2. Day 008 - Cancel a merge, or take one side - I can safely back out of an in-progress merge using `git merge --abort` or resolve a conflicted file using a single side (`--ours` or `--theirs`) and verify a clean working tree with `git status`.
   3. Day 009 - Stash: put unfinished work in a drawer - I can move modified tracked changes off the working directory into the stash stack (`git stash` / `git stash push`), switch branches or pull updates without friction, and bring those changes back later.
   4. Day 010 - Stash with names, new files and backups - I can name stashes with `git stash push -m "<message>"`, include untracked files with `-u` (or `--include-untracked`) or ignored files too with `-a` (`--all`), inspect entries via `git stash list` and `git stash show -p`, and safely branch or back up stashes before popping or dropping.

2. Self-check answers (no notes first, then check and correct)
   1. What do the three marker lines <<<<<<<, ======= and >>>>>>> separate?
      -> First attempt: They mark where the current branch's changes start, divide the current side from the incoming side, and mark where the incoming branch's changes end.
      -> After checking: `<<<<<<< HEAD` (or the current branch/commit label) marks the start of the current (`--ours`) side's changes, `=======` separates the current side from the incoming (`--theirs`) side, and `>>>>>>> <branch-or-commit>` marks the end of the incoming side's changes. (If `merge.conflictStyle` is `diff3` or `zdiff3`, a `||||||| merged common ancestors` section also appears before `=======` showing the shared base.) All marker lines must be deleted before staging and committing.
   2. During a merge on main, which branch is --ours and which is --theirs?
      -> First attempt: `--ours` is `main` (the branch I am currently checked out on and merging into) and `--theirs` is the incoming branch being merged in.
      -> After checking: Confirmed — while checked out on `main` running `git merge <branch>`, `--ours` is the current target branch (`main`) and `--theirs` is the incoming branch being merged in. (Remember that during `git rebase`, those roles flip because the upstream branch becomes `--ours` and your rebased commits are applied as `--theirs`.)
   3. After git stash, where is your change: in the working folder, in a commit, or somewhere else?
      -> First attempt: Somewhere else — stored in Git's stash stack (`refs/stash`, implemented as stash commit objects) rather than remaining in the working folder or becoming a regular commit on the current branch.
      -> After checking: Confirmed — `git stash` saves modified tracked changes (and staged changes, unless `--keep-index` is passed) into stash commit objects referenced by `refs/stash` (`stash@{0}`, `stash@{1}`, etc.) and resets the working tree and index back to `HEAD`. They are not in your working folder or on your branch's main commit line until applied/committed.
   4. Which option makes git stash include brand new (untracked) files?
      -> First attempt: `-u` or `--include-untracked`.
      -> After checking: Confirmed — `git stash -u` or `git stash --include-untracked` (for example `git stash push -u -m "<message>"`) includes untracked files. Passing `-a` or `--all` includes both untracked files and `.gitignore`d files.
   5. What is the difference between git stash apply and git stash pop?
      -> First attempt: `git stash apply` restores the stashed changes while keeping the stash entry in the list, whereas `git stash pop` restores the changes and removes that stash entry if the apply succeeds.
      -> After checking: Confirmed — `git stash apply [stash@{n}]` reapplies the stash changes without deleting the entry from the stash list (useful for testing or applying to multiple branches), whereas `git stash pop [stash@{n}]` reapplies the changes and drops the stash entry automatically only when the apply completes cleanly without conflicts.
   6. How do you safely finish a conflicted merge after editing markers, and how do you cancel it instead?
      -> First attempt: After removing all conflict markers and verifying the code, stage with `git add <file>` and finish with `git commit` (or `git merge --continue`); to cancel the merge completely, run `git merge --abort`.
      -> After checking: Confirmed — after resolving every conflict block and deleting all `<<<<<<<`, `=======`, and `>>>>>>>` lines, stage each resolved file with `git add <file>`, confirm no unmerged paths remain in `git status`, and complete the merge commit with `git commit` (or `git merge --continue`). To cancel and return to the pre-merge state, run `git merge --abort`.

3. Mistakes and fixes
   1. Mistake - Ran `git merge` or `git stash` with unverified changes or left conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in a file before staging and committing | Fix - Checked `git status` and `git diff`, resolved every conflict cleanly, deleted all conflict marker lines, ran `git add <file>` and `git commit` (or ran `git merge --abort` to reset back to before the merge).
   2. Mistake - Popped or dropped a stash entry before inspecting its contents or keeping a safe backup first | Fix - Inspected `git stash list` and `git stash show -p stash@{n}` first, used `git stash apply stash@{n}` before dropping, or ran `git stash branch <branch-name> stash@{n}` to create a clean branch from the stash as a backup.

4. Plan for week 03 - The undo toolbox
   1. Practise safe vs. destructive undo commands in order (`git restore`, `git revert`, and `git reset --soft` / `--mixed` / `--hard`) in a test setup while running `git status` and `git log --oneline --decorate` after every step.
   2. Eliminate mix-ups between `git restore` (working tree / index), `git revert` (new inverse commit safe for shared history), and `git reset` (moving branch pointer, where `--hard` discards uncommitted working tree and index changes).
