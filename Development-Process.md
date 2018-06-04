# Introduction

This document outlines the development process for the application.

# Development and Releases

After development of a feature (per [Contributing](https://github.com/VATSIM-UK/core/wiki/Contributing)), it will usually be merged into the `develop` branch with any other merged features.

Once the `develop` branch is at a stage where it is ready to be released, a new release branch will be created, and will go through release testing before being merged to `master`. During release testing, the Web Services Focus Group may be involved to help test any relevant changes.

The latest commit on `master`, `develop` and any release branch should always be deployable, and any commits on the `master` and `develop` branches should usually be merged in, rather than committing directly to those branches.

# Branching

Branching is done based on http://nvie.com/posts/a-successful-git-branching-model/. Differences: hotfixes and releases are merged into master, and master is merged into development. Hotfixes and releases are never merged directly into development.

Develop will always be used for the next release. If multiple releases are planned, a support branch will exist. For example, if master is v1.0, develop reflects what will be included in v1.1. However, if feature X is planned for v1.2 and is ready to merge, it will be merged into support/1.2, which is merged from develop. This is particularly useful for our v4.0.0 release.