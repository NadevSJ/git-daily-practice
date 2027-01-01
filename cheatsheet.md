# My Git Cheatsheet

Day 1 – Day 20 in `git-daily-practice`  
Started: 18/11/2026 | Updated: 06/12/2026  
Quick notes on the commands I actually used so I don't have to guess later.

---

## Day 1 — Branches: a safe copy to try things

1. `git switch -c lab/day001-branches` - Creates a new branch named `lab/day001-branches` and switches to it right away (`-c` = create)
2. `git branch` - Lists local branches; the `*` shows which branch I'm currently on
3. `echo "Line written on a branch" > lab/day001.txt` - Creates `lab/day001.txt` with that line inside (or overwrites it if it's already there)
4. `git add lab/day001.txt` - Stages `lab/day001.txt` so it gets included in the next commit
5. `git commit -m "feat(lab): add first file on a branch"` - Saves the staged change to the branch history with that commit message
6. `git switch main` - Switches back over to the `main` branch
7. `ls lab` - Lists the files and folders inside the `lab` directory
8. `git merge lab/day001-branches` - Merges `lab/day001-branches` into the current branch (`main`), bringing those changes in
9. `git branch -d lab/day001-branches` - Deletes the local `lab/day001-branches` branch after it has been merged

---

## Day 2 — Your first pull request

10. `git pull` - Pulls the latest changes from the remote branch into my local branch
11. `git switch -c lab/day002-pull-request` - Creates a fresh feature branch for the pull request workflow and switches to it
12. `echo "My first pull request" > lab/day002.txt` - Creates `lab/day002.txt` with the starting text for the PR practice
13. `git push -u origin lab/day002-pull-request` - Pushes the new local branch up to GitHub (`origin`) and sets upstream tracking (`-u`)
14. `echo "Updated after my own review" >> lab/day002.txt` - Appends (`>>`) a new line to `lab/day002.txt` without wiping what's already there
15. `git commit -am "feat(lab): update file after self review"` - Stages tracked file changes and commits them in one step (`-am`)
16. `git push` - Pushes new commits on the current tracked branch to GitHub (updating the open PR)
17. `git switch main` - Switches back to `main` after merging the PR on GitHub
18. `git branch -d lab/day002-pull-request` - Removes the local feature branch once its PR is merged into `main`
19. `git fetch --prune` - Syncs remote-tracking refs and cleans up local references to branches already deleted on GitHub
20. `echo "Merged through a pull request" >> lab/day002.txt` - Appends a note to `lab/day002.txt` after pulling the merged changes into `main`
21. `git log --oneline -8` - Shows the last 8 commits as compact single lines (hash + message)

---

## Day 3 — Merge commits and the history graph

22. `git switch -c lab/day003-merge` - Creates the branch `lab/day003-merge` (`-c` = create) from the commit you are on, and moves you onto it
23. `echo "feature work" > lab/day003-feature.txt` - Writes `"feature work"` into `lab/day003-feature.txt` (`>` creates the file, or replaces what it had)
24. `git add lab/day003-feature.txt` - Puts the current version of `lab/day003-feature.txt` into the staging area, the box for your next commit
25. `git commit -m "feat(lab): add feature file for merge practice"` - Saves what is staged as a commit with the message `"feat(lab): add feature file for merge practice"`
26. `git switch main` - Moves you onto the `main` branch
27. `git merge lab/day003-merge --no-edit` - Brings the commits of the branch `lab/day003-merge` into the branch you are on
28. `git log --oneline --graph -6` - Shows the history: one line per commit (short ID and message), branch lines drawn on the left, showing where branches split and join, only the latest 6 commits
29. `git branch -d lab/day003-merge` - Deletes the branch name `lab/day003-merge` on your laptop

---

## Week 01 project — one feature, the way a team ships it

30. `git add .` - Stages every new, changed or deleted file in this folder and the folders below it
31. `git commit -m "feat(week01): add about page"` - Saves what is staged as a commit with the message `"feat(week01): add about page"`
32. `git push -u origin feat/about-page` - Uploads the branch `feat/about-page` and its commits to GitHub (`origin` is the name of your GitHub copy)
33. `git switch main` - Moves you onto the `main` branch
34. `git pull` - Downloads new commits from GitHub and adds them to your current branch
35. `git branch -d feat/about-page` - Deletes the branch name `feat/about-page` on your laptop
36. `git push` - Uploads your local commits on the current branch to GitHub

---

## Day 6 — Week 1 review: Branches and pull requests

37. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote changes before starting
38. `mkdir -p notes && code notes/week01-review.md` - Creates the `notes` folder if needed (`-p`) and opens `notes/week01-review.md` in VS Code
39. `git add notes/week01-review.md && git commit -m "docs(review): week 01 summary"` - Stages and commits the Week 1 summary in `notes/week01-review.md`
40. `git add notes/week01-review.md && git commit -m "docs(review): answer the week 01 self-check questions"` - Stages and commits the memory-recall answers to the self-check questions
41. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code so Week 1 commands can be grouped cleanly without duplicates
42. `git add cheatsheet.md && git commit -m "docs(cheatsheet): tidy week 01 commands"` - Stages and commits the cleaned-up cheatsheet
43. `git add notes/week01-review.md && git commit -m "docs(review): week 01 mistakes and fixes"` - Stages and commits the logged mistakes and fixes for Week 1
44. `git add notes/week01-review.md && git commit -m "docs(review): plan week 02"` - Stages and commits the Week 2 goals covering merge conflicts and `git stash`
45. `echo "- Day 006: week 1 review" >> log.md && git add log.md && git commit -m "chore(log): complete day 006"` - Appends today's completion line to `log.md`, stages it, and commits it
46. `git push` - Pushes all local commits on the current branch up to GitHub so today's contribution shows on your profile graph

---

## Day 7 — Create a merge conflict and solve it

47. `echo "color = blue" > lab/day007.txt` - Writes `"color = blue"` into `lab/day007.txt` (`>` creates the file, or replaces what it had)
48. `git add lab/day007.txt` - Puts the current version of `lab/day007.txt` into the staging area, the box for your next commit
49. `git commit -m "feat(lab): add settings file for conflict practice"` - Saves what is staged as a commit with the message `"feat(lab): add settings file for conflict practice"`
50. `git switch -c lab/day007-conflict` - Creates the branch `lab/day007-conflict` (`-c` = create) from the commit you are on, and moves you onto it
51. `git commit -am "feat(lab): change color to green on the branch"` - Stages every changed tracked file and commits it in one step (`-am`) with the message `"feat(lab): change color to green on the branch"`
52. `git switch main` - Moves you onto the `main` branch
53. `git merge lab/day007-conflict` - Brings the commits of the branch `lab/day007-conflict` into the branch you are on (pausing with a conflict when both sides edit the same line)
54. `git status` - Tells you which branch you are on and lists files in three groups: staged (green, will go into the next commit), changed but not staged (red) and untracked (new files Git does not know yet)
55. `cat lab/day007.txt` - Prints the whole content of `lab/day007.txt` in the terminal (including `<<<<<<<`, `=======`, and `>>>>>>>` conflict markers when conflicted)
56. `git log --oneline --graph -5` - Shows the history: one line per commit (short ID and message), branch lines drawn on the left, showing where branches split and join, only the latest 5 commits
57. `git branch -d lab/day007-conflict` - Deletes the branch name `lab/day007-conflict` on your laptop

---

## Day 8 — Cancel a merge, or take one side

58. `echo "size = small" > lab/day008.txt` - Writes `"size = small"` into `lab/day008.txt` (`>` creates the file if missing or overwrites existing content)
59. `git add lab/day008.txt` - Puts the current version of `lab/day008.txt` into the staging area, the box for your next commit
60. `git commit -m "feat(lab): add size setting"` - Saves what is staged as a commit with the message `"feat(lab): add size setting"`
61. `git switch -c lab/day008-sides` - Creates the branch `lab/day008-sides` (`-c` = create) from the commit you are on, and moves you onto it
62. `git commit -am "feat(lab): set size to large on the branch"` - Stages every changed tracked file and commits it in one step (`-am`) with the message `"feat(lab): set size to large on the branch"`
63. `git switch main` - Moves you onto the `main` branch
64. `git merge lab/day008-sides` - Brings the commits of the branch `lab/day008-sides` into the branch you are on (stopping on conflict when both branches modified `lab/day008.txt`)
65. `git merge --abort` - Stops a merge that hit a conflict and puts everything back the way it was before the merge
66. `git status` - Tells you which branch you are on and lists files in three groups: staged (green, will go into the next commit), changed but not staged (red) and untracked (new files Git does not know yet)
67. `git restore --theirs lab/day008.txt` - Fills `lab/day008.txt` with the version from the branch you are bringing in (`--theirs`), dropping your side of the conflict (`--ours` keeps your current branch side)
68. `cat lab/day008.txt` - Prints the whole content of `lab/day008.txt` in the terminal
69. `git branch -d lab/day008-sides` - Deletes the branch name `lab/day008-sides` on your laptop

---

## Day 9 — Stash: put unfinished work in a drawer

70. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote changes before starting
71. `echo "draft line 1" > lab/day009.txt && git add lab/day009.txt && git commit -m "feat(lab): start a draft file"` - Creates `lab/day009.txt` with `"draft line 1"`, stages it, and saves the initial draft commit
72. `echo "half-finished idea" >> lab/day009.txt` - Appends (`>>`) `"half-finished idea"` to `lab/day009.txt` without committing it
73. `git status` - Shows the current branch and lists modified tracked files not yet staged
74. `git stash` - Saves uncommitted changes on tracked files onto the stash stack and cleans the working directory back to `HEAD`
75. `git status` - Confirms the working tree is clean after stashing
76. `cat lab/day009.txt` - Prints `lab/day009.txt` showing only `"draft line 1"` while the half-finished line is stashed away
77. `echo "urgent fix" > lab/day009-urgent.txt && git add lab/day009-urgent.txt && git commit -m "fix(lab): add the urgent fix first"` - Creates, stages, and commits the urgent fix file cleanly on its own
78. `git stash list` - Lists saved stashes on the stack, with the newest entry at `stash@{0}`
79. `git stash pop` - Applies the newest stash (`stash@{0}`) back to the working directory and drops it from the stash stack
80. `git commit -am "feat(lab): finish the idea from the stash"` - Stages tracked file modifications and commits the completed draft change in one step (`-am`)
81. `mkdir -p notes && code notes/day009.md` - Creates the `notes` directory if missing (`-p`) and opens `notes/day009.md` in VS Code
82. `git add notes/day009.md && git commit -m "docs(notes): day 009 - Stash"` - Stages and commits today's reflection notes
83. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code to record Day 9 commands
84. `git add cheatsheet.md && git commit -m "docs(cheatsheet): add day 009 commands"` - Stages and commits the updated cheatsheet
85. `echo "- Day 009: Stash" >> log.md && git add log.md && git commit -m "chore(log): complete day 009"` - Appends Day 9 to `log.md`, stages it, and commits the log entry
86. `git push` - Pushes all local commits on the branch to GitHub so the contribution graph updates

---

## Day 10 — Stash with names, new files and backups

87. `echo "base" > lab/day010.txt` - Writes `"base"` into `lab/day010.txt` (`>` creates the file, or replaces what it had)
88. `git add lab/day010.txt` - Puts the current version of `lab/day010.txt` into the staging area, the box for your next commit
89. `git commit -m "feat(lab): add base file for stash options"` - Saves what is staged as a commit with the message `"feat(lab): add base file for stash options"`
90. `echo "tracked change" >> lab/day010.txt` - Adds the line `"tracked change"` to the end of `lab/day010.txt` (`>>` keeps what is there)
91. `git stash` - Takes your uncommitted changes to tracked files, saves them on a shelf, and makes your folder clean again
92. `git status -s` - Lists each changed file on one line with a two-letter code: `??` new and not tracked, `A` added, `M` modified, `D` deleted
93. `git stash pop` - Puts the newest stash back into your files and removes it from the shelf
94. `git stash push -u -m "day 010: both files"` - Shelves your changes, including new untracked files (`-u` / `--include-untracked`), with a label (`-m`) so you know what it was
95. `git stash list` - Lists your stashes, newest as `stash@{0}`
96. `git stash show -p` - Shows the full changes (`-p` = patch) saved in the newest stash
97. `git stash apply` - Puts the newest stash back into your files but keeps it on the shelf too
98. `git add lab/day010.txt lab/day010-new.txt` - Puts the current version of `lab/day010.txt` and `lab/day010-new.txt` into the staging area, the box for your next commit
99. `git stash drop` - Deletes the newest stash from the shelf
100.  `echo "pop removes the stash, apply keeps it" > lab/day010-rule.txt` - Writes the rule `"pop removes the stash, apply keeps it"` into `lab/day010-rule.txt` (`>` creates the file, or replaces what it had)

---

## Day 11 — Memory drill day: zero-look recall & speed round

101. `mkdir -p drills && code drills/day011-a.md` - Creates the `drills` folder if needed (`-p`) and opens `drills/day011-a.md` in VS Code to recall Day 7 merge conflict commands from memory
102. `git add drills/day011-a.md && git commit -m "docs(drill): write the day 007 commands from memory"` - Stages and commits the initial zero-look recall of Day 7 commands and conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
103. `git add drills/day011-a.md && git commit -m "fix(drill): correct my day 007 notes"` - Stages and commits the corrected Day 7 recall notes after checking against the reference
104. `code drills/day011-b.md` - Opens `drills/day011-b.md` in VS Code to recall Day 3 merge commit and history graph commands from memory
105. `git add drills/day011-b.md && git commit -m "docs(drill): write the day 003 commands from memory"` - Stages and commits the initial zero-look recall of Day 3 commands, `--no-edit`, and fast-forward vs. merge commit behavior
106. `git add drills/day011-b.md && git commit -m "fix(drill): correct my day 003 notes"` - Stages and commits the corrected Day 3 recall notes after checking against the reference
107. `git switch -c drill/day011` - Creates and switches to the `drill/day011` branch for the timed speed round
108. `echo "speed drill complete" > drills/day011-speed.txt && git add drills/day011-speed.txt && git commit -m "feat(drill): speed round day 011"` - Creates, stages, and commits the speed-round drill file on `drill/day011`
109. `git switch main && git merge drill/day011 --no-edit && git branch -d drill/day011` - Switches back to `main`, merges `drill/day011`, and deletes the merged drill branch in under 3 minutes
110. `echo "- Day 011: memory drill" >> log.md && git add log.md && git commit -m "chore(log): complete day 011"` - Appends Day 11 to `log.md`, stages it, and commits the completion line
111. `git push` - Pushes all Day 11 commits up to `origin/main` so every contribution appears on GitHub

---

## Day 12 — Week 02 mini-project: two people, one file

112. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote changes before starting the mini-project
113. `mkdir -p projects/week02` - Creates the `projects/week02` directory for the Week 02 mini-project files
114. `git add . && git commit -m "feat(week02): add menu file"` - Stages and commits the initial 3-dish `projects/week02/menu.txt` baseline on `main`
115. `git switch -c feat/menu-prices` - Creates and switches to `feat/menu-prices` to add prices to every dish on a separate branch
116. `git add . && git commit -m "feat(week02): add prices on the branch"` - Stages and commits the priced menu items on `feat/menu-prices`
117. `git switch main` - Switches back to `main` to make a competing edit on dish 2 (`2. Lasagna`)
118. `git add . && git commit -m "feat(week02): replace second dish on main"` - Commits the updated dish 2 on `main` so `main` and `feat/menu-prices` diverge on the same line
119. `git merge feat/menu-prices` - Merges `feat/menu-prices` into `main`, pausing on a merge conflict where both branches edited dish 2
120. `git add . && git commit -m "fix(week02): resolve menu conflict"` - Stages the resolved `projects/week02/menu.txt` (keeping the new dish with its price and no conflict markers) and commits the merge resolution
121. `git branch -d feat/menu-prices` - Safely deletes the local `feat/menu-prices` branch after merging into `main`
122. `git stash push -m "week02: fourth dish draft"` - Shelves the uncommitted 4th dish edit in `projects/week02/menu.txt` with a descriptive label so the working tree is clean
123. `git add . && git commit -m "feat(week02): add opening hours"` - Stages and commits `projects/week02/opening-hours.txt` while the 4th dish draft is stashed
124. `git stash pop && git add . && git commit -m "feat(week02): add the fourth dish from the stash"` - Restores the stashed 4th dish draft, removes it from the stash stack, adds its price, and commits it
125. `mkdir -p notes && code notes/week02-project.md && git add notes/week02-project.md && git commit -m "docs(notes): week 02 project notes"` - Opens `notes/week02-project.md` in VS Code to document what was built, commands needed, and lessons learned, then stages and commits it

---

## Day 13 — Week 2 review: Conflicts and the stash

126. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote changes before starting the Week 2 review
127. `mkdir -p notes && code notes/week02-review.md` - Creates the `notes` folder if needed (`-p`) and opens `notes/week02-review.md` in VS Code
128. `git add notes/week02-review.md && git commit -m "docs(review): week 02 summary"` - Stages and commits the Week 2 summary covering merge conflicts and `git stash` in `notes/week02-review.md`
129. `git add notes/week02-review.md && git commit -m "docs(review): answer the week 02 self-check questions"` - Stages and commits the no-notes self-check answers and verified corrections for Week 2
130. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code to organize Week 2 commands cleanly without duplicates
131. `git add cheatsheet.md && git commit -m "docs(cheatsheet): tidy week 02 commands"` - Stages and commits the tidied Week 2 cheatsheet entries
132. `git add notes/week02-review.md && git commit -m "docs(review): week 02 mistakes and fixes"` - Stages and commits the logged mistakes and exact recovery commands from Week 2
133. `git add notes/week02-review.md && git commit -m "docs(review): plan week 03"` - Stages and commits the Week 3 plan for "The undo toolbox"
134. `echo "- Day 013: week 2 review" >> log.md && git add log.md && git commit -m "chore(log): complete day 013"` - Appends Day 13 to `log.md`, stages it, and commits the completion line
135. `git push` - Pushes all Week 2 review commits up to `origin/main` so today's contribution appears on GitHub

---

## Day 14 — Amend: fix your last commit

136. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote changes before starting
137. `echo "first version" > lab/day014.txt && git add lab/day014.txt && git commit -m "feat(lab): add amend pratice file"` - Creates `lab/day014.txt` with `"first version"`, stages it, and commits it with a typo in the message on purpose (`pratice`) to fix with amend
138. `git commit --amend -m "feat(lab): add amend practice file"` - Replaces the last commit with a new one that has the corrected message (`--amend` rewrites the latest commit, so it gets a new hash)
139. `git log --oneline -1` - Shows only the latest commit on one line (short hash + message) to check that the message is fixed
140. `echo "helper" > lab/day014-helper.txt` - Writes `"helper"` into `lab/day014-helper.txt`, the file that was "forgotten" in the last commit (`>` creates the file, or replaces what it had)
141. `git add lab/day014-helper.txt && git commit --amend --no-edit` - Stages the forgotten file and adds it to the last commit, keeping the same message (`--no-edit` = don't open the editor or change the message)
142. `git show --stat --oneline HEAD` - Shows the latest commit (`HEAD`) on one line plus the list of files it changed with line counts (`--stat`), proving both `day014.txt` and `day014-helper.txt` are in one commit
143. `echo "second version" >> lab/day014.txt && git commit -am "feat(lab): update amend practice file"` - Appends (`>>`) `"second version"` to `lab/day014.txt`, then stages and commits the tracked change in one step (`-am`) as a normal new commit
144. `echo "amend only before you push" > lab/day014-rule.txt && git add lab/day014-rule.txt && git commit -m "docs(lab): write the amend rule"` - Writes the rule into a new file, stages it (`git add` is needed because `-a` skips untracked files), and commits it
145. `mkdir -p notes && code notes/day014.md` - Creates the `notes` folder if needed (`-p`) and opens `notes/day014.md` in VS Code
146. `git add notes/day014.md && git commit -m "docs(notes): day 014 - Amend"` - Stages and commits today's notes, including why the hash changes after an amend
147. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code to record Day 14 commands
148. `git add cheatsheet.md && git commit -m "docs(cheatsheet): add day 014 commands"` - Stages and commits the updated cheatsheet
149. `echo "- Day 014: Amend" >> log.md && git add log.md && git commit -m "chore(log): complete day 014"` - Appends Day 14 to `log.md`, stages it, and commits the completion line
150. `git push` - Pushes all Day 14 commits up to `origin/main` so today's contribution appears on GitHub (the amended commit was never pushed before, so a normal push works)

---

## Day 15 — Revert: undo a commit that is already pushed

151. `echo "good line" > lab/day015.txt` - Writes `"good line"` into `lab/day015.txt` (`>` creates the file, or replaces what it had)
152. `git add lab/day015.txt` - Puts the current version of `lab/day015.txt` into the staging area, the box for your next commit
153. `git commit -m "feat(lab): add revert practice file"` - Saves what is staged as a commit with the message `"feat(lab): add revert practice file"`
154. `echo "bad line" >> lab/day015.txt` - Adds the line `"bad line"` to the end of `lab/day015.txt` (`>>` keeps what is there)
155. `git commit -am "feat(lab): add a line that turns out wrong"` - Stages every changed tracked file and commits it in one step (`-am`) with the message `"feat(lab): add a line that turns out wrong"`
156. `git push` - Sends the commits you made on this branch to the same branch on GitHub
157. `git revert HEAD --no-edit` - Makes a new commit that does the exact opposite of your latest commit (`HEAD`), keeping existing commit history intact without opening an editor (`--no-edit`)
158. `cat lab/day015.txt` - Prints the whole content of `lab/day015.txt` in the terminal
159. `git log --oneline -3` - Shows the history: one line per commit (short ID and message), only the latest 3 commits
160. `echo "better line" >> lab/day015.txt && git commit -am "feat(lab): add the corrected line"` - Appends `"better line"` (`>>`) to `lab/day015.txt`, stages the tracked change, and commits it as a normal new commit (`-am`)
161. `mkdir -p notes && code notes/day015.md && git add notes/day015.md && git commit -m "docs(notes): day 015 - Revert" && code cheatsheet.md && git add cheatsheet.md && git commit -m "docs(cheatsheet): add day 015 commands" && echo "- Day 015: Revert" >> log.md && git add log.md && git commit -m "chore(log): complete day 015" && git push` - Creates `notes/day015.md`, updates `cheatsheet.md` and `log.md`, commits each step cleanly, and pushes all Day 15 commits up to GitHub (`origin`)

---

## Day 16 — Reset: three strengths

162. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the newest `main` changes before starting so I don't work on a stale copy or hit a rejected push
163. `echo "v1" > lab/day016.txt` - Writes `"v1"` into `lab/day016.txt` (`>` creates the file or overwrites anything already there)
164. `git add lab/day016.txt` - Stages `lab/day016.txt` into the index (staging area) so it is included in the next snapshot
165. `git commit -m "feat(lab): add reset practice file"` - Records the staged baseline commit for `lab/day016.txt` with a clear Conventional Commits message
166. `echo "v2" >> lab/day016.txt` - Appends (`>>`) `"v2"` to the end of `lab/day016.txt` while keeping `"v1"`
167. `git commit -am "feat(lab): try soft reset"` - Stages modified tracked files and commits them in one step (`-am`), giving me a commit to test `--soft` reset against
168. `git reset --soft HEAD~1` - Moves the current branch pointer (`main`) back one commit to `HEAD~1` while keeping all changes from that commit **staged** in the index (great for redoing the commit message or combining edits)
169. `git status -s` - Shows a compact one-line status (`M lab/day016.txt`) so I can verify the changes are still staged after the soft reset
170. `git commit -m "feat(lab): redo commit after soft reset"` - Commits the still-staged changes as a fresh commit with a clean message
171. `echo "v3" >> lab/day016.txt` - Appends (`>>`) `"v3"` to `lab/day016.txt` to set up the mixed reset test
172. `git commit -am "feat(lab): try mixed reset"` - Stages and commits the `"v3"` change in one step (`-am`)
173. `git reset HEAD~1` - Runs the default `--mixed` reset: moves `main` back one commit to `HEAD~1` and **unstages** the changes into the working directory so I can inspect, re-stage selectively, or split them
174. `git status -s` - Confirms `lab/day016.txt` is back in the working tree as unstaged (`M` in the working-tree column) after the mixed reset
175. `git commit -am "feat(lab): redo commit after mixed reset"` - Re-stages and commits the `"v3"` edit as a new commit after verifying it
176. `echo "v4 mistake" >> lab/day016.txt` - Appends `"v4 mistake"` to `lab/day016.txt` to simulate a throwaway commit for the `--hard` reset drill
177. `git commit -am "feat(lab): temporary commit for hard reset"` - Commits the temporary `"v4 mistake"` line so I can practice discarding a commit and later recovering it with `reflog`
178. `git reset --hard HEAD~1` - Moves `main` back to `HEAD~1` **and** overwrites both the staging area and working directory to match it—discarding the `"v4 mistake"` commit from the branch and file (still recoverable locally via `git reflog` until pruned)
179. `cat lab/day016.txt` - Prints `lab/day016.txt` to confirm it reverted cleanly back to `v1`, `v2`, and `v3`
180. `mkdir -p notes && code notes/day016.md` - Creates the `notes` folder if needed (`-p`) and opens `notes/day016.md` in VS Code to write Day 16 reflections and the `git reset --hard` / `reflog` answer
181. `git add notes/day016.md && git commit -m "docs(notes): day 016 - Reset"` - Stages and commits the completed Day 16 notes
182. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code so Day 16 commands can be appended in sequence without renumbering earlier entries
183. `git add cheatsheet.md && git commit -m "docs(cheatsheet): add day 016 commands"` - Stages and commits the updated `cheatsheet.md`
184. `echo "- Day 016: Reset" >> log.md && git add log.md && git commit -m "chore(log): complete day 016"` - Appends Day 16 to `log.md`, stages it, and commits the daily completion line
185. `git push` - Pushes all Day 16 commits from local `main` to `origin/main` so the GitHub contribution graph turns green

---

## Day 17 — Reflog: the safety net

186. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the newest `main` changes before starting so I don't work on a stale copy or hit a rejected push
187. `echo "important work" > lab/day017.txt && git add lab/day017.txt && git commit -m "feat(lab): add work that will get lost"` - Creates `lab/day017.txt`, stages it, and commits it as a test commit (`b1affa4` in my run) that I will intentionally drop with a hard reset
188. `git reset --hard HEAD~1` - Moves `main` back one commit and wipes the staging area and working tree back to `HEAD~1`, making `lab/day017.txt` disappear from the branch and folder
189. `git reflog -4` - Prints the last 4 recorded movements of `HEAD` on this laptop (newest first: commits, checkouts, resets, merges) so I can see the exact commit/state before the reset
190. `git reset --hard HEAD@{1}` - Jumps `main`, the index, and the working tree back to where `HEAD` was one move ago (`HEAD@{1}`), undoing the hard reset and bringing back the commit
191. `ls lab/day017.txt` - Checks whether `lab/day017.txt` exists on disk after the recovery (prints the filename if restored, or `No such file or directory` if still missing)
192. `git switch -c lab/day017-lost` - Creates a new branch named `lab/day017-lost` from the current commit and switches onto it so I can test rescuing a force-deleted branch
193. `echo "branch work" > lab/day017-branch.txt && git add lab/day017-branch.txt && git commit -m "feat(lab): add work on a branch that will be deleted"` - Creates, stages, and commits a file on `lab/day017-lost` that has not been merged into `main`
194. `git switch main && git branch -D lab/day017-lost` - Switches back to `main` and force-deletes (`-D`) `lab/day017-lost` even though its commit wasn't merged—removing the branch name, not the commit object itself
195. `git reflog -3` - Shows the last 3 `HEAD` moves so I can find the entry right before switching/deleting (the commit snapshot before `checkout: moving from lab/day017-lost to main`)
196. `git branch lab/day017-lost HEAD@{1}` - Recreates the `lab/day017-lost` branch pointer at the recorded reflog state so Git holds onto that commit again (note: in my Bash run, double-check `git reflog -3` first so `HEAD@{1}` points to the exact commit SHA rather than a checkout entry if needed)
197. `git merge lab/day017-lost` - Merges the rescued `lab/day017-lost` branch back into `main` (fast-forwarding when `main` hasn't diverged, bringing `lab/day017-branch.txt` back)
198. `git branch -d lab/day017-lost` - Safely deletes (`-d`) the temporary rescue branch once its commits are merged into `main`
199. `echo "reflog remembers every move of HEAD for about 90 days" > lab/day017-rule.txt && git add lab/day017-rule.txt && git commit -m "docs(lab): write the reflog rule"` - Records the local reflog retention rule in `lab/day017-rule.txt` and commits it to `main`
200. `mkdir -p notes && code notes/day017.md` - Creates `notes` if needed (`-p`) and opens `notes/day017.md` in VS Code to document today's commands and the `HEAD@{1}` explanation
201. `git add notes/day017.md && git commit -m "docs(notes): day 017 - Reflog"` - Stages and commits the completed Day 17 notes
202. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code so Day 17 commands continue sequentially (186–205) after Day 16
203. `git add cheatsheet.md && git commit -m "docs(cheatsheet): add day 017 commands"` - Stages and commits the updated `cheatsheet.md`
204. `echo "- Day 017: Reflog" >> log.md && git add log.md && git commit -m "chore(log): complete day 017"` - Appends Day 17 to `log.md`, stages it, and commits the completion line
205. `git push` - Pushes all Day 17 commits from local `main` to `origin/main` so the contribution shows on GitHub

---

## Day 18 — Undo toolbox drill: zero-look recall

206. `cd ~/projects/git-daily-practice && git pull` - Moves into the `git-daily-practice` repository and pulls the latest remote `main` commits before starting the Day 18 recall drill
207. `mkdir -p drills && code drills/day018-undo.md` - Creates `drills` if missing (`-p`) and opens `drills/day018-undo.md` in VS Code so I can write the Week 3 undo commands (`--amend`, `revert`, `reset --soft/--mixed/--hard`, `reflog`) from memory without peeking
208. `git add drills/day018-undo.md && git commit -m "docs(drill): recall week 03 undo commands from memory"` - Stages and commits my first zero-look recall draft of the Week 3 undo commands
209. `git add drills/day018-undo.md && git commit -m "fix(drill): correct flag order and safety notes"` - Stages and commits the corrected recall notes after checking flags (`--no-edit`, `-u`, `HEAD~2`, `HEAD@{1}`) against the reference
210. `git log --oneline -5` - Prints the last 5 commits on compact single lines so I can double-check my history before pushing the drill
211. `echo "- Day 018: undo drill" >> log.md && git add log.md && git commit -m "chore(log): complete day 018"` - Appends Day 18 to `log.md`, stages it, and commits the completion line
212. `git push` - Pushes the Day 18 drill commits from local `main` to `origin/main` so the contribution registers on GitHub

---

## Day 19 — Week 03 mini-project: fix four mistakes without panic

213. `cd ~/projects/git-daily-practice && git pull` - Moves into `git-daily-practice` and pulls the newest `main` state so I start from a clean, up-to-date branch
214. `mkdir -p projects/week03 && echo "Pancake recipe" > projects/week03/recipe.txt` - Creates the `projects/week03` folder (`-p`, which prevents the `No such file or directory` error I hit earlier) and writes the starting recipe file
215. `git add . && git commit -m "feat(week03): add recip file"` - Stages the new file and commits it with an intentional typo (`recip`) so I have a real message mistake to fix
216. `git commit --amend -m "feat(week03): add recipe file"` - Replaces the last commit in place with the corrected message (new commit hash, no extra "oops" commit in history)
217. `echo "- 1 cup of salt" >> projects/week03/recipe.txt && git commit -am "feat(week03): add wrong ingredient"` - Appends (`>>`) a bad ingredient line to `recipe.txt`, stages the tracked change, and commits it (`-am`)
218. `git push` - Pushes the mistake commit to `origin/main` so it is public on GitHub and cannot be safely rewritten
219. `git revert HEAD --no-edit && git push` - Creates a new inverse commit that cancels the wrong ingredient without opening an editor (`--no-edit`), then pushes the safe undo to `origin/main`
220. `echo "Step 1: Mix flour and milk" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 1"` - Appends step 1 and commits it as the first tiny commit
221. `echo "Step 2: Add eggs" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 2"` - Appends step 2 and commits it as the second tiny commit
222. `echo "Step 3: Cook on pan" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 3"` - Appends step 3 and commits it as the third tiny commit
223. `git reset --soft HEAD~2` - Moves `HEAD` back two commits to `step 1` while keeping the combined changes from `step 2` and `step 3` **staged** in the index
224. `git commit -m "feat(week03): add steps 2 and 3 as one commit"` - Commits the staged changes as a single clean snapshot on top of `step 1`
225. `echo "Reflog saved my commit after a hard reset." > projects/week03/reflog-note.txt && git add . && git commit -m "docs(week03): write how reflog saved the commit"` - Creates, stages, and commits `reflog-note.txt` so there is a commit to intentionally drop and recover
226. `git reset --hard HEAD~1` - Drops the latest commit and resets both staging and the working tree back one step (discarding `reflog-note.txt` from the branch)
227. `git reflog -n 5` - Shows the last 5 `HEAD` movements so I can locate the exact commit entry before the hard reset
228. `git reset --hard HEAD@{1}` - Restores `main`, the index, and the working tree back to the reflog snapshot right before the reset, bringing `reflog-note.txt` back
229. `mkdir -p notes && code notes/week03-project.md && git add notes/week03-project.md && git commit -m "docs(notes): week 03 project notes"` - Opens `notes/week03-project.md` in VS Code to document what I built, commands needed, and lessons learned, then stages and commits it
230. `code cheatsheet.md && git add cheatsheet.md && git commit -m "docs(cheatsheet): add week 03 project commands"` - Opens `cheatsheet.md` to append the numbered Week 3 project commands (206–232), then stages and commits it
231. `echo "- Day 019: mini-project" >> log.md && git add log.md && git commit -m "chore(log): complete day 019"` - Appends Day 19 to `log.md`, stages it, and commits the completion line
232. `git push` - Pushes all Day 19 commits from local `main` to `origin/main` so today's green square lights up on GitHub

---

## Day 20 — Week 3 review: The undo toolbox

233. `cd ~/projects/git-daily-practice && git pull` - Moves into `git-daily-practice` and pulls the latest `origin/main` changes before starting the Week 3 review so I work on a current branch
234. `mkdir -p notes && code notes/week03-review.md` - Creates the `notes` directory if missing (`-p`) and opens `notes/week03-review.md` in VS Code to write the Week 3 review
235. `git add notes/week03-review.md && git commit -m "docs(review): week 03 summary"` - Stages and commits the Week 3 summary in `notes/week03-review.md` covering Days 014–017 (`--amend`, `revert`, `reset`, `reflog`)
236. `git add notes/week03-review.md && git commit -m "docs(review): answer the week 03 self-check questions"` - Stages and commits the zero-look self-check answers and verified corrections (hash recalculation on amend, safe public revert vs. reset, `--hard HEAD~1` vs. `reflog`, and `HEAD@{1}`)
237. `code cheatsheet.md` - Opens `cheatsheet.md` in VS Code so Week 3 undo commands can be reviewed, deduplicated, and extended through Day 20
238. `git add cheatsheet.md && git commit -m "docs(cheatsheet): tidy week 03 commands"` - Stages and commits the tidied Week 3 cheatsheet entries (keeping numbering continuous with no duplicates)
239. `git add notes/week03-review.md && git commit -m "docs(review): week 03 mistakes and fixes"` - Stages and commits the Week 3 mistakes table and exact recovery commands
240. `git add notes/week03-review.md && git commit -m "docs(review): plan week 04"` - Stages and commits the Week 4 plan focused on reading history (`git log`, `git show`, `git blame`, `git bisect`)
241. `echo "- Day 020: week 3 review" >> log.md && git add log.md && git commit -m "chore(log): complete day 020"` - Appends Day 20 to `log.md`, stages it, and commits the completion line
242. `git push` - Pushes all Day 20 review commits from local `main` to `origin/main` so today's green square lights up on [GitHub](https://github.com/NadevSJ)
