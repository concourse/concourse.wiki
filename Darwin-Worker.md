### Logging In

You can either go directly to it and run it (1), or do it all over SSH (2).

1. It's the Mac Pro (DX261) trash can in the Concourse area.

2. `SSH` into it using the DX261 user and the regular Concourse workstation password:

```sh
ssh DX261@DX261.local
```

### Restarting

1. From the physical machine:

```sh
sudo pkill concourse
./start
```

2. From SSH:

```sh
sudo pkill concourse
nohup ./start
```
