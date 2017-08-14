This is managed via bosh deployment in the `concourse.yml` manifest.

Uses:

* [concourse-windows-release](https://github.com/pivotal-cf-experimental/concourse-windows-release)
* [gcp windows stemcell](http://bosh.io/stemcells/bosh-google-kvm-windows2012R2-go_agent)

# Setup

When the worker is recreated, it needs to have dependencies installed on it to run our tests. The only dependency [installed is go-lang](https://ci.concourse.ci/teams/main/pipelines/main/jobs/install-go-windows) for Windows. It is not automated, so manually trigger it if you start seeing windows builds with the error `'go' is not recognized as an internal or external command,operable program or batch file.`