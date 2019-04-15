The [Release page](https://project.concourse-ci.org/release) in Cadet is central to our release process.

The first page shows each repository that has unreleased changes. This is determined by comparing their `master` branch to the last commit that was tagged with a GitHub release, and finding all the merged PRs that reside in the diff.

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

## Shipping Concourse

After all of the core resource types have been published, they will automatically feed into the [main Concourse pipeline](https://ci.concourse-ci.org/teams/main/pipelines/concourse).