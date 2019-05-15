The IP of the BOSH director is mapped to `bosh.concourse-ci.org`, having SSH exposed at the regular SSH port (`22`).

The private key that is authorized to log in as the `bosh` user can be found under our shared LastPass account under `Shared-Concourse/Prod GCP Key`.

That said, to SSH into the BOSH Director:

```sh
lpass show 'Shared-Concourse/Prod GCP Key' --notes > director-private-key
chmod 0400 director-private-key
ssh -i director-private-key bosh@bosh.concourse-ci.org
```