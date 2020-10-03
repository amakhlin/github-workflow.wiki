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
    ** OR USE `git mergetool`
* then `git rebase --continue` to finish rebasing
* locally `git push --force`

