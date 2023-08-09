## New Features
- Added support for installing InSpec on RHEL 9. Scanning support already existed.  ([#6403](https://github.com/inspec/inspec/pull/6403))
- Add nftables resources ([#6499](https://github.com/inspec/inspec/pull/6499))
- train-kubernetes now ships with inspec, easing installation ([#6512](https://github.com/inspec/inspec/pull/6512))
## Improvements
- Added a new array splitting mode to the internal SimpleConfig parsing library ([#6489](https://github.com/inspec/inspec/pull/6489))
- Add `postgres_session` support for custom port with a socket connection ([#6494](https://github.com/inspec/inspec/pull/6494))
## Bug Fixes
- Fix for a profile gem dependency loading issue when a dependent gem is required inside profile libraries. ([#6408](https://github.com/inspec/inspec/pull/6408))
- Fix for when a profile dependency is specified with a version pin; no specific version format is required now ([6410](https://github.com/inspec/inspec/pull/6410))
- Fix for configuring headers on a http resource on Windows using remote transport ([#6484](https://github.com/inspec/inspec/pull/6484))
- Fix for `host` resource to resolve all ipaddresses on Windows ([#6481](https://github.com/inspec/inspec/pull/6481))
- Fix for `--reporter` option clobbering `--config` options instead of merging, ([#6568](https://github.com/inspec/inspec/pull/6568))
- Fix for failing controls not getting waived ([#6588](https://github.com/inspec/inspec/pull/6588))
