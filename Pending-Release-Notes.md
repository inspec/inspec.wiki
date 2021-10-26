## New Features

- Added support for testing Cassandra DB configurations and CQL commands. ([#5683](https://github.com/inspec/inspec/pull/5683))
- Added the CLI option `--filter-waived-controls` to increase execution speed when using waivers. ([#5327] (https://github.com/inspec/inspec/pull/5327))
- Integrated `inspec check` with Cookstyle. ([#5618](https://github.com/inspec/inspec/pull/5618))

## Enhancements

- Restored support for Ubuntu 16.04 packages and testing. ([#5689](https://github.com/inspec/inspec/pull/5689))

## Bug Fixes

- Resolved case-sensitivity issue for Windows `users` and `group` resources. ([#5667](https://github.com/inspec/inspec/pull/5667))
- Fixed the **oracledb_session** resource when invoking a query using OS user and DB role.([#5702](https://github.com/inspec/inspec/pull/5702))
- Additional **oracledb_session** resource fixes. ([#5706](https://github.com/inspec/inspec/pull/5706)) 