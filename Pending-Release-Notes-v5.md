## New Features
- Added support for installing InSpec on RHEL 9. Scanning support already existed.  ([#6403](https://github.com/inspec/inspec/pull/6403))
- Add nftables resources ([#6499](https://github.com/inspec/inspec/pull/6499))
- train-kubernetes now ships with inspec, easing installation ([#6512](https://github.com/inspec/inspec/pull/6512))
- Updated Docker base image to be ubuntu 22.04 ([#6526](https://github.com/inspec/inspec/pull/6526))
- Docker base image support for Mac M1 ([#6541](https://github.com/inspec/inspec/pull/6541))
- Added ability to merge reporter configurations from both CLI and config ([#6568](https://github.com/inspec/inspec/pull/6568))

## Improvements
- Latest EULA changes for InSpec installers (Mac & Windows) ([#6709](https://github.com/inspec/inspec/pull/6709) [#6726](https://github.com/inspec/inspec/pull/6726))
- Added a new array splitting mode to the internal SimpleConfig parsing library ([#6489](https://github.com/inspec/inspec/pull/6489))
- Add `postgres_session` support for custom port with a socket connection ([#6494](https://github.com/inspec/inspec/pull/6494))
- Doc changes to clarify that command timeout default was withdrawn ([#6511](https://github.com/inspec/inspec/pull/6511))
## Bug Fixes
- Modified inspec archive to not check or export by default ([#6721](https://github.com/inspec/inspec/pull/6721))
- Fix for a profile gem dependency loading issue when a dependent gem is required inside profile libraries. ([#6408](https://github.com/inspec/inspec/pull/6408))
- Fix for when a profile dependency is specified with a version pin; no specific version format is required now ([6410](https://github.com/inspec/inspec/pull/6410))
- Fix for configuring headers on a http resource on Windows using remote transport ([#6484](https://github.com/inspec/inspec/pull/6484))
- Fix for `host` resource to resolve all ipaddresses on Windows ([#6481](https://github.com/inspec/inspec/pull/6481))
- Fix for `--reporter` option clobbering `--config` options instead of merging, ([#6568](https://github.com/inspec/inspec/pull/6568))
- Fix for failing controls not getting waived ([#6588](https://github.com/inspec/inspec/pull/6588))
- Fix for inspec exec fails with git fetcher if the current directory does not have `.git` directory([#6640](https://github.com/inspec/inspec/pull/6640))
- Fix for missing nil check for control variable in formatter's base ([#6629](https://github.com/inspec/inspec/pull/6629))
- Fix for waived controls are not getting waived (skipped) in case of failure at resource level ([#6588](https://github.com/inspec/inspec/pull/6588))

