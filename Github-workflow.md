## Naming conventions

prefix branch names with a label (feature, fix, chore).

```
feature/add-home-page

fix/upload-photo-not-working
```

## Workflow

Goal is to always keep the master branch functional. You can break stuff in your branch, but don't put bad code in master.

#### step 1

Whenever you work on something, create a new branch. 

```
git checkout -b feature/add-home-page

```

`git checkout -b` will create a new branch and switch to the new branch

#### step 2

Make changes, commit the changes.

```
git add path/to/file

git commit -m 'your commit message'
```

`git add .` is a shortcut to add all the changed files at once.

When you are done,  push your branch to github.

```
git push -u origin feature/add-home-page
```

The first time you push a new branch use `git push -u origin <branch name>`.  

The next time you push this branch, you can just use `git push`.

#### step 3

Make a pull request so that someone else can look over your code.

[Instructions for pull request](https://help.github.com/articles/using-pull-requests/)

If the reviewer has some suggestions, make the changes on your local machine, push up the changes to github. Repeat the process of making changes and pushing the changes to github until the reviewers give your code the thumbs up (:+1 :) :+1:   

#### step 4

After your code is approved, merge your branch to the master branch.

Switch to master branch, and pull the latest master branch from github

```
git checkout master

git pull origin master
```

Merge your branch into master.

```
git merge --no-ff feature/add-home-page
```

If you have any merge conflicts, manually fix them. After you fix the files, commit the changes.

```
git add .

git commit 

``` 

#### step 5

push master branch to github.

```
git push origin master
```

#### step 6

delete the new branch from github

On you pull request, you should see "Pull request successfully merged and closed" and "Delete branch" button.

Click "Delete branch"