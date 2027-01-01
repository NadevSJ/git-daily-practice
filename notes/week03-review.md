Week 03 review in git-daily-practice
Date - 06/12/2026

The Week - The undo toolbox

1. Week summary
   1. Day 014 - Amend: fix your last commit - I can rewrite the latest unpushed commit's message (`git commit --amend -m "..."`) or fold staged fixes/forgotten files into it without extra commits (`git commit --amend --no-edit`), knowing it generates a new commit hash.
   2. Day 015 - Revert: undo a commit that is already pushed - I can safely undo a shared/pushed commit (`git revert <commit-hash>`) by appending a new inverse commit on top of `main`, preserving team history and allowing a normal `git push`.
   3. Day 016 - Reset: three strengths - I can move `HEAD` and the current branch pointer backward with exact scope control: `--soft` (keeps changes staged), `--mixed` (default; keeps changes unstaged in the working tree), and `--hard` (discards staged and working-tree edits).
   4. Day 017 - Reflog: the safety net - I can audit local `HEAD` movements with `git reflog` (and inspect exact patches/hashes) to recover commits after an accidental `--hard` reset, bad amend, or deleted branch before garbage collection expires them.
   5. Cross-tool workflow judgment - I can pick the right undo scope before touching `origin/main`: amend/reset locally before pushing, revert once shared, and use `reflog` as the local recovery net.

2. Self-check answers (no notes first, then check and correct)
   1. Why does the hash change when you amend a commit?
      Q: Why does the hash change when you amend a commit?
      -> [No-notes answer & verification] A commit's SHA-1/SHA-256 object ID is a cryptographic hash over the commit's full payload—root tree snapshot (file contents and modes), parent commit hash(es), author identity + timestamp, committer identity + timestamp, and commit message. `git commit --amend` does not edit the existing commit in place; it writes a brand-new commit object (at minimum with a new committer timestamp and updated message or tree), so the hash changes and `HEAD` moves to the replacement commit.
   2. Why is revert safe for pushed commits when reset is not?
      Q: Why is revert safe for pushed commits when reset is not?
      -> [No-notes answer & verification] `git revert <commit-hash>` appends a new commit whose diff negates the target commit, so `origin/main` advances forward and teammates can `git pull` cleanly without divergent histories. `git reset` moves branch pointers backward and drops commits from the active line—rewriting shared history on GitHub so normal `git push` is rejected and forcing updates (`--force-with-lease`) disrupts collaborators' clones.
   3. After git reset --hard HEAD~1, where did the change from that commit go?
      Q: After git reset --hard HEAD~1, where did the change from that commit go?
      -> [No-notes answer & verification] `HEAD` and the branch tip move back to `HEAD~1`, and both the staging area (index) and working directory are overwritten to match that parent commit, so the commit disappears from `git log`. The commit object itself is not immediately erased from `.git/objects`; it becomes unreachable/dangling and stays recoverable via `git reflog` until expiration and `git gc` prune it (default ~30 days for unreachable commits / ~90 days for reachable reflog entries).
   4. What does HEAD@{1} mean?
      Q: What does HEAD@{1} mean?
      -> [No-notes answer & verification] In reflog syntax `<ref>@{<n>}`, `HEAD@{1}` points to the commit object `HEAD` referenced **1 recorded `HEAD` transition ago** (immediately before the latest `commit`, `switch`, `merge`, `rebase`, `amend`, or `reset`). It tracks _movement history_ in the local reflog, not necessarily `HEAD~1` (the structural parent commit in the DAG).

3. Mistakes and fixes
   1. Mistake - Running `git commit --amend --no-edit` after creating a new untracked file without staging it first, leaving the helper file outside the amended commit. | Fix - Stage explicitly with `git add <file>`, then run `git commit --amend --no-edit` and verify with `git show --stat --oneline HEAD`.
   2. Mistake - Attempting to rewrite an already-pushed commit on `main` with `git commit --amend` (or `git reset`), causing diverged history and a rejected `git push`. | Fix - Keep `amend` and `reset` strictly for local/unpushed work; for commits already on `origin/main`, run `git revert <commit-hash>` and `git push`.
   3. Mistake - Running `git reset --hard HEAD~1` and losing WIP edits I still wanted to inspect or recommit. | Fix - Run `git reflog` to locate the pre-reset commit/entry hash, then restore with `git reset --hard <hash>` (or `git checkout -b recovery <hash>`), and prefer `git reset --soft HEAD~1` when keeping staged changes.
   4. Mistake - Confusing `HEAD~1` (parent commit in the graph) with `HEAD@{1}` (previous `HEAD` position in the reflog) when undoing or recovering work. | Fix - Use `git log --oneline --graph -5` to verify DAG parents (`~1`) and `git reflog -n 10` to verify recent local moves (`@{1}`).
   5. Mistake - Leaving LF/CRLF line-ending warnings unchecked during review commits on Windows Git Bash. | Fix - Confirm `git status` and `git diff --stat` show only intended files and consistent line endings before committing.

4. Plan for week 04 - Reading history
   1. Master targeted history inspection and root-cause diffing using `git log --oneline --graph --decorate`, `git log -n <k> --stat`, `git log -p -S "<string>"` / `-L`, `git show <hash>`, and `git blame` / `git log -S` to trace when and why lines changed.
   2. Eliminate mix-ups between `git revert` (safe public undo commit) vs. `git reset --soft` / `--mixed` / `--hard` (local pointer/index/worktree moves), and between `HEAD~1` (parent in graph) vs. `HEAD@{1}` (previous reflog entry).
   3. Practise bisecting regressions (`git bisect`) and comparing branches/ranges (`git diff main..HEAD`, `git log main..HEAD --oneline`) before opening pull requests.
