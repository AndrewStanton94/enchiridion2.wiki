## Branch names
`type/branch name`

### Branch types
- **ui** Changes to the layout and colorscheme.
- **feature** Adding new functionality.
- **fix** A bug fix. *Name should describe the fix not the bug*
- **plugin** Work needed to integrate / expose plugin code to the Enchiridion core

## Branching Strategy
The [Nvie approach](http://nvie.com/posts/a-successful-git-branching-model/) will be used once a usable version is produced. Until then feature branches will be based on master.

## Git commands
### Copying files from other branches
    git checkout $branchname file
[src](https://stackoverflow.com/a/307872)
**Files added staged** Should probably be reset before commit to avoid merge conflicts.

### Finishing with a branch

    git checkout master
    git pull
    git checkout $branch
    git pull
    git rebase -i master
    git checkout master
    git merge $branch
[src](https://stackoverflow.com/a/29048781)

This ensures both branches are up to date.
Applies changes on work branch then adds this to master.

    git branch -d $branch
    git push origin --delete $branch
[src](https://stackoverflow.com/a/2003515)

Deletes the branch locally and remotely

