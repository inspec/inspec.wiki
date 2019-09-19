## New Features

- MVP/Beta of Waivers added to InSpec [emph beta and looking for feedback]
  - Input File & CLI [data format is just an input] `--waiver-file=input-files`
  - Added additional waiver data to the JSON report for consumption by automate.
- The `sys_info` resource now supports `ip_address`, `fqdn`, `domain`, and `short` options when giving a version of the hostname.

## Improvements

- [NEW] Make inspec much faster for most commands.
- Removed all pre-loading of resources on invocation of `inspec`, speeding up initial load/response time for all commands. something something this might break your shit in ways ryan didn't anticipate. If you encounter any issues with resources (esp NoMethodError something something), please file an issue ASAP. 
- Better Debugging: If an error occurs when using the `json` resource with a `command` source, you will now get the error message from STDERR returned in the report.
- We improved the formatting of the usage help, so what you see when you type `inspec exec --help` should look better!

## Bug Fixes

- We fixed a bug on `sys_info`, `etc_hosts`, and several other resources, which would cause a `ConversionError` stacktrace when used in a `describe` block. This bug would not occur when used as an information gathering call, such as `sys_info.manufacturer`.
- Fixed a deprecation warning on the `apt` resource when using the `=~` operator w/ `false`.
- Fixed encoding issues with JSON reporter + .tar.gz profiles
- Fixed for postfix_conf when using a non-standard config location
- Reworked activator plugin to be more idiomatic Ruby [FIX: wording]

## Backward Incompatibilities

-