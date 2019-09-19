## New Features

- [NEW] Waivers Step 1: Input File & CLI
- [NEW] Waivers Step 2: Handle waivers during runtime
- [NEW] Waivers Step 3: JSON output of new waiver data
- The `sys_info` resource now supports `ip_address`, `fqdn`, `domain`, and `short` options when giving a version of the hostname.

## Improvements

- [NEW] Make inspec much faster for most commands.
- Better Debugging: If an error occurs when using the `json` resource with a `command` source, you will now get the error message from STDERR returned in the report.
- We improved the formatting of the usage help, so what you see when you type `inspec exec --help` should look better!

## Bug Fixes

- We fixed a bug on `sys_info`, `etc_hosts`, and several other resources, which would cause a `ConversionError` stacktrace when used in a `describe` block. This bug would not occur when used as an information gathering call, such as `sys_info.manufacturer`.
- The `apt` resource could emit a noisy warning about using the `=~` operator on FalseClass under certain circumstances, but we fixed this.
- [NEW] Fixed encoding issues with JSON reporter + .tar.gz profiles
- [NEW] Fix for postfix_conf when using a non-standard config location
- [NEW] Rework activator plugin to be more idiomatic Ruby

## Backward Incompatibilities

-
