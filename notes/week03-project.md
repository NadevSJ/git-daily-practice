Week 03 mini-project in git-daily-practice
Date - 22/12/2026

The Project - fix four mistakes without panic

1. What I built
   1. Create projects/week03/recipe.txt, commit it with a typo in the message, then fix the message with amend - Made the folder and file, committed it with "feat(week03): add recip file" so I actually had a bad message on record, then used git commit --amend -m "feat(week03): add recipe file" to replace that commit in place without leaving a second "oops" commit behind.
   2. Add a wrong ingredient, commit and push it. Undo it the safe way with revert, then push - Appended "- 1 cup of salt" to projects/week03/recipe.txt, committed and pushed it so the mistake lived on origin/main, then ran git revert HEAD --no-edit && git push to cancel it with a new commit instead of rewriting shared history.
   3. Make 3 tiny commits (step 1, step 2, step 3). Soft reset the last 2 and commit them again as one - Committed three small recipe steps (step 1, step 2, step 3), ran git reset --soft HEAD~2 to pull HEAD back two commits while keeping both changes staged, and combined them into one clean snapshot ("feat(week03): add steps 2 and 3 as one commit").
   4. Hard reset the last commit on purpose, then bring it back with reflog - Committed projects/week03/reflog-note.txt ("docs(week03): write how reflog saved the commit"), wiped it from the branch with git reset --hard HEAD~1, checked git reflog -n 5 to find the lost commit entry, and restored both the commit and the file with git reset --hard HEAD@{1}.

2. The commands I needed

   mkdir -p projects/week03 && echo "Pancake recipe" > projects/week03/recipe.txt
   git add . && git commit -m "feat(week03): add recip file"
   git commit --amend -m "feat(week03): add recipe file"
   echo "- 1 cup of salt" >> projects/week03/recipe.txt && git commit -am "feat(week03): add wrong ingredient"
   git push
   git revert HEAD --no-edit && git push
   echo "Step 1: Mix flour and milk" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 1"
   echo "Step 2: Add eggs" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 2"
   echo "Step 3: Cook on pan" >> projects/week03/recipe.txt && git commit -am "feat(week03): step 3"
   git reset --soft HEAD~2
   git commit -m "feat(week03): add steps 2 and 3 as one commit"
   echo "Reflog saved my commit after a hard reset." > projects/week03/reflog-note.txt
   git add . && git commit -m "docs(week03): write how reflog saved the commit"
   git reset --hard HEAD~1
   git reflog -n 5
   git reset --hard HEAD@{1}

3. What I would do differently next time
   1. Create the folder and file first (and double-check git status before chaining commits) so I don't hit "No such file or directory" or waste a turn wondering why the working tree is clean.
   2. Pause for two seconds before picking an undo command to check whether origin/main already has the commit—revert for pushed history, amend or soft reset for local polish, and reflog before ever assuming a hard reset is gone for good.
   3. Keep the target file path consistent across my notes and habits so I don't mix up recipe.txt and whatever sample filename a hub preview shows, and verify the final log/graph on GitHub before wrapping up the day.
