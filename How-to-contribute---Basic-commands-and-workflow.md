* Pick/Create a card on the trello board that you want to work on
* Move it to in progress
* Make sure you have your user and email git config setup in your PC.
* If you want to use SSH, setup github using steps from here: https://help.github.com/articles/connecting-to-github-with-ssh/
* If you want to sign your commits, follow steps from here: https://help.github.com/articles/signing-commits/
* Clone the repo to your local computer - NOTE: clone repo as ssh or https depending on how you want to authenticate
```
git clone <url>
```
>You cannot clone a repo in VS code
* Create a branch off of master, you can name it anything. I generally use task/<card title> or fix/<card title>.
```
git checkout -b <branch name>
```
>You cannot create a branch in VS code
* Make changes in your branch. make your individual commits as small and focused as you can
```
git add <files>
git commit -m "<message>"
```
>You can choose which files to commit and even what lines (if you need) and
commit it in VS code
* Fix any lint errors and commit any changed files
```
ng lint –-fix

# if any files where changed
git add <files-changed>
git commit -m "fix lint errors"
```
* Push your branch to github (you dont have to wait until everything is done to push it - CI runs tests on branches and that should help)
```
git push --set-upstream origin <branch name>
```
or
```
"Push branch" in VS code
```
> The first time you push a branch that does not exist in origin, VS code will ask if you want to publish the branch, and you should publish it
* Add the branch to your trello card using the github power-up
* When you are ready to merge, create a PR on github, assign one reviewer, make sure the tests pass
* Add PR to your to trello card
* The reviewer will merge the PR if deemed fine
* Go back to the PR and delete the branch (there is an option at the end)
* In your local repo, change the branch to master and pull the latest code
```
git checkout master
git pull
```
* Delete your local branch
```
git branch -D <branch name>
```
* Delete references to the origin branch in local repo
```
git remote prune origin
```