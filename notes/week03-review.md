Week 03 review in git-daily-practice
Date - 06/12/2026

The Week - The undo toolbox

1. Week summary
   1. Day 014 - Amend: fix your last commit - I can rewrite the latest unpushed commit's message (`git commit --amend -m "..."`) or fold staged fixes/forgotten files into it without extra commits (`git commit --amend --no-edit`), knowing it generates a new commit hash.
   2. Day 015 - Revert: undo a commit that is already pushed - I can safely undo a shared/pushed commit (`git revert <commit-hash>`) by appending a new inverse commit on top of `main`, preserving team history and allowing a normal `git push`.
   3. Day 016 - Reset: three strengths - I can move `HEAD` and the current branch pointer backward with exact scope control: `--soft` (keeps changes staged), `--mixed` (default; keeps changes unstaged in the working tree), and `--hard` (discards staged and working-tree edits).
   4. Day 017 - Reflog: the safety net - I can audit local `HEAD` movements with `git reflog` (and inspect exact patches/hashes) to recover commits after an accidental `--hard` reset, bad amend, or deleted branch before garbage collection expires them.

2. Self-check answers (no notes first, then check and correct)
   1. Why does the hash change when you amend a commit?
      -> A commit's SHA-1/SHA-256 object ID is a cryptographic hash of its entire metadata and tree snapshot—including the root tree (file contents/modes), parent commit hash(es), author identity + timestamp, committer identity + timestamp, and commit message. Amending never mutates the old commit object in place; it writes a new commit object (with a new committer timestamp and often a new tree or message), so its hash changes and `HEAD` moves to the replacement commit.
   2. Why is revert safe for pushed commits when reset is not?
      -> `git revert <hash>` appends a new commit whose diff negates the target commit, so `origin/main` advances forward without erasing shared history; teammates can `git pull` cleanly without divergent-history conflicts. `git reset` rewrites branch pointers backward, dropping commits from the active line—if those commits are already pushed, rewriting them breaks collaborators' clones and rejects normal `git push` unless you force-push (`--force-with-lease`), which is disruptive on shared branches.
   3. After git reset --hard HEAD~1, where did the change from that commit go?
      -> The branch tip (`main`) and `HEAD` move back one commit, and both the index (staging area) and working directory are overwritten to match `HEAD~1`, so the commit disappears from `git log`. However, the commit object itself is not immediately purged from `.git/objects`; it becomes unreachable/dangling and stays recoverable via `git reflog` (and `git fsck` / `git branch` recovery) until Git's reflog expiration and `git gc` prune unreferenced objects (typically 30 days for unreachable commits / 90 days for reachable reflog entries by default).
   4. What does HEAD@{1} mean?
      -> In the local reflog syntax `<ref>@{<n>}`, `HEAD@{1}` addresses the exact commit object `HEAD` pointed to **1 recorded `HEAD` transition ago** (the previous state before the latest `commit`, `switch`, `merge`, `rebase`, `amend`, or `reset`). Note that it is a _movement index_, not necessarily `HEAD~1` (the structural parent commit in the DAG).

3. Mistakes and fixes
   1. Mistake - Running `git commit --amend --no-edit` after creating a new untracked file without staging it first, leaving the helper file outside the amended commit. | Fix - Stage explicitly with `git add <file>`, then run `git commit --amend --no-edit` and verify with `git show --stat --oneline HEAD`.
   2. Mistake - Attempting to rewrite an already-pushed commit on `main` with `git commit --amend` (or `git reset`), causing diverged history and a rejected `git push`. | Fix - Keep `amend` and `reset` strictly for local/unpushed work; for commits already on `origin/main`, run `git revert <commit-hash>` and `git push`.
   3. Mistake - Running `git reset --hard HEAD~1` and losing WIP edits I still wanted to inspect or recommit. | Fix - Run `git reflog` to locate the pre-reset commit/entry hash, then restore with `git reset --hard <hash>` (or `git checkout -b recovery <hash>`), and prefer `git reset --soft HEAD~1` when keeping staged changes.

4. Plan for week 04 - Reading history
   1. Master targeted history inspection and root-cause diffing using `git log --oneline --graph --decorate`, `git log -n <k> --stat`, `git log -p -S "<string>"` / `-L`, `git show <hash>`, and `git blame` / `git log -S` to trace when and why lines changed.
   2. Eliminate mix-ups between `git revert` (safe public undo commit) vs. `git reset --soft` / `--mixed` / `--hard` (local pointer/index/worktree moves), and between `HEAD~1` (parent in graph) vs. `HEAD@{1}` (previous reflog entry).
