# Git Workflow

Always ensure that you checkout from the latest version of main branch

You can do as following:
1. `git checkout main` 
2. `git pull origin main` 
3. `git checkout -b [your_branch_name]`
4. make changes
... if you're ready to push commits to remote repo
5. `git push origin [your_branch_name]`

# Notice
- Please avoid using `git add .`, or at least check what files are staged using command `git status` before pushing your commit to remote repository.
- Refer to guidelines for meaningful commit messages [(like this one)](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)
- `git rebase` is encouraged (especially squash commits, or remove redundant commits), but make sure these commits have not been pushed to remote repository