## New Features

- Choice: The `sys_info` resource now supports `ip_address`, `fqdn`, `domain`, and `short` options when giving a version of the hostname.

## Improvements

- Accelerate: Sped up initial load/response time for all commands by removing pre-leading of resources on invocation of `inspec`.
- Better Debugging: If an error occurs when using the `json` resource with a `command` source, you will now get the error message from STDERR returned in the report.
- Makeover: We improved the formatting of the usage help, so what you see when you type `inspec exec --help` should look better!

## Bug Fixes

- Squashed: We fixed a bug on `sys_info`, `etc_hosts`, and several other resources, which would cause a `ConversionError` stacktrace when used in a `describe` block. This bug would not occur when used as an information gathering call, such as `sys_info.manufacturer`.
- Compressed: Resolved encoding issues with the JSON reporter and .tar.gz profiles.
- Clear Expression: Fixed a deprecation warning on the `apt` resource when using the `=~` operator with `false`.
- Locating: Improved how the `postfix_conf` resource handles a non-standard config location.
- Remake: Refactored activator plugin to be more idiomatic.
- Excerpt: Resolved quoting issues with the `mssql_session` resource.
- Loaded: Fixed Plugin loader to check for the `inspec-core` gem if the `inspec` gem is not found, and to fail gracefully otherwise.


