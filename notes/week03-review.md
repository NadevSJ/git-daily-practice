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

3. Mistakes and fixes (3 core Week 3 mistakes)
   1. Mistake - Running `git commit --amend --no-edit` after creating a new untracked file without staging it first, so the helper file was left outside the amended commit. | Fix - `git add <file> && git commit --amend --no-edit`
   2. Mistake - Attempting to undo an already-pushed commit by rewriting history instead of appending an inverse commit, risking diverged branches or a rejected `git push`. | Fix - `git revert HEAD --no-edit` (then `git push`)
   3. Mistake - Accidentally dropping a commit and its working-tree changes with a hard reset before checking `git reflog`. | Fix - `git reflog -4` && `git reset --hard HEAD@{1}`

4. Plan for week 04 - Reading history
   1. Read branch graphs and commit summaries fluently with `git log --oneline --graph --decorate -15`, `git log -n 5 --stat`, and `git show <hash>` so I can tell immediately how features merged into `main`.
   2. Trace exact line and string introductions across history using `git blame <file>`, `git log -p -S "<string>"`, and `git diff main..HEAD` before opening pull requests.
   3. Keep undo vs. inspection commands strictly separated: never mix up `git revert` (safe public undo commit) with `git reset --soft/--mixed/--hard` (local pointer/index/worktree moves), or `HEAD~1` (DAG parent) with `HEAD@{1}` (reflog entry).
   4. Practice isolating regressions deterministically with `git bisect start`, `git bisect bad`, and `git bisect good <sha>` (plus `git bisect reset`).
   5. Maintain the same clean daily rhythm—pull first, commit in small atomic steps, verify `git status` and LF/CRLF diffs, and push to [GitHub](https://github.com/NadevSJ) before logging in `log.md`.
