## New Features
- Add `selinux` resource with basic feature support ([#5458](https://github.com/inspec/inspec/pull/5458))
- Add selinux resource support for modules and booleans ([#5463](https://github.com/inspec/inspec/pull/5463))
- New input option pattern added for DSL and metadata inputs ([#5466](https://github.com/inspec/inspec/pull/5466))
- Added new property `members_array` for group & groups resources. ([#5479](https://github.com/inspec/inspec/pull/5479))
- Read the username and port from .ssh/config file and replace if present ([train #659](https://github.com/inspec/train/pull/659))
## Improvements
-
## Bug Fixes
- Switch to GNU timeout-based implementation of SSH timeouts (train [#679](https://github.com/inspec/train/pull/679))
- Fix for group resource when member does not exist ([#5470](https://github.com/inspec/inspec/pull/5470))
## Backward Incompatibilities
-
