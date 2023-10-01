## New Features
-
## Improvements
- 
## Bug Fixes
- Fix for mongodb_session resource prints debug level of information in profile run result([#6752]https://github.com/inspec/inspec/pull/6752)
- Fix for inspec exec fails with git fetcher if current directory does not have .git directory ([#6750]https://github.com/inspec/inspec/pull/6750)
- Modified inspec archive to not check or export by default ([#6720](https://github.com/inspec/inspec/pull/6720))
- Latest EULA changes for InSpec installers (Mac & Windows) ([#6725](https://github.com/inspec/inspec/pull/6725) [#6710](https://github.com/inspec/inspec/pull/6710))
- Fix for `service` resource on `amazonlinux2022` ([#6017](https://github.com/inspec/inspec/pull/6017))
- Fix for inspec json command populating inputs ([#6059](https://github.com/inspec/inspec/pull/6059))
- Fixed `processes` resource to consider processes without path on Windows ([#6103](https://github.com/inspec/inspec/pull/6103))
- Fixed a situation in which having a dependency on the same profile at different versions could lead to misleading results ([#6163](https://github.com/inspec/inspec/pull/6163))
## Backward Incompatibilities
- Upgraded to Ruby 3.1 for InSpec 4; Dropped EOL 2.7 ([#6713](https://github.com/inspec/inspec/pull/6713))

