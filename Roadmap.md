# TODO

This is a placeholder for a broader view into our strategy for Concourse, probably for a given year at a time.

In lieu of this document being finished, you can collect information from the following sources:

* [Milestones](https://github.com/concourse/concourse/milestones), which on occasion have estimated due dates.
* Our [Project website](https://project.concourse-ci.org/), which shows all of our backlogs.
  * The [Issue graph](https://project.concourse-ci.org/graph) is a bird's eye view of all GitHub issues and how they're related to one another. This is used to identify and visualize related 'problem spaces', which ultimately feeds into our product planning.
  * The [Release page](https://project.concourse-ci.org/release) shows what the 'next' release is for each repo, shows which PRs and issues will be in it.

We also have the experimental beginnings of a roadmap available in our [Roadmap GitHub project](https://github.com/concourse/concourse/projects/13). This may soon be retired in favor of this document.

## Team Focuses

The following is a rough assessment of the current focuses of each team.

* **Runtime**:
  * Current: resiliency, backend flexibility (i.e. enabling K8s/Tekton as a backend)
    * stop re-using check containers
      * caching between checks
      * introduce 'artifact' concept to generalize backend volume lifecycle
    * efficiency improvements
      * better streaming: compression, parallel streaming, etc.
      * viral cache propagation on-demand (to minimize network streaming)
    * kubernetes worker backend
      * inputs/outputs, container images
  * Near-term:
    * job scheduling/queueing
    * figure out what to do about btrfs stability issues
    * performance/longevity testing
  * Long-term:
    * directly embed and use containerd instead of gdn
* **UX**:
  * Current: UX polish and code due diligence
    * navigation pathways
      * return of the sidebar
      * omni-search for quickly jumping
      * improve dashboard filtering
    * responsive design polish (i.e. mobile)
    * refactor driven by features
      * removing CSS files in favor of something more testable
      * extract more testable view abstraction
      * re-usable set of design abstractions/style guide, e.g. pause button
      * ...all in service of improving contributability
  * Near-term:
    * Build output rendering performance
    * Build page redesign
  * Long-term:
    * Spatial pipeline view
    * Communication between pipeline operators
* **Core/API**:
  * Current: fixing broken windows in the architecture
    * decouple the API from the core mechanics
      * check queue
    * introduce a better boundary between core and runtime volume/container lifecycle
    * re-implement the scheduler algorithm
      * needs: re-triggering builds
  * Near-term:
    * figure out what to do about tokens (max length?)
  * Long-term:
    * resources v2 (v3?)
    * resource composition: spaces, notifications, triggers, etc.