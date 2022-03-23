## New Features
-
## Improvements
-
## Bug Fixes
- Fixed `postgres_session` resource to allow query errors to be tested rather than treated as control failures. ([#5942](https://github.com/inspec/inspec/pull/5942))
- Fixed `oracledb_session` resource when query has empty result. ([#5943](https://github.com/inspec/inspec/pull/5943))
- Fixed command timeout ignored when used with sudo on ssh transport. (train [#727](https://github.com/inspec/train/pull/727))
## Backward Incompatibilities
-