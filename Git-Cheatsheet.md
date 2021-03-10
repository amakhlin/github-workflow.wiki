## Create new repo
* on github create new repo
* locally `git clone git@github.com:...git`

## Change default branch to develop
* locally create a new branch "develop" `git checkout -b develop`
* locally `git push -u origin develop`
* on github change default branch from "main" to "develop"

## Creating new issue (based on current develop branch)
* on github create a new issue
* locally `git checkout -b issue_name.dev_initials origin/develop`

## Work on issue
* locally make changes, `git add .`, `git commit -m "message"`, repeat

## Push issue to github
* locally `git push -u origin issue_name.dev.initials`

## Synchronize local branch with remote
This assumes that you have no local changes (which will be lost) and want to update the local branch to match remote:
* `git reset --hard origin/name-of-branch`

To preserve local changes:
* `git pull --rebase`

## Create a PR
* on github create a PR, include "closes #x" where x corresponds to the issue number

## Get ready to merge into develop
* rebase issue on top of develop (if develop diverged):
    * `git fetch`
    * `git rebase origin/develop`
* fix conflicts if they exist:
    * `git status` to see affected files
    * edit files, remove conflict markers "<<</===/>>>"
    * `git add .`
    * `git commit -m "resolving conflict..."`
    * Alaternatively, you can use `git mergetool`
* then `git rebase --continue` to finish rebasing
* locally `git push --force` to push your updated branch to github

## Merge into develop
* use **Squash and merge** on github or follow the steps below to do the same locally
* squash
  * `git log --oneline develop..name_of_branch` to figure out how many commits to squash
  * `git rebase -i HEAD~N` where N is the number of pervious commits you want to squash
    - in the first editor replace commits to squash with "s" instead of "pick"
    - in the second editor comment out the commit messages from squashed commits
  * `git push --force`
* merge
  * `git checkout develop`
  * `git merge --ff-only origin/name_of_branch`
  * `git push`

## To create the next Release
* make sure what's on `develop` is tested and ready for release
* Update the version number on develop first
    * `git fetch`
    * `git checkout develop`
    * `git reset --hard origin/develop`
    * edit `BuildDefs.in`
    * `git add .`
    * `git commit -m "Version number update to vX.Y.Z"`
    * `git push`
* then merge develop into master:
    * `git fetch`
    * `git checkout master`
    * `git reset --hard origin/master`
    * `git merge --ff-only origin/develop`
    * `git push`

## Other
* Note: since we've been doing "rebase and merge" on github, `master` and `develop` are on different timelines
* to fix it, merge `develop` into `master` then force push it to `origin/master`:
    * `git fetch`
    * `git checkout develop`
    * `git push --force origin develop:master`
    * after doing this the local master will be out of sync with remote so:
    * `git reset --hard origin/master`


