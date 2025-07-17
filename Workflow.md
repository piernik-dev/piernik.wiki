We suggest to follow the guidelines below to make all our lives easier while developing the Piernik code.

### Set up your Piernik
* Sign up at GitHub.
* Store your SSH key.
* Fork your branch from the [main Piernik repository](https://github.com/piernik-dev/piernik).
* Clone local working copy from your branch `git clone git@github.com:my_username/piernik.git [destination_directory]`.
* Inside `destination_directory` you can add remotes:
   * Main Piernik repository: `git remote add piernik_main git@github.com:piernik-dev/piernik.git`.
   * (Optional) repositories of other users, like `git remote add gawrysz https://github.com/gawrysz/piernik`.

### Develop new, exciting features
* In your working directory switch to main branch: `git checkout master`.
* Create a new branch and switch to it: `git checkout -b feature_or_issue`.
* Edit, add/remove files, compile and test your changes.
* When you finish some part of work, commit it to the local repository: `git commit -am "first commit"` (`-a` automatically adds all modified files).
* For each logical part of your work edit, add/remove files, compile and test your changes, then `git commit -m "more work ..."`. Avoid unnecessary changes, minimize the impact to the core Piernik files.
* When you're ready to make your branch public, push it to your GitHub repository: `git push --set-upstream origin feature_or_issue`.
* If you think your work is finished, run all the CI tests. These tests used to be executed on the Jenkins server, now all are available via `make`.
    * `make CI` – Executes all tests from categories _QA_, _artifacts_ and _gold_ sequentially (unless some error breaks execution).
    * `make -j CI` – Does the same thing, just in parallel. It loves a lot of CPU cores and a lot of RAM.
    * `make help` – Tells which tests belong to which category.
    Try to make all these happy – it is worth to fix all warnings too. 
* File pull request from GitHub interface; if it is more than one commit, don't forget to describe the point of your pull request. Make sure that the changeset of your pull request matches what you intended to push upstream.
* Wait a while for a positive review from some experienced PDT members.
* If you did some work in your `master` branch, check how much it differs from the main repository with `git diff piernik_main/master master`.

### Review pull requests
* Look what other people have contributed.
* Accept pull request if you're pretty sure it is good.
* Delete branches which were used for already accepted pull requests:
    * remote: either click on the pull request's page or `git push origin :merged_feature`.
    * local: `git branch -d merged_feature` (after you've merged from main piernik repository, see next chapter).
    * delete branches deleted by others: `git fetch -p --all`, `git remote prune repo_name`.

### Merge upstream
* Switch to main branch in your working copy: `git checkout master`.
* Merge what was accepted in the main Piernik repository: `git pull piernik_main master`.
* If you have some work-in-progress, you may want to adapt it to the updated `master` branch:
    * Checkout it: `git checkout unfinished_feature`.
    * Merge with `master` branch: `git merge master` (or `git rebase master` if haven't pushed this branch yet).
    * Tip: `git commit --amend` is allowed as long as you haven't pushed this branch yet.

### Use your branches that are not yet merged to the main Piernik tree
* (Preferred) switch to your `master` branch: `git checkout master`. You can also start from the branch that is mostly related to the work, you're plan to do.
* Create new branch: `git checkout -b amazing_stuff`.
* Merge appropriate branches: `git merge feature_or_issue [ bugfix_1 [...] ]` (add `master` here if your branch has been started from some other branch).
* Continue until ready, then issue a pull request.

### Undoing things
* Undo local modifications that are not staged: `git checkout modified_file`.
* Undoing `git add`: `git reset HEAD -- staged_file`.
* Undoing `git commit` (or `git merge` or other commiting commands) `git reset --soft HEAD~1`.
* more on [undoing](http://sethrobertson.github.io/GitFixUm/fixup.html).

### Tips and tricks
* Use [aliases](https://git.wiki.kernel.org/index.php/Aliases) or [shell completions](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash) for git commands. Note that `git-completion.bash` may already exist somewhere in your Linux distribution.
* Print current branch in your prompt: add `$(__git_ps1)` somewhere to `$PS1` in your `.bashrc` if you use `git-completion.bash`
* `gitk --all` will show you graph of all commits with local and remote branches as well as stashes.
* `git log` can also print graphs when called with appropriate switches.
* Use [`git stash save "unfinished_work"`](http://git-scm.com/book/en/Git-Tools-Stashing) when you're not ready to commit and want to save your work-in-progress. Stash is also useful if you're not sure to which branch you want to commit some particular changeset.
* Use [`git bisect`](https://www.kernel.org/pub/software/scm/git/docs/git-bisect.html) to find when something was broken if you know it was working long, long time ago and hasn't been checked by tests run by Jenkins.
* Use `git cherry-pick` if you think there is something valuable in an rejected pull request or an abandoned branch.
* Use private branch (say `git checkout amazing_stuff; git checkout -b amazing_stuff_DEBUG`) to keep pieces of code used for debugging (i.e. extra write statements), rebase it whenever you commit to the main branch, delete after you've done with the main branch.
