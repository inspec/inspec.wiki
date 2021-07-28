## New Features
- Added support for Open Policy Agent: added resources `opa_cli` and `opa_api`. ([#5592](https://github.com/inspec/inspec/pull/5592))
- Added `mongodb_session` resource and docs. ([#5572](https://github.com/inspec/inspec/pull/5572))
- Added `--tags` option to CLI exec command to filter controls by tag. ([#5596](https://github.com/inspec/inspec/pull/5596))

## Improvements
- The `mssql_session` resource now allows named connections by no longer forcing a port. ([#5584](https://github.com/inspec/inspec/pull/5584))
- The PostgreSQL resources (postgres_session, postgres_conf, postgres_hba_conf, and postgres_ident_conf) now work with Windows. ([#5576](https://github.com/inspec/inspec/pull/5576))

## Bug Fixes
- Fixed a bug where the year in an expiration date was misinterpreted in waiver files. ([#5586](https://github.com/inspec/inspec/pull/5586))

## Backward Incompatibilities
- Reverted adding the x25519 gem which adds the ED25519 SSH key exchange algorithm because it was causing segmentation faults. ([#5590](https://github.com/inspec/inspec/pull/5590))
