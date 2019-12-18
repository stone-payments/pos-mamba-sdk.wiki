
1 . `git checkout develop`

2 . `lerna version` # use No (n)

3 . `git checkout -b release/x.x.x # version from previous step`

4 . `git push -u origin release/x.x.x`

5 . `npm i`

6 . `lerna version # use Yes this time (y)`

The next steps needs made manually with PR and code review approval.
The commands explains the manual steps.

7 . `git checkout master`

8 . `git merge --no-ff release/x.x.x`

9 . `lerna publish from-package`

10 . `git checkout develop`

11 . `git merge --no-ff release/x.x.x`

12 . `git branch -d release/x.x.x`