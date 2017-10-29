Hi, wenn du noch mehr praktische Commands hast, immer gerne rein damit. 
---
### Git Feature Branch Workflow
1. `git checkout master`
2. `git fetch origin` 
3. `git reset --hard origin/master`
4. `git checkout -b new-feature` (create branch "new-feature")
5. `git status`
2. `git add -A` (add all local changes to commit)
3. `git commit -m "enter commit message here" ` (commit changes to stage with comment)
4. `git push -u origin new-feature` (push to branch xy)
5. online: create and merge your pull request
(https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
### Navigation
* `cd foldername ` (change directory to foldername)
* `cd .. ` (jump to parent directory)
* `pwd ` (show current folder path)
### Status
* `git status ` (get current status)
### Pull
* `git pull origin master ` (pull master from github)
### Branching
* `git branch xy ` (create branch xy)
* `git branch ` (show all branches)
* `git checkout xy ` (switch to branch xy)
* `git merge master ` (merge branch with master)
### Pushing
* `git add -A ` (add all local changes to commit)
* `git add deploy.php ` (add only the file "deploy.php" to commit)
* `git commit -m "enter commit message here" ` (commit changes to stage with comment)
* `git push origin xy ` (push to branch xy)