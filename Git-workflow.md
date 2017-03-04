# Git workflow for small projects on github

## Preliminaries

Add the original (upstream) repo to your remotes
```
    git remote add upstream git_repo_you_forked_from
```

## Development directly on the master branch (highly discouraged)
Since this is a small project and everybody works on disjoint parts of the code,
the development took place directly on the master. This workflow is comparable to
the workflow on subversion.
```
    git fetch upstream
    git checkout master
    git merge upstream/master
    # make changes to your code
    git commit -a -m 'message'
    git push
```
When you are done, open a pull request (PR). Note that further changes to your fork master branch go
directly into the opened PR. Therefore either the PR is merged immediately or you use the workflow model
of the next section.

## The fork and branch workflow (for a single person)
...

## Working together on a single branch
...