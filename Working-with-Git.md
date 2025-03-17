Here is the preferred workflow for working with Git:

Team members can work independently or collaboratively on different parts of the project. To facilitate this, it is recommended to use separate branches for non-intersecting components.  
The workflow is as follows:
1. Switch to the main branch: `git switch -c <feature branch name>`. The `-c` option should be used only once; subsequent switches should omit it. Replace `<feature branch name>` with the appropriate branch name, e.g. `regression_test`.
1. Make the necessary changes to the current branch.
1. Save the modified files.
1. Add the files to Git: `git add <path to file>` or `git add -A` for all changed files.
1. Commit the changes: `git commit -m "Commit message"`. Ensure that the commit message is concise and clearly describes the changes.
1. Push the changes to GitHub: `git push`. If this is your first push to the branch, it does not exist on GitHub yet. In this case,  execute `git push --set-upstream origin <feature branch name>` (similar to `p.1`).
1. Create a pull request to the `main` branch. Navigate to the [Branches](https://github.com/oleksiimorozenko/event-risk-management/branches) page, locate your branch, click the `...` button, and select `New pull request`. Provide a detailed description of the changes you intend to implement, add reviewers, and scroll down to submit the pull request.