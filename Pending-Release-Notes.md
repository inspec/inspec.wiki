## New Features

- The new `inspec automate` command replaces the `inspec compliance` command, which is now deprecated. ([#5490](https://github.com/inspec/inspec/pull/5490))

## Improvements

- Updated OpenSSL to 1.1.1k on macOS to address several CVEs. ([#5493](https://github.com/inspec/inspec/pull/5493))

## Bug Fixes

- Fixed an error when using profile dependencies and require_controls. ([#5487](https://github.com/inspec/inspec/pull/5487))
- Fixed the `windows_firewall_rule` resource when it failed to validate more than one rule. ([#5502](https://github.com/inspec/inspec/pull/5502))
