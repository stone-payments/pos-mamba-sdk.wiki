#### 1 - Checkout de develop branch
`$ git checkout develop`


#### 2 - Check the next version:
`$ echo 'n' | lerna version` # using No (n) to NOT apply

#### 3 - Then use the highest version displayed in the last step to create a release branch, where x.x.x is the semantic versioning number
`$ git checkout -b release/x.x.x # version from previous step`


#### 4 - The new branch needs exist remotely
`$ git push -u origin release/x.x.x`

##### If needed, install dependencies(again):
 `$ npm i`


#### 5 - Now apply lerna version to your release branch
`## $ lerna version # use Yes this time (y)`

⚠️ You can use explicit ou semver keyword:

`lerna version 1.0.1 # explicit`

`lerna version patch # semver keyword`

#### 6 - The next steps needs made manually with PR and code review approval. The commands explains the manual steps.

```
$ git checkout master
$ git merge --no-ff release/x.x.x
```

## ⚠️ After master is updated, run the command to deploy no NPM:
`$ lerna publish from-package`

#### Then update develop back:
10 . `git checkout develop`

11 . `git merge --no-ff release/x.x.x`

12 . `git branch -d release/x.x.x`