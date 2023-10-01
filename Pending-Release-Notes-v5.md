## New Features

## Improvements
- Updated Docker base image to be ubuntu 22.04 ([#6526](https://github.com/inspec/inspec/pull/6526))
- Latest EULA changes for InSpec installers (Mac & Windows) ([#6709](https://github.com/inspec/inspec/pull/6709) [#6726](https://github.com/inspec/inspec/pull/6726))
- Added a new array splitting mode to the internal SimpleConfig parsing library ([#6489](https://github.com/inspec/inspec/pull/6489))
- Docker base image support for Mac M1 ([#6541](https://github.com/inspec/inspec/pull/6541))
- Added ability to merge reporter configurations from both CLI and config ([#6568](https://github.com/inspec/inspec/pull/6568))

## Bug Fixes
- Modified inspec archive to not check or export by default ([#6721](https://github.com/inspec/inspec/pull/6721))
- Fix for `--reporter` option clobbering `--config` options instead of merging, ([#6568](https://github.com/inspec/inspec/pull/6568))
- Fix for failing controls not getting waived ([#6588](https://github.com/inspec/inspec/pull/6588))
- Fix for inspec exec fails with git fetcher if the current directory does not have `.git` directory([#6640](https://github.com/inspec/inspec/pull/6640))
- Fix for missing nil check for control variable in formatter's base ([#6629](https://github.com/inspec/inspec/pull/6629))
- Fix for waived controls are not getting waived (skipped) in case of failure at resource level ([#6588](https://github.com/inspec/inspec/pull/6588))

