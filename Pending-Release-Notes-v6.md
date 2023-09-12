## New Features
- Added `inspec parallel` command, allowing simultaneous execution of multiple profiles or targets ([#5975](https://github.com/inspec/inspec/pull/5975)) 
- Added support for chef-licensing, allowing setting of a license key on first run ([#6559])(https://github.com/inspec/inspec/pull/6559))
## Enhancements
- Added option for silent inspec parallel run ([#6170](https://github.com/inspec/inspec/pull/6170))
## Bug Fixes
- Exit early and properly if waiver file is corrupt ([6644](https://github.com/inspec/inspec/pull/6644))
## Breaking Changes
- A license key is now required to perform InSpec scans and most major operations. A license key may be provided interactively at first run, generated interactively, or provided through several automated means. Several tiers of licensing are available. For more details, see LINK TODO.
- No further support for EOL Ruby 2.7