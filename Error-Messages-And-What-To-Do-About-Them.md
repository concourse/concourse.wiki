## Overview

This page lists error messages and possible remedies. It is assumed that standard issues have been checked and resolved, such as:
* lack of disk space
* running out of memory or swap


## max containers reached

This is seen when...

To resolve do...


## unknown handle

This is seen when...

To resolve do...


## failed to construct client connection: ssh: handshake failed: remote host public key mismatch

### Overview

The workers connect to the master using an ssh-like protocol. This is authenticated using private/public keys. The worker knows in advance what the master's public key is, so as to prevent a MITM attack. The master has a list of workers' public keys.

### Cause of "remote host public key mismatch"

This is seen on the concourse worker when the tsa_host_key.pub file on the worker, which contains the SSH public key, is a mismatch for the tsa_host_key file on the concourse master which contains the SSH private key.

Check this by doing "ssh-keygen -elf tsa_host_key" on the master, and compare with "ssh-keygen -elf tsa_host_key.pub" on the agent. Also, try running "ssh -p 2222 -v cicd-master" on the agent and check what you see in the output for "debug1: Server host key:"

### Resolve

Put the correct public key on the worker, or the correct private key on the master. If necessary, generate a new key pair: https://concourse-ci.org/concourse-generate-key.html
