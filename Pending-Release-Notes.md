## Bug Fixes

- Lazy loading of resources behaves better in rspec constructs.
- TarProvider now handles situations when the tarball has empty files in it.
- We made error outputs more graceful for `inspec check` and `inspec archive`.
- We fixed parsing yum output on centos8.
- `iis_app_pool` resource features better handling of non-existent pools.
- `filesystem` resource now compensates when the filesystem has a long name.
- A number of issues were resolved for the `oracledb_session` resource.
- We fixed for `inspec compliance exec` failures.
- We improved the `nginx` resource and added parsing support for wildcard, dot prefix, and regex.
