# Contributing to Cinc Client

This repository holds the build harness for Cinc Client, the community build of Chef Infra Client. We welcome contributions through merge requests on GitLab. See
<https://www.cinc.sh/contributing/> for more about contributing to the Cinc
Project.

Please sign off every commit under the
[Developer Certificate of Origin](https://developercertificate.org/) by
committing with `git commit -s`.

## Merge policy

This is the interim rule until the project publishes its governance model.

- Open a merge request for every change. Do not push straight to the default
  branch or to a release branch.
- Only Maintainers can merge into the default branch and the protected release
  branches.
- A Maintainer reviews the merge request first. The person who merges is not
  its author.
- The pipeline must pass before merge.
- We aim for two reviews on these products and will require them once GitLab
  approval rules are available to the project.
- In an emergency, such as a broken release or a security fix, a Maintainer
  may merge without review, including their own merge request. Say why on the
  merge request when you merge, and ask for a review afterwards.

## Merge request pipelines

- A merge request builds and tests Debian 13 x86_64 automatically, and that
  build must pass before merge.
- EL 10, Ubuntu 26.04, macOS 26 x86_64, macOS 27 aarch64 and Windows are
  optional and manual. Play the package job first, then its test job.
- After a macOS build, play the matching cleanup job.
- Release pipelines and runs triggered from outside a chef merge request still
  build every platform.
- A pipeline that a chef merge request triggers counts as a merge request
  pipeline, because the trigger sets `MR_PIPELINE`. Play the optional jobs in
  the downstream pipeline to test the other platforms.

## License

By contributing, you agree that your contributions will be licensed under the
Apache License, Version 2.0.
