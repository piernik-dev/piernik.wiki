Welcome to the Piernik Wiki!

Configure main Piernik repo as a source of updates: 
`git remote add piernik_main git@github.com:piernik-dev/piernik.git`

Synchronize local master branch with main repo: 
`git pull piernik_main master`

See our [[Workflow]] page for more details.

### Cherrypicking
1. `git log --pretty=oneline`
1. `git cherry-pick HASH`

### Tracking remote branch
1. `git remote add piernik_main git@github.com:piernik-dev/piernik.git`
1. `git remote add gawrysz  https://github.com/gawrysz/piernik`
1. `git fetch gawrysz`
1. `git checkout --track gawrysz/somewhat_interesting_branch`

### Updating branch with changes from master (possibly other branch)
(assumes that `piernik_main` is a remote for https://github.com/piernik-dev/piernik)

1. `git pull piernik_main master`
1. `git checkout fargo`
1. `git rebase master`

### [[Known gfortran bugs that may affect Piernik]]

### [[Missing features]]