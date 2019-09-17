## New Features
- sys_info resource now supports ip_address, fqdn, and domain, and short options to give version of the hostname.
## Improvements
- When using the `json` resource with a `command` source, if an error occurs, you will now get the error message from STDERR returned in the report.
- Improved the formatting of the usage help (what you see when you type `inspec exec --help`) by changing how command descriptions are passed to the command line processor.
## Bug Fixes
- Fixed a bug on the sys_info, etc_hosts, and several other resources which would cause a `ConversionError` stacktrace when used in a describe block (but not when used as a information gathering call, such as `sys_info.manufacturer`).
- Fixed a bug in which under certain circumstances the `apt` resource could emit a noisy warning about using the `=~` operator on FalseClass.
## Backward Incompatibilities
-
