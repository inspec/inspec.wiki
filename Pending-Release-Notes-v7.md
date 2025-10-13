Release Date: 17th October, 2025
## New Features
- ### Resource Modernization in InSpec 7

   InSpec 7 introduces **resource modularization**, removing multiple resource types (Elasticsearch ([#7188](https://github.com/inspec/inspec/pull/7188)), Podman ([#7238](https://github.com/inspec/inspec/pull/7238)), MongoDB ([#7169](https://github.com/inspec/inspec/pull/7169)), IBM DB2 ([#7190](https://github.com/inspec/inspec/pull/7190)), RabbitMQ ([#7183](https://github.com/inspec/inspec/pull/7183)), Sybase ([#7171](https://github.com/inspec/inspec/pull/7171)), Docker ([#7170](https://github.com/inspec/inspec/pull/7170)), and OPA ([#7314](https://github.com/inspec/inspec/pull/7314))) from the InSpec core and implements a **gem-based resource pack architecture** ([#7096](https://github.com/inspec/inspec/pull/7096)). The new system provides automatic fallback mechanisms to dynamically install resource pack gems when resources are not found in core, ensuring backward compatibility([#7097](https://github.com/inspec/inspec/pull/7097)). Enhancements include **auto-resolution of gem conflicts** ([#7258](https://github.com/inspec/inspec/pull/7258)), **dependency and source management for gem-based resources** ([#7244](https://github.com/inspec/inspec/pull/7244)), **specific version usage for gem-based resources** ([#7239](https://github.com/inspec/inspec/pull/7239)) and **vendor support** ([#7355](https://github.com/inspec/inspec/pull/7355)). Documentation updates provide **guidance and troubleshooting steps** for resource pack dependencies ([#7274](https://github.com/inspec/inspec/pull/7274), [#7278](https://github.com/inspec/inspec/pull/7278)).

  This modular approach makes the InSpec core leaner while maintaining full profile compatibility and enabling independent development and delivery of future resource packs.
- ### Licensing changes for InSpec 7
   To use Chef InSpec 7, depending on the InSpec distribution you install, you may also need a license.
   - Official distributions, such as the Chef Habitat package for InSpec 7, don't require a license.
   - If you install InSpec through an undistributed package, such as the inspec gem, you must add a license.
   You can't manually enable or disable licensing. The licensing requirements are determined by the distribution.
- ### SOCKS5 Kerberos Support ([#7554](https://github.com/inspec/inspec/pull/7554))
  - Added CLI options for SOCKS proxy with Kerberos authentication (`--socks-proxy`, `--socks-version`)
  - Support for `socks5h://` protocol
  - Kerberos authentication support for SOCKS5 connections


## Improvements
- Enhanced Logging with Trace Level Support

  InSpec now supports trace-level logging through the `--log-level` flag, providing the most detailed debugging traces for troubleshooting complex profile execution and resource loading issues. ([#7513](https://github.com/inspec/inspec/pull/7513))
- Improved error handling in the `audit_policy` resource by raising a resource failure when the exit status is non-zero. This fixes issues such as `Error 0x00000057 occurred`: The parameter is incorrect on Windows clients.([#7335](https://github.com/inspec/inspec/pull/7335))
- Updated the group’s resource to use the `getent` utility ([#7290](https://github.com/inspec/inspec/pull/7290)).

  Updated the `groups` resource to retrieve group information using the getent utility instead of directly reading from the `/etc/group` file. This resolves failures when groups exist but are not listed in the `/etc/group` file.


## Bug Fixes
- Fixed the `inspec check` command when running profiles with empty files or files with only comments and no tests. ([#7333](https://github.com/inspec/inspec/pull/7333))
- Improved notifications when running a waiver with an empty waiver file. Previously, InSpec failed with an error, now it emits a warning and continues to run the profile. ([#7344](https://github.com/inspec/inspec/pull/7344))
- Added an error notification if executing a waiver with an unsupported file type. ([#7344](https://github.com/inspec/inspec/pull/7344))
- Fixed the `Tried to load unspecified class: Date error` error that occurred when running an InSpec profile with a waiver file containing `expiration_date` while using the `--filter-waived-controls flag`.([#7395](https://github.com/inspec/inspec/pull/7395))
- Fixed gem version comparison type mismatch issue. ([#7252](https://github.com/inspec/inspec/pull/7252))

## Dependency Updates
- Ruby upgrade 3.4.2. ([#7380](https://github.com/inspec/inspec/pull/7380))
- Habitat package upgrade for Ruby 3.4.x - Windows. ([#7401](https://github.com/inspec/inspec/pull/7401))
- Habitat package upgrade for Ruby 3.4.x - Linux. ([#7400](https://github.com/inspec/inspec/pull/7400))
- Tomlrb dependency update from `">= 1.2"` to `">= 1.3"` ([#7328](https://github.com/inspec/inspec/pull/7328))
- Update Faraday middleware from `">= 0.12.2", "< 1.1"` to `"~> 1.2", ">= 1.2.1"`. ([#7286](https://github.com/inspec/inspec/pull/7286))
- Update ostruct requirement from `~> 0.1.0` to `>= 0.1, < 0.7` ([#7548](https://github.com/inspec/inspec/pull/7548))
- Update rubyzip requirement from `>= 1.2.2, < 3.0` to `>= 1.2.2, < 4.0` ([#7550](https://github.com/inspec/inspec/pull/7550))
- Update thor requirement from `>= 0.20, < 1.3.0` to `>= 0.20, < 1.5.0` ([#7551](https://github.com/inspec/inspec/pull/7551))
- Update parslet requirement from `>= 1.5, < 2.0` to `>= 1.5, < 3.0` ([#7552](https://github.com/inspec/inspec/pull/7552))
- Update rspec-its requirement from `~> 1.2` to `>= 1.2, < 3.0` ([#7553](https://github.com/inspec/inspec/pull/7553))