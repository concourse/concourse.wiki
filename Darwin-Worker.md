### Logging In

1. Be in the San Francisco Office at the desk right in front of Orion (Kim's desk). Or `ssh pilot@10.80.139.53`.
1. Plug the Mac Mini (labeled `Concourse Worker`) into a screen/keyboard/mouse.
1. `lpass ls 8943369341559362277`

### Restarting

1. Open terminal
1. `cd /Users/pilot/worker`
1. `sudo /Users/pilot/go/bin/concourse worker --work-dir ./workdir --tsa-host ci.concourse.ci --tsa-public-key ./tsa_public_key --tsa-worker-private-key worker_key`
