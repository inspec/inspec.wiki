## New Features
- Reporting faulty profiles instead of crashing: when InSpec cannot load a profile, it now logs the failed profile instead of terminating InSpec entirely https://github.com/inspec/inspec/pull/5128
## Improvements
- Updated the service resource in preparation of the coming macOS 11 Big Sur release https://github.com/inspec/inspec/pull/5130
## Bug Fixes
- Fixed a bug where having the `=` character in a CLI input value would break InSpec https://github.com/inspec/inspec/pull/5135
- In the `apt` resource, when parsing lists, ensured we skip unsupported `apt-cdrom` repos https://github.com/inspec/inspec/pull/5138
## Backward Incompatibilities
-

v. 4.22.0
