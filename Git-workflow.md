# Git workflow for small projects on github

## Preliminaries

We assume that you already forked the original repo and that
you cloned this fork to your local system. Since your original fork
is added as remote already, you don't have to care about that. But you have to
add the original (upstream) repo to your remotes, to stay up-to-date with it
```
    git remote add upstream git_repo_you_forked_from
```

## Development directly on the master branch (highly discouraged)
Since this is a small project and everybody works on disjoint parts of the code,
the development took place directly on the master. This workflow is comparable to
the workflow of subversion.
```
    git fetch upstream
    git checkout master
    git merge upstream/master
    # make changes to your code
    git commit -a -m 'message'
    git push
```
When you are done, open a pull request (PR). Note that further changes to your fork master branch go
directly into the opened PR which is maybe not intended since the new changes may be connected to a new feature.
Therefore either the PR is merged immediately or you use the workflow model of the next section.

## The fork and branch workflow (for a single person)
For a more detailled description of this workflow please 
visit http://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/
Typically one branch is used to implement exactly one feature. This makes
it easy to work together on the code without breaking the master branch due to
an intermediate commit. Therefore a branch is referred also as feature branch.

The first part is the same as for the model above:
```
    git fetch upstream
    git checkout master
    git merge upstream/master
```
Now your master branch is up-to-date in comparison to the original repo.
To develop on your branch perform the following steps:
```
    git checkout -b feature_branch
    # implement your feature
    git commit -a -m 'my_feature: message'
    git push origin feature_branch
```
Now make a PR. The maintainer of the original repo can now merge your branch
into his repo. (TODO: how to do it?)
After merging your branch into the original repo, you may delete your feature branch.
```
    git branch -d feature_branch
    git push origin master
    git push --delete origin feature_branch
```

## Working together on a single branch
...