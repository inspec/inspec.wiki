## New Features
- Added ed25519 ssh key support to the omnibus package ( https://github.com/inspec/inspec/pull/5299 )
- Added `resource_class` and `resource_params` to JSON reporter output to allow consumers to know exactly what resource was used (in the code-style 'name' of the resource) and what parameters were entered. ( https://github.com/inspec/inspec/pull/5241 )
- Added platform name wildcard support ( https://github.com/inspec/inspec/pull/5302 )
## Improvements
- Updated our ruby for builds to 2.7.2 ( https://github.com/inspec/inspec/pull/5281 )
- Made the `wmi` resource more predictable by returning arrays for `wmi` properties ( https://github.com/inspec/inspec/pull/5314 )
- Internally integrated Dependabot to keep us on top of our dependencies at time of release ( https://github.com/inspec/inspec/pull/5324 )
- Updated dependencies upon removing Ruby 2.4 support ( https://github.com/inspec/inspec/pull/5325 )
## Bug Fixes
- Re-enabled automatic Docker image builds upon InSpec release ( https://github.com/inspec/inspec/pull/5318 )
- Fixed an issue for the `grub_conf` resource where it was wrongly assuming for `grub2` that the default config contains `menuentry` lines ( https://github.com/inspec/inspec/pull/5306 )
- Fixed an issue where Dir.home would break when HOME env absent ( https://github.com/inspec/inspec/pull/5317 )
## Backward Incompatibilities
- Fixed Ruby 2.5 dependency issue, dropped support for Ruby 2.4 ( https://github.com/inspec/inspec/pull/5321 ) 
