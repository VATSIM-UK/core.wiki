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

Please use the following workflow for pull requests:

* Fork the project into your personal space on GitHub.com
* Create a new branch. You should include the JIRA issue ID in your branch name (e.g. `CORE-33-<branch name>`).
 * The exception to this is where an entire feature is being tackled, spanning multiple issues.  In this case you can create a feature branch which links up to the feature's associated JIRA 'Epic' Issue ID (e.g. `feature/CORE-33-<branch name>`)
* Commit your changes
* **Add any important steps that must be followed on deployment to the README.md file**
* Push the commit(s) to your fork
* Submit a Pull Request (PR) to **our** development branch
* The PR title should describe the change that has been made.
  * If you have **not** named your branch in way that links to the task's associated JIRA Issue, you **must** include the JIRA Issue ID in the PR's title. (e.g. `CORE-33 Documentation Updates`). *If your branch is linked to a JIRA issue, your associated Pull Request will be automatically linked*.
* The PR description should confirm what changes have been made, how you know they're correct (with references)
* It is expected that all submissions have associated test cases.
* Be prepared to answer any questions about your PR when it is reviewed for acceptance.

Sometimes, it may be beneficial when working on a large issue with multiple contributors to open a new PR, and mark it with [WIP]. WIP PRs will not be reviewed or merged until the [WIP] has been removed.
