## New Features
- Added --enhanced-outcomes option ([#6145](https://github.com/inspec/inspec/pull/6145))
- Extended file format support for waivers: JSON & CSV ([#6369](https://github.com/inspec/inspec/pull/6369))
- Added Podman resources ([#6183](https://github.com/inspec/inspec/pull/6183))
- DSL keyword only_applicable_if added ([#6229](https://github.com/inspec/inspec/pull/6229))
## Enhancements
- Enhanced `lxc` resource to test properties ([#6243](https://github.com/inspec/inspec/pull/6243))
## Bug Fixes
- Fixed `inspec sign` breaks when there is a period in the profile name ([#6261](https://github.com/inspec/inspec/pull/6261))
- Fixed `oracledb_session` resource compatibility with AIX C shell ([#6257](https://github.com/inspec/inspec/pull/6257))
- Prevent negative status from crashing launchctl service resource ([#6262](https://github.com/inspec/inspec/pull/6262))
- Fix train-kubernetes plugin load issue ([#6334](https://github.com/inspec/inspec/pull/6334))
- Fix undefined method error when airgapped ([#6337](https://github.com/inspec/inspec/pull/6337))
- Use Ruby 3.1.2 in Omnibus build (fixes two CVEs) ([#6341](https://github.com/inspec/inspec/pull/6341))
- Fix for profiles with dependent profiles ([#6377](https://github.com/inspec/inspec/pull/6377))
