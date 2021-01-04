## New Features
-
## Improvements
- The `parse_config` resource now accepts `[ ]` characters to allow you to access settings that contain dots. Thanks [@rgeissert](https://github.com/rgeissert)! ([#5252](https://github.com/inspec/inspec/pull/5252))
- The gemspec now allows use with Ruby 3.0, opening the way for future testing ([#5357](https://github.com/inspec/inspec/pull/5357))
- Updated RSpec dependency to 3.10 ([#5342](https://github.com/inspec/inspec/pull/5342))
- With the `sqlcmd` utility now being available on MacOS and Linux, the `mssql_session` resource platform support has been expanded to include those platforms. Thanks [@kclinden](https://github.com/kclinden)! ([#5366](https://github.com/inspec/inspec/pull/5366))
## Bug Fixes
- Replace mentions of ChefDk with Chef Workstation in docs ([#5352](https://github.com/inspec/inspec/pull/5352))
## Backward Incompatibilities
- Removed MacOS 10.13 from the build matrix ([#5311](https://github.com/inspec/inspec/pull/5311))
