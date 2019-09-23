## New Features

- The `sys_info` resource now supports `ip_address`, `fqdn`, `domain`, and `short` options when giving a version of the hostname.

## Improvements

- Sped up initial load/response time for all commands by removing pre-leading of resources on invocation of `inspec`.
- Better Debugging: If an error occurs when using the `json` resource with a `command` source, you will now get the error message from STDERR returned in the report.
- We improved the formatting of the usage help, so what you see when you type `inspec exec --help` should look better!

## Bug Fixes

- We fixed a bug on `sys_info`, `etc_hosts`, and several other resources, which would cause a `ConversionError` stacktrace when used in a `describe` block. This bug would not occur when used as an information gathering call, such as `sys_info.manufacturer`.
- Fixed a deprecation warning on the `apt` resource when using the `=~` operator w/ `false`.
- Fixed encoding issues with JSON reporter + .tar.gz profiles
- Fixed for postfix_conf when using a non-standard config location
- Refactored activator plugin to be more idiomatic.
- Fixed quoting issues with the `mssql_session` resource.

## Backward Incompatibilities

-

***

### By the way...
If you have not seen it already, we recently released a beta for our new InSpec input plug-in for HashiCorp Vault. Feel free to check it out and give us feedback on it (or better yet, start jumping in and contributing with us on it) here: https://github.com/inspec/inspec-vault