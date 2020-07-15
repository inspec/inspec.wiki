## New Features
- When a runtime error occurs while loading a profile, instead of immediately terminating InSpec now reports the profile as "failed". https://github.com/inspec/inspec/pull/5128
## Improvements
- Updated the service resource in preparation of the coming macOS 11 Big Sur release https://github.com/inspec/inspec/pull/5130
## Bug Fixes
- Fixed a bug where having the `=` character in a CLI input would truncate the value passed to InSpec https://github.com/inspec/inspec/pull/5135
- In the `apt` resource, when parsing lists, ensured we skip unsupported `apt-cdrom` repos https://github.com/inspec/inspec/pull/5138
## Backward Incompatibilities
-
