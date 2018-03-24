# Overview

When you pick up an issue to work on, it will already have been triaged with the branch name you should use, and the branch you should use as a base. Typically, this will follow [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) principles.

If you wish to start contributing, visit [https://github.com/VATSIM-UK/core/wiki/Reporting-and-Tracking-Issues](https://github.com/VATSIM-UK/core/wiki/Reporting-and-Tracking-Issues) for information on picking up new issues to work on.

# Branching

* A new feature should branch from `develop` to `feature/<JIRA-ISSUE-ID>-<name>`
* On completion, it will be merged (`--no-ff`) with `develop`
* Final testing before release occurs on `release/<version>` branches
* Once a branch has been merged, it should not receive any further commits, regardless of how much time has passed - to contribute further, you will need to start another branch off of `develop`

# Committing

* All code changes should be specific to the issue the branch/PR is for. If they address a separate issue, you should either use a separate branch, or check before you use the same branch for both issues.
* For guidance on how to describe and format your commits, see [https://chris.beams.io/posts/git-commit/](https://chris.beams.io/posts/git-commit/).
* Until you submit a PR, your branch is yours, regardless of whether it has been pushed. Feel free to rebase and force push as necessary to clean things up, unless you have submitted a PR, or unless someone else is working with you on the same branch.

# Testing

All code should be covered by the appropriate tests. For guidance on testing your code, visit [https://github.com/VATSIM-UK/core/wiki/Testing](https://github.com/VATSIM-UK/core/wiki/Testing).

## Pull Requests

Any pull requests should be for issues that you have been assigned (see [https://github.com/VATSIM-UK/core/wiki/Reporting-and-Tracking-Issues](https://github.com/VATSIM-UK/core/wiki/Reporting-and-Tracking-Issues). If you want to contribute something which doesn't yet have an issue, please first open an issue and wait for it to be approved and assigned.

Please be aware of the following:
* Any configuration changes or additional deployment steps must be added to the `README.md` file.
* The PR title should describe the change that has been made, and should include the JIRA issue tag (e.g. `CORE-33 Documentation Updates`).
* The PR description should confirm what changes have been made, and include an explanation for any aspects of the PR you believe require clarification.
* You should be prepared to answer any questions about your PR when it is reviewed, and to make any requested changes. Sometimes, you may disagree with a requested change - as the developer of the code, you may understand the code better, and be able to provide a counter-argument. Discussion is encouraged where there is not a general consensus.
* Sometimes, it may be beneficial when working on a large issue with multiple contributors to open a new PR, and mark it with [WIP]. WIP PRs will not be reviewed or merged until the [WIP] has been removed.
