## New Features

-

## Improvements

-

## Bug Fixes

- Fixed lazy loading of resources in rspec constructs (before/subject/etc).
- Fixed TarProvider when the tarball has empty files in it.
- Rescued SystemStackError to make errors during inspec check/archive graceful.
- Fixed parsing yum output on centos8.
- iis_app_pool better handling of non-existent pools.
- Fix filesystem resource when device has long name.
- Fix many issues in the oracledb_session resource.
- Fix `inspec compliance exec` failures.
- Improved nginx resource added parsing support for wildcard, dot prefix, and regex.

## Backward Incompatibilities

-
