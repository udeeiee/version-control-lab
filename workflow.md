# git fetch and git pull

`git fetch` downloads updates from the remote repository and updates remote-tracking branches. It does not integrate those changes into your current branch.

`git pull` downloads updates and integrates them into your current branch. By default this usually uses a merge, though Git can be configured to rebase instead.

Use `git fetch` when you want to inspect remote changes before integrating them. Use `git pull` when you are ready to bring the remote changes into your current branch.