## New Features
-
## Improvements
- Allow named connections for `mssql_session` by no longer forcing a port. ([#5584](https://github.com/inspec/inspec/pull/5584))
- Updated platform support for postgresql resources. ([#5576](https://github.com/inspec/inspec/pull/5576))
## Bug Fixes
- Fixed misinterpretation of the year in expiration dates in waiver files. ([#5586](https://github.com/inspec/inspec/pull/5586))
## Backward Incompatibilities
- Revert inclusion of x25519 gem for SSH key exchange algorithm - causing segfaults. ([#5590](https://github.com/inspec/inspec/pull/5590))
