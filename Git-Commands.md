```shell
# create new branch
git checkout -b <branch-name>

# first push with new branch
git push -u origin <branch-name>

# second push (later) a new branch
git push origin <branch-name>
or
git push

# merge branch back into master branch
git checkout master
git merge <branch-name>

# then delete the branch
git branch -d <branch-name>

# keep the master branch linear
git checkout master # if you are on the other branch
git pull -r
git checkout <your-branch>
git rebase master

# squash two or more commits
# http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html
# -i means interactive mode
git rebase -i HEAD~<number> 
```