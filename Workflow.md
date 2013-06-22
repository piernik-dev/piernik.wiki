We suggest to follow the guidelines below to make all our lives easier while developing the Piernik code.

### Set up your Piernik
* sign up at github
* store your SSH key
* fork your branch
* clone local working copy from your branch
* add remotes

### Develop  features
* `git checkout master`
* `git checkout -b feature_or_issue`
* edit, add/remove files
* `git commit -am "first commit"`
* `git push --set-upstream origin feature_or_issue`
* edit, add/remove files
* `git commit -m "more work ..."`
* `git push`
* file pull request
* check what Jenkins says
* commit fixes until Jenkins becomes happy

### Review pull requests
* look what other people contributed
* accept pull requests if you're pretty sure it is good
* delete branches which were used for pull requests (both remote and local)

### Merge upsteram
* `git checkout master`
* `git pull piernik_main master`
* `git checkout unfinished_feature`
* `git merge master` or `git rebase master` if haven't pushed 
* `git commit --amend` allowed as long as you haven't pushed

### Use your branches that are not yet merged to the main Piernik tree
* `git checkout master`
* `git checkout -b amazing_stuff`
* `git merge feature_or_issue [ bugfix_1 [...] ]`
* continue until ready

### Tips and tricks
* use shell completions or aliases for git commands
* print current branch in your prompt
* `gitk --all` will show you all local and remote branches as well as stashes
* `git log` can also print graphs when called with appropriate switches
* use stash
* use bisect
* use cherry-pick if you think there is something valuable in an rejected pull request or an abandoned branch
* use private branch (say `git checkout amazing_stuff; git checkout -b amazing_stuff_DEBUG`) to keep pieces of code used for debugging (i.e. extra write statements), rebase it whenever you commit to the main branch, delete after you've done with the main branch
