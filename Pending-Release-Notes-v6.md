## New Features
- Added `inspec parallel` command, allowing simultaneous execution of multiple profiles or targets ([#5975](https://github.com/inspec/inspec/pull/5975)) 
- Added support for chef-licensing, allowing setting of a license key on first run ([#6559])(https://github.com/inspec/inspec/pull/6559))
## Enhancements
- Added option for silent inspec parallel run ([#6170](https://github.com/inspec/inspec/pull/6170))
- Feature Config File and Logger Support [#6260](https://github.com/inspec/inspec/pull/6260)
- Update latest EULA as used in MacOS installers [#6652](https://github.com/inspec/inspec/pull/6652)
- Update latest EULA as used in Windows installers [#6655](https://github.com/inspec/inspec/pull/6655)

## Bug Fixes
- `inspec archive` should not run check or export by default ([6659](https://github.com/inspec/inspec/pull/6659))
- Exit early and properly if waiver file is corrupt ([6644](https://github.com/inspec/inspec/pull/6644))
- Extended support to inspec parallel for reporters using config [#6578](https://github.com/inspec/inspec/pull/6578)
- Fix for InSpec Parallel fails to fetch remote profiles due to cache contention. [#6546](https://github.com/inspec/inspec/pull/6546)
- Fix for inspec parallel on windows crashing due to error log rename [#74](https://github.com/inspec/inspec-prime/pull/74) ([clintoncwolfe](https://github.com/clintoncwolfe))
- Fix for InSpec Parallel hangs on certain CIS profiles  [#71](https://github.com/inspec/inspec-prime/pull/71)


## Breaking Changes
- A license key is now required to perform InSpec scans and most major operations. A license key may be provided interactively at first run, generated interactively, or provided through several automated means. Several tiers of licensing are available. For more details, see LINK TODO.
- No further support for EOL Ruby 2.7









