Day 014 from memory - Amend: fix your last commit
Date - 20/12/2026

1. The commands I remember, in order (no looking)
   1. git status — inspect the working tree and staging area before touching history.
   2. git add <file> — stage the forgotten or fixed file into the index so it joins the amended snapshot.
   3. git commit --amend -m "<new message>" — replace the top commit with a new commit containing the staged changes and updated message.
   4. git commit --amend --no-edit — fold newly staged changes into the previous commit while keeping its existing message.
   5. git log -n 2 --stat — verify the new commit hash, message, and touched files.
   6. git show --stat HEAD — confirm the amended snapshot matches what I intended to ship.
   7. git push --force-with-lease — update the remote branch safely only if no one else pushed new commits to it.
   8. git log --oneline -5 — double-check the final linear history after pushing.

2. After checking with Day 014 in the Hub

   Missed - <confirm any exact Day 014-specific flags, alias commands, or hub steps not listed above>
   Wrong - <note any command order or flag mismatch after opening Day 014; otherwise "None after comparing with the Day 014 workflow">
   Why it matters - Amending rewrites the commit object and changes its SHA-1/SHA-256 hash, so you must only amend local or unshared commits and use --force-with-lease rather than blind --force if it was already pushed.
