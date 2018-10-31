1. SSH into the `vault` machine under the `vault` deployment:

```sh
bosh -e prod -d vault ssh vault/0
```

2. Switch to the super user

```
sudo su -
```

3. Put the `vault` package directory under `$PATH` so we don't need to provide the full path every time:

```sh
export PATH=/var/vcap/packages/vault:$PATH
```

4. Set `VAULT_SKIP_VERIFY=1` so we don't need to specify `tls-skip-verify` all the time:

```sh
export VAULT_SKIP_VERIFY=1
```

5. Confirm that it's working by listing available paths:

```sh
vault list /concourse/main
Keys
----
concourse/
images/
main/
monitoring-stats/
prs/
reconfigure-pipelines/
resources/
wings/
```
