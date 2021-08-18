## New Features

- Added support for Open Policy Agent: added resources `opa_cli` and `opa_api`. ([#5592](https://github.com/inspec/inspec/pull/5592))
- Added `mongodb_session` resource and docs. ([#5572](https://github.com/inspec/inspec/pull/5572))
- Added `--tags` option to CLI exec command to filter controls by tag. ([#5596](https://github.com/inspec/inspec/pull/5596))

## Improvements

- The `mssql_session` resource now allows named connections by no longer forcing a port. ([#5584](https://github.com/inspec/inspec/pull/5584))
- The PostgreSQL resources (postgres_session, postgres_conf, postgres_hba_conf, and postgres_ident_conf) now work with Windows. ([#5576](https://github.com/inspec/inspec/pull/5576))

## Bug Fixes

- Fixed a bug that caused the year in an expiration date to be misinterpreted in waiver files. ([#5586](https://github.com/inspec/inspec/pull/5586))

## Bug Fixes

- Fixed range based filtering in filter tables ([#5598](https://github.com/inspec/inspec/pull/5598))
- Fixed `apache_conf` issue when Server Root is not present in configuration ([#5601](https://github.com/inspec/inspec/pull/5601))
- Fixed `--insecure` not working when `exec`ing a profile ([#5600](https://github.com/inspec/inspec/pull/5600))
- Fixed `inspec --chef-license=accept` invocation to only show license accepted message and not show usage message ([#5609](https://github.com/inspec/inspec/pull/5609))

## Backward Incompatibilities

- Reverted adding the x25519 gem which adds the ED25519 SSH key exchange algorithm because it was causing segmentation faults. ([#5590](https://github.com/inspec/inspec/pull/5590))