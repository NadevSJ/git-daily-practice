Day 007 from memory - Create a merge conflict and solve it
Date - 06/12/2026

1. The commands I remember, in order (no looking)
   1. `echo "color = blue" > lab/day007.txt` - Writes `"color = blue"` into `lab/day007.txt` (`>` creates the file if missing, or replaces whatever was inside).
   2. `git add lab/day007.txt && git commit -m "feat(lab): add settings file for conflict practice"` - Stages `lab/day007.txt` and saves the starting baseline commit on `main`.
   3. `git switch -c lab/day007-conflict` - Creates the feature branch `lab/day007-conflict` from the current `main` commit and switches onto it right away (`-c` = create).
   4. `echo "color = green" > lab/day007.txt && git commit -am "feat(lab): change color to green on the branch"` - Overwrites line 1 with `"color = green"` on the branch and stages + commits the tracked file in one step (`-am`).
   5. `git switch main` - Moves back onto `main` so I can make a competing edit on the exact same line.
   6. `echo "color = red" > lab/day007.txt && git commit -am "feat(lab): change color to red on main"` - Overwrites line 1 with `"color = red"` on `main` and commits it, creating a true two-way divergence from the common ancestor.
   7. `git merge lab/day007-conflict` - Attempts to merge `lab/day007-conflict` into `main`, automatically pausing in `(main|MERGING)` state with `CONFLICT (content): Merge conflict in lab/day007.txt`.
   8. `git status` - Confirms the paused merge state and lists `lab/day007.txt` under `Unmerged paths: both modified`.
   9. `code lab/day007.txt` - Opens the conflicted file in VS Code so I can remove the `<<<<<<<`, `=======`, and `>>>>>>>` markers and keep the final clean value (`color = green` or `color = red`).
   10. `git add lab/day007.txt && git commit -m "fix(lab): resolve merge conflict in day007.txt"` - Staging the cleaned file tells Git the conflict is resolved, and committing records the two-parent merge commit.
   11. `cat lab/day007.txt && git log --oneline --graph -5 && git branch -d lab/day007-conflict` - Verifies the clean file contents, confirms the branching/merging diamond in the commit graph, and safely deletes the merged branch (`-d`).

2. Recall question (no looking)

   Question - What do the three marker lines `<<<<<<<`, `=======` and `>>>>>>>` separate?

   Answer - `<<<<<<< HEAD` marks the start of my current branch's block (`main`, `"ours"`), `=======` acts as the divider line between the two competing versions, and `>>>>>>> lab/day007-conflict` marks the end of the incoming branch's block (`"theirs"`). Everything between `<<<<<<<` and `=======` is my current branch; everything between `=======` and `>>>>>>>` is the branch being merged in.

3. After checking with Day 007 in the Hub

   Missed - Remembered every single command in sequence, including `git status` during the paused merge, `git log --oneline --graph -5` to verify the diamond history, and `git branch -d lab/day007-conflict` for cleanup.
   Wrong - None—every flag (`-c`, `-am`, `--oneline --graph`, `-d`), state transition (`main` -> `lab/day007-conflict` -> `main` -> `main|MERGING`), and conflict marker role matched Day 7 cleanly.
   Why it matters - Knowing that a merge conflict is simply Git pausing to let a human choose between `<<<<<<< HEAD` and `>>>>>>> branch` turns scary conflict errors into a routine, predictable 3-step workflow: edit markers out, `git add`, and `git commit`.
