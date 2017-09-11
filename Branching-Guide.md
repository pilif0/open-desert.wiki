# Branching

The branching follows the [GitLab scheme](https://about.gitlab.com/2014/09/29/gitlab-flow/). There are three types of branches: `master`, `release/___`, and `feature/___`.

## Release Branches
* Contain the stable minor versions of the project.
* Based on the `master` branch.
* After the branching point, only serious bug fixes are applied.
* Names are `release/<major>.<minor>.x`.
* Patch versions on these branches are handled with tags.

## Feature Branches
* First merged into the `master` branch.
* Then get cherry-picked into the release branches if required (while increasing the patch version).