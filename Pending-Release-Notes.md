## New Features
-

## Improvements
- Added Resource.backfill_supports! to provide platform inheritance.

## Bug Fixes
- ResourceDSL#name should actually return the name if it is going to be named like a getter.
- Mark json as an 'os' platform.
- Mark mssql_session as a windows platform.
- Rename lib/inspec/describe.rb to describe_base.rb
- Fixed the search button wiring on website.
- Update Resource DSL doco to reflect lazy loading.
- Fixed TarProvider when the tarball has empty files in it.
- Rescued SystemStackError to make errors during inspec check/archive graceful.
- Fixed hamburger and unclickable download buttons / search boxen.
- FIXME!!!! Fixed parsing yum output on centos8. !!!!FIXME (this is still broken. https://github.com/inspec/inspec/pull/4568)
- iis_app_pool better handling of non-existent pools.
- Fix filesystem resource when device has long name.
- Add #to_s to etc_hosts_allow, and add tests.

## Backward Incompatibilities
-
