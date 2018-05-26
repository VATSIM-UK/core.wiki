[WIP - guide on how to review a PR]
As it stands, there is no official process for reviewing PRs and handling new bugs and features. This allows contributors to request features be implemented when they are only semi-complete, and for further technical debt to be accrued by asserting that the issues will be resolved in the next version of the feature (which they rarely are).
All feature PRs must be deployed and actively tested before being merged, whether that be in an alpha environment, or a local environment. Confirmation must be given, by adding a label to the PR) to verify that this has been completed.

All feature PRs must be reviewed by at least one person from systems who is familiar with the application (at the time of writing, Alex or Neil). Preferably, two reviews will be carried out where practical.

All feature PRs and major/minor releases must be carried out by the Web Systems Director unless the task has been explicitly delegated by the Web Systems Director (this is already the case). All hotfix PRs should also be carried out in the same manner, however emergency circumstances may circumvent this requirement.

It will be highly frowned upon if the submitter of a PR requests that it is merged in its current state, while there are outstanding changes. If the reviewer deems the changes necessary, they are clearly needed and useful, and must be implemented. Due to time limitations, it could be a long time before "v2" of that feature comes along, if ever.
A review on a PR does not mean in any way that the PR is free of bugs, or has been tested extensively. It is the submitter's responsibility to ensure that their code is free of bugs, especially after making changes following a review.

A review means that the reviewer has browsed the code and deployed the feature, and is happy with the how the feature has been written (i.e. it follows all documented processes, practices and protocols, is fully and appropriately tested etc.), that the front-end of the feature is of high quality and usable (paying attention to Human-Computer Interaction principles), and that the reviewer has not spotted any obvious bugs or errors. The reviewer will be doing general Usability Tests.

It is not the reviewer's responsibility to check every line of code and run browser tests against every possible scenario that could occur in the submitter's code. The submitter should have already done this, and this should also be carried out by automated tests.

Per the restrictions, all PRs must be deployed by at least one reviewer. At some point, we will look at deploying PRs to application containers automatically, so they can be easily accessed and reviewed. We are, however, restricted by budget. A list of potential providers can be found at https://docs.travis-ci.com/user/deployment#Supported-Providers 