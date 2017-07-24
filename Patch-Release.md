* Create a milestone that contains the features that will be released.
* Create an issue with the `chore` tag and start it.
* Branch off `concourse/concourse` from the tag version you are creating a patch for
* Create branches on component repos (eg `atc`, `fly`, `baggageclaim`) for the specific patch release based off the tagged versions.
* Bump the submodules on `concourse/concourse` and make a bump commit for the release issue created.
* Update the [`main`](https://github.com/concourse/pipelines/blob/master/ci.concourse.ci/concourse.yml) pipeline to point to this branch with the patch of `concourse/concourse`. Let it run through.
  
  *WARNING:* If there are migrations that need to be rolled back for the `bosh-deploy` job. Don't do anything to `concourse-prod`. Create a new bosh deployment manifest from `concourse.yml` and give it a unique deployment name. Then update the `bosh-deploy` job to use that its deployment manifest. Remember that credhub is used to store the deployment variables, so you may have to change reference that are relative to `concourse-prod` to be absolute paths. For example, `((hello_world))` becomes `((/concourse-prod-bosh/concourse-prod/hello-world))`.
* Revert the pipeline back to the original unmodified pipeline.
* Cherry-pick commits back to `master` if they need to be.
