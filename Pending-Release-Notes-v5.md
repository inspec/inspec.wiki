## New Features
- Added `inspec sign` command to enable creation of signed IAF files; aliased `inspec json` to `inspec export` command ([#5995](https://github.com/inspec/inspec/pull/5995))
- Added support for resource_id to all core resources ([#6126](https://github.com/inspec/inspec/pull/6126), [#6119](https://github.com/inspec/inspec/pull/6119), [#6115](https://github.com/inspec/inspec/pull/6115), [#6112](https://github.com/inspec/inspec/pull/6112), [#6111](https://github.com/inspec/inspec/pull/6111), [#6110](https://github.com/inspec/inspec/pull/6110), [#6109](https://github.com/inspec/inspec/pull/6109), [#6108](https://github.com/inspec/inspec/pull/6108), [#6107](https://github.com/inspec/inspec/pull/6107), [#6106](https://github.com/inspec/inspec/pull/6106), [#6105](https://github.com/inspec/inspec/pull/6105), [#6103](https://github.com/inspec/inspec/pull/6103), [#6102](https://github.com/inspec/inspec/pull/6102), [#6101](https://github.com/inspec/inspec/pull/6101))
- Added Podman support ([#6159](https://github.com/inspec/inspec/pull/6159))
- Added --enhanced-outcomes option ([#6145](https://github.com/inspec/inspec/pull/6145))
- Extended file format support for waivers (XLSX, JSON, CSV) ([#6193](https://github.com/inspec/inspec/pull/6193))
- Added Podman resources ([#6183](https://github.com/inspec/inspec/pull/6183))
- DSL keyword only_applicable_if added ([#6229](https://github.com/inspec/inspec/pull/6229))
## Enhancements
- Enhanced x509_certificate resource with new properties and matchers ([#6041](https://github.com/inspec/inspec/pull/6041))
- Enhanced `lxc` resource to test properties ([#6243](https://github.com/inspec/inspec/pull/6243))
## Bug Fixes
- Fixed `processes` resource to consider processes without path on Windows ([#6100](https://github.com/inspec/inspec/pull/6100))
- Fixed a situation in which having a dependency on the same profile at different versions could lead to misleading results ([#6074](https://github.com/inspec/inspec/pull/6074))
- Fixed `inspec sign` breaks when there is a period in the profile name ([#6261](https://github.com/inspec/inspec/pull/6261))
- Fixed `oracledb_session` resource compatibility with AIX C shell ([#6257](https://github.com/inspec/inspec/pull/6257))
- Prevent negative status from crashing launchctl service resource ([#6262](https://github.com/inspec/inspec/pull/6262))