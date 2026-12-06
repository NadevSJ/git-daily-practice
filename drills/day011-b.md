Day 003 from memory - Merge commits and the history graph
Date - 27/11/2026

1. The commands I remember, in order (no looking)
   1. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest changes from `origin/main` before starting.
   2. `git switch -c lab/day003-merge` - Creates a new branch named `lab/day003-merge` from the current `main` commit and switches onto it right away (`-c` = create).
   3. `echo "feature work" > lab/day003-feature.txt` - Writes `"feature work"` into `lab/day003-feature.txt` (`>` creates the file if missing, or replaces whatever was inside).
   4. `git add lab/day003-feature.txt` - Puts the current version of `lab/day003-feature.txt` into the staging area, ready for the next commit snapshot.
   5. `git commit -m "feat(lab): add feature file for merge practice"` - Saves the staged feature file as a commit on `lab/day003-merge`.
   6. `git switch main` - Moves back onto the `main` branch.
   7. `echo "main update" > lab/day003-main.txt && git add lab/day003-main.txt && git commit -m "feat(lab): add main file so branches diverge"` - Adds a separate commit on `main` after the branch split so both branches have true parallel history instead of a straight line.
   8. `git merge lab/day003-merge --no-edit` - Merges `lab/day003-merge` into `main` using the default merge commit message without opening the editor (`--no-edit`), creating a two-parent merge commit.
   9. `git status` - Confirms the working tree is completely clean on `main` after the merge finishes.
   10. `cat lab/day003-feature.txt` - Prints the contents of `lab/day003-feature.txt` on `main` to verify the feature branch file landed properly.
   11. `git log --oneline --graph -6` - Prints the latest 6 commits in compact one-line format (`--oneline`) with branch lines drawn on the left (`--graph`) showing where `lab/day003-merge` split off and rejoined `main`.
   12. `git branch -d lab/day003-merge` - Safely deletes the local `lab/day003-merge` branch (`-d`) now that its commits are merged into `main`.

2. Recall question (no looking)

   Question - When does Git make a merge commit and when does it fast-forward?

   Answer - Git performs a **fast-forward** when `main` has received zero new commits since the feature branch split off—there is a straight linear path from `main` to the branch tip, so Git simply slides the `main` pointer forward without creating a new commit. Git creates a **merge commit** (with two parents) when both `main` and the feature branch have new commits since their common ancestor (or when forced with `--no-ff`), tying both diverged histories back together.

3. After checking with Day 003 in the Hub

   Missed - In my initial recall pass, I remembered the main branch-merge-graph sequence cleanly, but I almost forgot to include `git status` and `cat lab/day003-feature.txt` to verify the merged state on `main`, and I nearly left out the `--no-edit` flag on `git merge lab/day003-merge --no-edit`.

   Wrong - At first I wrote `git log --graph --oneline -5` instead of `git log --oneline --graph -6`, and I initially described a merge commit as having one parent instead of **two parent commits** (one pointing to `main` and one pointing to `lab/day003-merge`).

   Why it matters - Reading `--oneline --graph` and knowing the difference between a linear fast-forward and a two-parent merge commit makes it effortless to trace when a feature branched off, what work happened in parallel, and when it landed on `main`.
