## Deploying Concourse

* [Concourse Up](https://github.com/EngineerBetter/concourse-up) by
  [**@EngineerBetter.**](https://github.com/EngineerBetter.) A tool for easily
  deploying Concourse in a single command.

* [Concourse Helm
  Chart](https://github.com/kubernetes/charts/tree/master/stable/concourse). The
  latest stable Helm chart for deploying Concourse into k8s.

* [Concourse Formula](https://github.com/marco-m/concourse-ci-formula) by
  [**@marco-m.**](https://github.com/marco-m.) All-in-one Concourse installation
  using Vagrant and Virtualbox with S3-compatible storage and Vault secret
  manager.

* [BUCC](https://github.com/starkandwayne/bucc) by
  [**@starkandwayne.**](https://github.com/starkandwayne.) The `bucc` command
  line utility allows for easy bootstrapping of the BUCC stack (BOSH UA Credhub
  and Concourse). Which is the starting point for many deployments.

* [Concourse on AWS ECS](https://github.com/infrablocks/end-to-end-concourse-ci) by
  [**@InfraBlocks.**](https://github.com/infrablocks) Infrastructure code to deploy
  Concourse on AWS Elastic Container Service (ECS).

## Configuration management

* [`terraform-provider-concourse`](https://github.com/alphagov/terraform-provider-concourse) is a [Terraform provider](https://www.terraform.io/docs/providers/index.html) for managing Concourse pipelines and teams.

## Developing Resources

* [`ofcourse`](https://github.com/cloudboss/ofcourse) is a library and a project
  skeleton generator for making your own Concourse resources in Go, with an
  emphasis on testability. Written and maintained by
  [**@cloudboss**](https://github.com/cloudboss)

## Linters and validators

* [`pipecleaner`](https://github.com/alphagov/paas-cf/tree/master/tools/pipecleaner) is a command line tool for linting Concourse pipelines and tasks.

* [`dhall-concourse`](https://github.com/akshaymankar/dhall-concourse) is a tool for type checking Concourse pipelines using [the Dhall configuration language](https://github.com/dhall-lang/dhall-lang)

## Editor Plugins

* [concourse-vis package](https://atom.io/packages/concourse-vis), an **Atom**
  plugin to preview Concourse pipelines.

* [Concourse CI Pipeline
  Editor](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-concourse),
  a **VSCode** plugin to help with editing Concourse pipelines.

* [fly-lint.vim](https://github.com/cappyzawa/fly-lint.vim), a **Vim** plugin to
  lint Concourse pipelines

* [concourse\-pipeline\-jsonschema](https://github.com/cappyzawa/concourse-pipeline-jsonschema) is the Json Schema for Concourse Pipeline. This can complete and diagnose Concourse Pipeline by using with [yaml\-language\-server](https://github.com/redhat-developer/yaml-language-server)
  * [yaml\-language\-server](https://github.com/redhat-developer/yaml-language-server) is can be used in **VSCode**, **Atom**, **Eclipse**, **Emacs** and **Vim**