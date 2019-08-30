### Edit to commit message after push over Git:
If it is the most recent commit, you can simply do this:


`     git commit --amend`

Once you will run above command, it will open text editor/Vim

  1. In Text Editor just change edit message and just save & close.
  2. In Vim just enter edit mode by pressing insert key and update commit message, press 

`:wq `

`    git push -f`
        

### Squashing More than 1 commits into single commit :

The first thing to do is open git bash to start an interactive rebase session

> git rebase --interactive HEAD~[N]  
   OR
> git rebase -i HEAD~N

where N is number of commit to squash, After running above command bellow option window will open
