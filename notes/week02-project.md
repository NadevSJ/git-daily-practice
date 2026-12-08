Week 02 mini-project in git-daily-practice
Date - 28/11/2026

The Project - two people, one file

1. What I built
   1. Create projects/week02/menu.txt with 3 dishes and commit it on main - Created the `projects/week02` directory and wrote `projects/week02/menu.txt` containing 3 dishes (`1. Chopsuey Rice`, `2. Cheese Kottu`, `3. Pizza`), then staged and committed this shared baseline directly on `main` (`feat(week02): add menu file`).

   2. On a branch feat/menu-prices add a price to every dish and commit. On main change dish 2 to another dish and commit - Created and switched to `feat/menu-prices` (`git switch -c feat/menu-prices`), added LKR prices to all 3 dishes in `projects/week02/menu.txt`, and committed the branch changes (`feat(week02): add prices on the branch`). Switched back to `main`, replaced dish 2 (`Cheese Kottu`) with a new dish (`2. Lasagna`) on that same line, and committed it on `main` so both branches edited line 2 independently.

   3. Merge the branch into main, solve the conflict so the new dish keeps its price, and commit - Ran `git merge feat/menu-prices` while on `main`, which paused in `(main|MERGING)` state with a content conflict on dish 2 because `HEAD` (`main`) had `2. Lasagna` while `feat/menu-prices` had `2. Cheese Kottu - Rs. 1,100`. Opened `projects/week02/menu.txt` in VS Code, removed all `<<<<<<<`, `=======`, and `>>>>>>>` conflict markers, kept the new dish with a price (`2. Lasagna - Rs. 1,100`), verified the file and `git status`, staged and committed the resolution (`fix(week02): resolve menu conflict`), and deleted the merged branch (`git branch -d feat/menu-prices`).

   4. Start a 4th dish, stash it, add a file projects/week02/opening-hours.txt, commit that, then pop the stash and commit the 4th dish - Started a 4th dish (`4. Fried Rice`) in `projects/week02/menu.txt`, shelved the uncommitted edit with `git stash push -m "week02: fourth dish draft"` so the working directory returned to a clean state, created `projects/week02/opening-hours.txt`, and committed the opening hours file cleanly (`feat(week02): add opening hours`). Then ran `git stash pop` to restore the 4th dish draft, added its price (`4. Fried Rice - Rs. 950`), and staged and committed it (`feat(week02): add the fourth dish from the stash`).

2. The commands I needed

   cd ~/projects/git-daily-practice && git pull

   mkdir -p projects/week02
   cat << 'EOF' > projects/week02/menu.txt
   1. Chopsuey Rice
   2. Cheese Kottu
   3. Pizza
      EOF
      git add . && git commit -m "feat(week02): add menu file"

   git switch -c feat/menu-prices
   cat << 'EOF' > projects/week02/menu.txt
   1. Chopsuey Rice - Rs. 1,250
   2. Cheese Kottu - Rs. 1,100
   3. Pizza - Rs. 1,800
      EOF
      git add . && git commit -m "feat(week02): add prices on the branch"

   git switch main
   cat << 'EOF' > projects/week02/menu.txt
   1. Chopsuey Rice
   2. Lasagna
   3. Pizza
      EOF
      git add . && git commit -m "feat(week02): replace second dish on main"

   git merge feat/menu-prices
   git status
   code projects/week02/menu.txt
   cat projects/week02/menu.txt
   git add . && git commit -m "fix(week02): resolve menu conflict"
   git branch -d feat/menu-prices

   echo "4. Fried Rice" >> projects/week02/menu.txt
   git stash push -m "week02: fourth dish draft"
   git status
   echo "Daily: 7:00 AM - 10:00 PM" > projects/week02/opening-hours.txt
   git add . && git commit -m "feat(week02): add opening hours"
   git stash pop
   sed -i 's/4. Fried Rice/4. Fried Rice - Rs. 950/' projects/week02/menu.txt
   git add . && git commit -m "feat(week02): add the fourth dish from the stash"

   git log --oneline --graph -8
   git push

3. What I would do differently next time
   1. **Always inspect `git status` before running `git add .`—or stage exact file paths (`git add projects/week02/menu.txt`):** Checking `git status` first (or staging specific paths) guarantees stray edits or temporary files never slip into a commit right after resolving a merge conflict or popping a stash.

   2. **Label every stash with `-m` and include `-u` (`git stash push -u -m "label"`) when shelving work in progress:** Using a clear label and `-u` (`--include-untracked`) makes `git stash list` easy to read and ensures any newly created untracked files are shelved together with tracked modifications.
