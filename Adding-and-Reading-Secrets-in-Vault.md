# Accessing Vault
TL;DR - Just run this:

```sh
bosh -e prod -d vault ssh vault/0
sudo su -
export PATH=/var/vcap/packages/vault:$PATH
export VAULT_SKIP_VERIFY=1
vault status
```

The detailed way: 
1. SSH into the `vault` machine under the `vault` deployment:

```sh
bosh -e prod -d vault ssh vault/0
```

2. Switch to the superuser

```
sudo su -
```

3. Put the `vault` package directory under `$PATH` so we don't need to provide the full path every time:

```sh
export PATH=/var/vcap/packages/vault:$PATH
```

4. Set `VAULT_SKIP_VERIFY=1`, so we don't need to specify `tls-skip-verify` all the time (vault is local 👍 ):

```sh
export VAULT_SKIP_VERIFY=1
```

5. Confirm that it's working by running 
```
vault status
``` 

## Reading Secrets

Secrets are stored under mount paths, like a directory structure. The structure of these directories is up to the system using Vault, and Concourse's prod case the secrets are stored under `/concourse` ( the [Vault path prefix](https://bosh.io/jobs/atc?source=github.com/concourse/concourse&version=4.2.1#p%3dvault.path_prefix) configuration), with subdirectories of each team name. Under each team path, there are per-pipeline mounts - eg. Concourse's main pipeline secrets live under `/concourse/main/main`


* `vault list [path]` 
 allows the listing of secrets under a path
* `vault read [path]`
 will read a secret at a given path


## Writing secrets


### Inline

#### with a single key
`vault write /concourse/main/mypipeline/foo value=foo`
will write a secret at the given path with the key `value` set to `foo`. You can then use `((foo))` in your pipeline, and the ATC will read the `value` key into your pipeline.

#### with multiple keys

`vault write /concourse/main/mypipeline/foo key=value key1=value1 ...`
will write a secret at the given path with the contents defined by the `key=value` pairs


### From a file

```
echo "this is an example" > myfile.txt
vault write /concourse/main/mypipeline/foo value=@./myfile.txt
```

## Moving Secrets

Source this function in your bash session:

```bash
vaultmv() {
  data=$(mktemp)
  vault read -format=json $1 | jq -r .data > $data
  vault write $2 @<(cat $data)
  vault delete $1   # comment this line out to make vaultcp!
  rm -f $data
}
```

Then just 

```bash
vaultmv old/location/of/key new/location/of/key
```