## Naming conventions

prefix branch names with a label (feature, fix, chore).

```
feature/home-page

fix/upload-photo
```

## Workflow

Goal is to always keep the master branch functional. You can break stuff in your branch, but don't put bad code in master.

1) Whenever you work on something, create a new branch. 

```
git branch -b feature/add-home-page

```

2) After your finish the work, push your branch to github.

```
git push origin feature/add-home-page
```

3) Make a pull request so that someone else can look over your code.

[Instructions for pull request](https://help.github.com/articles/using-pull-requests/)

If the reviewer has some suggestions, make the changes on your local machine, push up the changes to github. Repeat until the reviewers give your code the ok :+1: 

4) After your code is approved, merge your branch to the master branch.

Download the lastest master branch from github

```
git checkout master

git pull origin master
```

Merge your branch into master.

```
git merge feature/add-home-page
```

If you have any merge conflicts, manually fix them.

```
git add <files>

git commit 

``` 

5) push master branch to github.

```
git push origin master
``

6) delete the new branch from github

On you pull request, you should see "Pull request successfully merged and closed" and "Delete branch" button.

Click "Delete branch"