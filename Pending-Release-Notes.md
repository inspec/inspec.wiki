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
- Fixed parsing yum output on centos8.

## Backward Incompatibilities
-
