We suggest to follow the guidelines below to make all our lives easier while developing the Piernik code.

### Set up your Piernik
* Sign up at GitHub.
* Store your SSH key.
* Fork your branch from the [main Piernik repository](https://github.com/piernik-dev/piernik).
* Clone local working copy from your branch `git clone git@github.com:my_username/piernik.git [destination_directory]`.
* Add remotes:
   * Main Piernik repository: `git remote add piernik_main git@github.com:piernik-dev/piernik.git`.
   * (Optional) repositories of other users, like `git remote add gawrysz https://github.com/gawrysz/piernik`.

### Develop new, exciting features
* In your working directory switch to main branch: `git checkout master`.
* Create a new branch and switch to it: `git checkout -b feature_or_issue`.
* Edit, add/remove files, compile and test your changes.
* When you finish some part of work, commit it to the local repository: `git commit -am "first commit"` (`-a` automatically adds all modified files).
* For each logical part of your work edit, add/remove files, compile and test your changes, then `git commit -m "more work ..."`.
* When you're ready to make your branch public, push it to your GitHub repository: `git push --set-upstream origin feature_or_issue`.
* If you think your work is finished, file pull request from GitHub interface; if it is more than one commit, don't forget to describe the point of your pull request. Make sure that the changeset of your pull request matches what you intended to push upstream.
* Wait a while and check if your pull request gets green light from Jenkins test suite.
* If there are problems, commit fixes until Jenkins becomes happy.
* Tip: you can leave a comment in your pull request `test this please` to trigger Jenkins to redo tests without new commits.

### Review pull requests
* Look what other people have contributed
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

### Undoing things
* Undoing `git add` ...
* Undoing `git commit` (or `git merge` or other commiting commands) ...

### Tips and tricks
* use shell completions or aliases for git commands
* print current branch in your prompt
* `gitk --all` will show you all local and remote branches as well as stashes
* `git log` can also print graphs when called with appropriate switches
* use stash
* use bisect
* use cherry-pick if you think there is something valuable in an rejected pull request or an abandoned branch
* use private branch (say `git checkout amazing_stuff; git checkout -b amazing_stuff_DEBUG`) to keep pieces of code used for debugging (i.e. extra write statements), rebase it whenever you commit to the main branch, delete after you've done with the main branch
