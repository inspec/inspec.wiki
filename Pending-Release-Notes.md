## Enhancements

- Added `rocky` and `almalinux` Linux distributions to `service` resource. ([#5604](https://github.com/inspec/inspec/pull/5604))
- Added the ability to handle files without headers in the `csv` resource.  ([#5665](https://github.com/inspec/inspec/pull/5665))
- Added the option to establish connection using a UNIX socket in the `postgres_session` resource. ([#5664](https://github.com/inspec/inspec/pull/5664))
- We now build packages for Debian 11, macos 12, and Windows 11/2022. ([#5675](https://github.com/inspec/inspec/pull/5675))

## Bug Fixes

- Fixed the --tags filter for dependent profiles. ([#5657](https://github.com/inspec/inspec/pull/5657))
- Fixed the --controls filter for dependent profiles. ([#5656](https://github.com/inspec/inspec/pull/5656))
- Fixed the `opa_cli` and `opa_api` resources so they are able to verify an empty result. ([#5671](https://github.com/inspec/inspec/pull/5671))
