Week 02 review in git-daily-practice
Date - 10/12/2026

The Week - Conflicts and the stash

1. Week summary
   1. Day 007 - Create a merge conflict and solve it - I can deliberately trigger a merge conflict between branches, inspect `<<<<<<<`, `=======`, and `>>>>>>>` blocks cleanly, merge or select the exact code needed, strip out every conflict marker line, stage the file, and finish the merge commit without leaving stray markers behind.
   2. Day 008 - Cancel a merge, or take one side - I can safely back out of a mid-merge mess using `git merge --abort` or resolve a conflicted file decisively using `--ours` or `--theirs` (`git checkout --ours <file>` / `git checkout --theirs <file>` or `git restore --source=...`) and verify a clean `git status`.
   3. Day 009 - Stash: put unfinished work in a drawer - I can park half-finished tracked changes off the working tree with `git stash` / `git stash push`, switch branches or pull upstream updates with a clean working directory, and restore the saved work later via `git stash apply` or `git stash pop`.
   4. Day 010 - Stash with names, new files and backups - I can create labeled stashes (`git stash push -m "<message>"`), capture brand-new untracked files (`git stash push -u` / `--include-untracked`) or even ignored files (`-a` / `--all`), inspect entries with `git stash list` and `git stash show -p`, and create safe branches or backup copies (`git stash branch <name>`) before dropping or popping anything.

2. Self-check answers (no notes first, then check and correct)
   1. What do the three marker lines <<<<<<<, ======= and >>>>>>> separate?
      -> First attempt: They split my current side's changes from the incoming side's changes and show where the conflict block ends.
      -> After checking: `<<<<<<< HEAD` (or the current branch/commit label) marks the start of the current (`--ours`) side's lines, `=======` acts as the divider between the current side and the incoming side, and `>>>>>>> <branch-or-commit>` marks the end of the incoming (`--theirs`) side's lines. (If `merge.conflictStyle` is `diff3` or `zdiff3`, a `||||||| merged common ancestors` section also appears before `=======` showing the shared base.) Every conflict marker line must be removed before staging and committing, and the surrounding code must be verified so logic and syntax stay valid.
   2. During a merge on main, which branch is --ours and which is --theirs?
      -> First attempt: `--ours` is `main` (the branch I am currently on and merging into) and `--theirs` is the other branch being merged into `main`.
      -> After checking: Confirmed — when you are checked out on `main` and run `git merge <feature-branch>`, `--ours` refers to the branch currently checked out (`main`, target of the merge) and `--theirs` refers to `<feature-branch>` (the incoming branch being merged in). Keep in mind that during `git rebase`, Git flips those roles because the upstream branch becomes the base (`--ours`) and your rebased commits are replayed as `--theirs`.
   3. After git stash, where is your change: in the working folder, in a commit, or somewhere else?
      -> First attempt: Somewhere else — stored in Git's stash stack (`refs/stash`) rather than sitting in the active working directory or recorded as a regular commit on the current branch's history.
      -> After checking: Confirmed — `git stash` packages your modified tracked files (and staged changes, unless `--keep-index` is used) into stash commit object(s) referenced by `refs/stash` (and `stash@{0}`, `stash@{1}`, etc. in the stash reflog), then resets your working tree and index back to match `HEAD`. They are not in your normal working folder anymore and not part of your branch's main commit chain unless applied/committed.
   4. Which option makes git stash include brand new (untracked) files?
      -> First attempt: `-u` or `--include-untracked`.
      -> After checking: Confirmed — `git stash -u` or `git stash --include-untracked` (commonly used as `git stash push -u -m "<message>"`) stashes untracked files alongside tracked modifications. If you also want ignored files (like build artifacts or `.gitignore`d files) included, `-a` or `--all` covers both untracked and ignored files.

3. Mistakes and fixes
   1. Mistake - Attempted a merge or stash with unverified edits or left conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) in a file before staging and committing | Fix - Checked `git status` and `git diff` to locate every conflict, resolved each block intentionally, deleted all marker lines (`<<<<<<<`, `=======`, `>>>>>>>`, and any base markers), ran `git add <file>` and `git commit` (or ran `git merge --abort` to return cleanly to the pre-merge state).
   2. Mistake - Popped or dropped a stash entry without checking what was inside or keeping a backup first, risking lost context or clashing edits | Fix - Inspected `git stash list` and `git stash show -p stash@{n}` first, used `git stash apply stash@{n}` to test restoring without immediately deleting the entry, or created a dedicated branch from the stash via `git stash branch <branch-name> stash@{n}` as a clean backup before dropping or popping.

4. Plan for week 03 - The undo toolbox
   1. Practise the full undo progression in controlled test commits—comparing `git restore` (discarding working tree edits or unstaging from the index), `git revert` (creating a new commit that reverses an earlier commit safely without rewriting shared history), and `git reset` (`--soft`, `--mixed`, and `--hard`)—while running `git status` and `git log --oneline --decorate` after every single command.
   2. Eliminate mix-ups between `git restore` vs. `git reset` vs. `git revert`, especially remembering that `git reset --hard` permanently discards uncommitted working tree and index changes and that history rewrites (`reset` on pushed branches) behave very differently from `git revert`.
