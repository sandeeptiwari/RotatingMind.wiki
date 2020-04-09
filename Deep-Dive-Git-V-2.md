[Previous](https://github.com/sandeeptiwari/RotatingMind/wiki/Deep-Dive-into-Git)
### Git Tips For Everyday Use

## Table of Contents:
1. Parameters for better logging

   `git log --oneline --graph`

2. Log actual changes in a file

   `git log -p filename`

3. Only Log changes for some specific lines in file

   `git log -L 1,1:some-file.txt`

4. Log changes not yet merged to the parent branch

   `git log --no-merges master..`

5. Extract a file from another branch

   `git show some-branch:some-file.js`

6. Some notes on rebasing

   `git pull --rebase`

7. Remember the branch structure after a local merge

   `git merge --no-ff`

8. Fix your previous commit, instead of making a new commit

   `git commit --amend`

9. Three stages in git, and how to move between them
   
   `git reset --hard HEAD and git status -s`

10. Revert a commit, softly
    
    `git revert -n`

11. See diff-erence for the entire project (not just one file at a time) in a 3rd party diff tool
    
   `git difftool -d`

12. Ignore the white space
    
    `git diff -w`

13. Only “add” some changes from a file

   ` git add -p`

14. Discover and zap those old branches

   `git branch -a`

15. Stash only some files

   `git stash -p`

16. Good commit messages

17. Git Auto-completion

18. Create aliases for your most frequently used commands

19. Quickly find a commit that broke your feature (EXTRA AWESOME)

   ` git bisect`
<hr>