Day 003 from memory - Merge commits and the history graph
Date - 27/11/2026

1. The commands I remember, in order (no looking)
   1. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest changes from `origin/main` before starting.
   2. `git switch -c lab/day003-merge` - Creates a new branch named `lab/day003-merge` from the current `main` commit and switches onto it right away (`-c` = create).
   3. `echo "feature work" > lab/day003-feature.txt` - Writes `"feature work"` into `lab/day003-feature.txt` (`>` creates the file if missing, or overwrites existing content).
   4. `git add lab/day003-feature.txt` - Stages `lab/day003-feature.txt` into the index ready for the next commit snapshot.
   5. `git commit -m "feat(lab): add feature file for merge practice"` - Saves the staged feature file as a commit on `lab/day003-merge`.
   6. `git switch main` - Switches back onto the `main` branch.
   7. `echo "main update" > lab/day003-main.txt && git add lab/day003-main.txt && git commit -m "feat(lab): add main file so branches diverge"` - Adds a separate commit on `main` after the branch split so `main` and `lab/day003-merge` have true parallel history.
   8. `git merge lab/day003-merge --no-edit` - Merges `lab/day003-merge` into `main` using the default merge commit message without opening the editor (`--no-edit`), creating a two-parent merge commit.
   9. `git log --oneline --graph -6` - Prints the latest 6 commits in compact one-line format (`--oneline`) with ASCII branch lines on the left (`--graph`) showing where the branch split and rejoined.
   10. `git branch -d lab/day003-merge` - Safely deletes the local `lab/day003-merge` branch (`-d`) after its commits have been merged into `main`.

2. Recall question (no looking)

   Question - When does Git make a merge commit and when does it fast-forward?

   Answer - Git performs a **fast-forward** when `main` has received zero new commits since the feature branch split off—there is a straight linear path from `main` to the branch tip, so Git simply moves the `main` pointer forward without creating a new commit. Git creates a **merge commit** (with two parents) when both `main` and the feature branch have new commits since their common ancestor (or when forced with `--no-ff`), tying both diverged histories back together.

3. After checking with Day 003 in the Hub

   Missed - In my first recall pass, I remembered the core merge and graph commands cleanly, but I almost forgot to explicitly mention the `--no-edit` flag on `git merge lab/day003-merge --no-edit` and why a separate commit on `main` is needed to prevent a simple fast-forward.

   Wrong - At first I wrote `git log --graph --oneline -5` instead of `git log --oneline --graph -6`, and I initially described a merge commit as having one parent instead of **two parent commits** (one from `main` and one from `lab/day003-merge`).

   Why it matters - Reading `--oneline --graph` and knowing the difference between a linear fast-forward and a two-parent merge commit makes it effortless to trace when a feature branched off, what work happened in parallel, and when it landed on `main`.
