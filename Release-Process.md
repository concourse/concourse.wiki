The [Release page](https://project.concourse-ci.org/release) shows each repository that has unreleased changes.

Each repository on the release page has the following information:

* The next milestone for the repository (as determined by sorting the milestone names).
* All pull requests and issues within that milestone.
* The number of commits that have been merged since the last commit that was tagged as a GitHub release.
* All pull requests associated to the above commits. This way we don't have to remember to put them in milestones; all merged PRs are accounted for automatically.

When viewing an individual repo, e.g. [concourse/concourse repo](https://project.concourse-ci.org/release/concourse), all issues and pull requests are broken down into the following tabs:

* To Do - open pull requests and issues in the milestone. These must be completed prior to releasing.
* Done - merged pull requests and closed issues that have not yet been documented.
* `release/documented` label - done PRs/issues that have been documented and added to the release notes.
* `release/undocumented` label - done PRs/issues that we have decided not to document.
* `release/no-impact` label - done PRs/issues that have no impact on the release (e.g. CI-only PRs or issues that were introduced but then fixed prior to shipping).

The goal of the release view is to burn through all issues/PRs in the "Done" column by adding the appropriate `release/*` label. Once the "To Do" and "Done" tabs are empty, we are ready to ship!

## Shipping core resource types

Core resource types must be shipped prior to shipping a Concourse version, as they are currently bundled into the core distribution.

For each core resource type listed (if any), assess their listed changes to determine if the release should be a **major**, **minor**, or **patch** release according to [semver](https://semver.org/). After making your decision, trigger the appropriate job in the resource's pipeline:

* [`bosh-io-release` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/bosh-io-release)
* [`bosh-io-stemcell` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/bosh-io-stemcell)
* [`cf` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/cf)
* [`docker-image` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/docker-image)
* [`git` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/git)
* [`github-release` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/github-release)
* [`hg` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/hg)
* [`mock` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/mock)
* [`pool` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/pool)
* [`registry-image` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/registry-image)
* [`s3` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/s3)
* [`semver` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/semver)
* [`time` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/time)
* [`tracker` pipeline](https://ci.concourse-ci.org/teams/resources/pipelines/tracker)

After each core resource types ships, it will automatically feed into the [main Concourse pipeline](https://ci.concourse-ci.org/teams/main/pipelines/concourse). This will produce a new Concourse release candidate that must make its way through the pipeline.

## Shipping Concourse

Concourse follows the following versioning scheme, again based on [semver](https://semver.org):

* A **major** bump must be done for backwards-incompatible changes, as per semver.
  * The scope of "backwards-incompatible" is limited to *core Concourse functionality*, i.e. pipeline definitions. Renaming flags or otherwise changing how Concourse is deployed does not necessarily constitute a major version bump.
* A **major** bump *may* be done for a release that has substantial new features, primarily ones that we think everyone should notice.
* A **minor** version bump must be done when there are new features that are backwards-compatible.
* A **patch** version bump must be done when the only changes are bug-fixes.

Based on the content of the release, determine what type of version bump the release warrants, and trigger one of the following jobs:

* [`minor` job](https://ci.concourse-ci.org/teams/main/pipelines/concourse/jobs/minor)
* [`major` job](https://ci.concourse-ci.org/teams/main/pipelines/concourse/jobs/major)

> Note: there is also a [`patch` job](https://ci.concourse-ci.org/teams/main/pipelines/concourse/jobs/patch), but it automatically triggers after each release to ensure we automatically start targeting the next patch version. So you should never have to run it yourself.

Unlike the semver jobs in the resource pipelines, these jobs *only bump the version* - they don't ship Concourse. After the version has been bumped the [`rc` job](https://ci.concourse-ci.org/teams/main/pipelines/concourse/jobs/rc) must run to actually create a candidate version to build build and test. This can take some time, so the semver jobs should be triggered as soon as we know what the next version will be - not when we're just about to ship.