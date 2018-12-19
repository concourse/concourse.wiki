When a team requests us to add an external worker to Wings, proceed with asking for:

- the public key that they'll use in their workers; and
- the name of the team.

For our side, we need to provide them:

- the TSA public key; and
- the address of our TSA that their worker can connect to: `wings.pivotal.io:2222`.

Once the team gets back with the necessary info, proceed with changing the TSA's [team_authorized_keys](https://github.com/concourse/prod/blob/578d97e5e2f6d030f319cdad0a381a2635b2a7a0/deployments/wings.yml#L94-L102) session of the Wings deployment manifest, including the team's key.

With the file updated, trigger the Wings deployment pipeline: https://ci.concourse-ci.org/teams/main/pipelines/wings.
