
## Rebasing
0. Notify anyone who may be working on the same branch that you are rebasing! They should commit and push all of their changes before you begin.
1. Verify there are no local uncommitted changes.
2. Run `git fetch` to acquire latest remote history
3. Verify with `git status` that local branch you’re rebasing is in sync with remote (ie., there are no unpushed commits and branches are not diverged)
4. Kick off with `git rebase origin/<your-base-branch-typically-master>`
5. For every round of conflicts:
    1. Open conflicting file and find two sides of the conflict: they are delimited by `<<<…` for start of the first version, `===…` to separate the two versions, `>>>` at the end of conflicting blocks
    2. Resolve conflicting blocks, picking the right lines of code, and removing all conflict markers by the end of it.
    3. Save the file!
    4. Double-check the file; confirm all conflict markers are resolved (there may be more than one conflicting block in a file)
    5. Mark the conflicting file as resolved with `git add <file-path>`
    6. Tell git to continue with the rebase, `git rebase --continue`
6. Once the rebase is complete, verify the app is in functional state. That may include running tests, launching the app and browsing through it.
7. If everything looks good at this point, use `git push -f origin <rebased-branch>` to override server’s history.
8. Notify anyone else working on the same branch that you’ve completed the rebase. They will need to get their local copies in sync with the update using `git fetch; git checkout <rebased-branch>; git reset --hard origin/<rebased-branch>`

Two important notes:
* In case of panic or confusion (ie., not sure what’s going on, something doesn’t feel right, things aren’t where they should be), use `git rebase --abort` to back out of the rebase.
* Git will tell you (and anyone who checked the branch out locally), that remote and local histories have diverged. That’s correct — because we added some commits at the base of our branch. When you’re running the rebase, see Step 7 to resolve that. If someone else ran the rebase, the correct response is to forfeit your local history in favour of remote one with `git reset --hard origin/<branch-name>`.