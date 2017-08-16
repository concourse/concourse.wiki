1. Download the Credhub CLI using `homebrew` by running:
`brew install cloudfoundry/tap/credhub-cli`

1. Log in to the prod Credhub instance
```bash
credhub login -u $(lpass show 2446893813945783618 --username) -p $(lpass show 2446893813945783618 --password) -s $(lpass show 2446893813945783618 --url)
```

1. Find the secrets you want.
1. ???
1. Profit