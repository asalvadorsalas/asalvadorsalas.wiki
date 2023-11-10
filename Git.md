Snippets regarding git (GitLab, GitHub,...).

### Adding remote

`git remote -v` to list remotes in your repo.

`git remote add <remotename> <remoterepolink>` add a new remote
now you can commit and push changes to `<remotename>`

### Solving conflicts

When merging, the auto will fail. Git will list the files affected, which will have edits with this format:
```<<<<<<< HEAD
Your changes in the current branch
=======
Changes in the branch you want to merge
>>>>>>>
```

Remove everything but the code you need, save the changes and commit: `git commit -m "Resolved conflicts"`

Resume the merging `git merge --continue` and push.


### Setting a link between Overleaf and Gitlab

First initialize a GitHub repo from Overleaf.

Clone locally the Gitlab repo.

Add as remote `latex` the GitHub repo

Make sure you are in the master (GitHub) branch `git checkout master`

Merge the main (GitLab) branch `git merge latex/main`

Probably you will have conflicts, solve them manually and then push to GitLab (origin) `git push origin master`

* To work in Gitlab
```
git checkout master
#do things, git add and commit
git push origin master
```
* To work in Latex (should be avoided)
```
git checkout main
#do things, git add and commit
git push latex main
```
* Synch changes from main in master:
```
git checkout master
git fetch latex main:main
git merge main
git push origin master
```
* Synch changes from master in main
```
git checkout main
git fetch origin master:master
git merge master
git push latex main
```