## New Features
- Added sshd_active_config resource to find and test configuration data for the OpenSSH daemon ([#7070]((https://github.com/inspec/inspec/pull/7070))
- Added telemetry for License usage ([#6012](https://github.com/inspec/inspec/pull/6012))
- Added new ssh_key resource to verify different types of ssh keys like RSA, ECDSA, DSA, Ed25519   ([#6656](https://github.com/inspec/inspec/pull/6656))

## Enhancement
- Added c shell support for sybase_session resource.([#7069](https://github.com/inspec/inspec/pull/7069))
- Added the ability to reconfigure the InSpec backend to a Target Mode enabled connection. ([#7058](https://github.com/inspec/inspec/pull/7058))

## Improvements
- Fixed incomplete string escaping or encoding ([#7078](https://github.com/inspec/inspec/pull/7078))
- Fixed regular expressing which was missing anchor ([#7077](https://github.com/inspec/inspec/pull/7077))
- Remove the use of `Kernel.open` or `IO.read` or similar sinks with a non-constant value ([#7079](https://github.com/inspec/inspec/pull/7079))
- Added delay for InSpec parallel status reporter for clear reporting. ([#6693](https://github.com/inspec/inspec/pull/6993))
- Updated the output of the cmp matcher when control fails while using a negation such as ‘should_not’. ([#6862](https://github.com/inspec/inspec/pull/6862))

For example, if the value of key is 3, then this fails:

`its(key) { should_not cmp "3" }`

and returns this output:

`expected: 3`
     `got: 3`

The updated output returns:

`expected it not to be == "3"`
     `got: 3`

Thanks [@Taknok](https://github.com/Taknok)!

## Bug Fixes
- Fixed the URL fetcher to use git ls-remote command without --symref option ([#7043](https://github.com/inspec/inspec/pull/7043))
- Fixed the Uninitialized constant Parser::AST::Processor::Mixin error with the Parser gem dependency. ([#7030](https://github.com/inspec/inspec/pull/7030))
- Fixed an error with the URL fetcher which failed to work when the current directory is not a Git repositor. ([#7023](https://github.com/inspec/inspec/pull/7023))
- Exclude Warning "Unrecognized feature name" for Custom InSpec plugins. ([#6988](https://github.com/inspec/inspec/pull/6988))
- Fixed the virtualization.virtual_system? helper in the virtualization resource to correctly return true if run against a Podman container.  ([#6947](https://github.com/inspec/inspec/pull/6947))
- Fixed streaming reporter to capture InSpec scan progress correctly ([#6912](https://github.com/inspec/inspec/pull/6912))
- Added backward compatibility to support waivers with Chef Client ([#6919](https://github.com/inspec/inspec/pull/6919))
- Removed dependency on active-support function blank? ([#6914](https://github.com/inspec/inspec/pull/6914))
- Fixed broken reporter integration for compliance phase ([#6859](https://github.com/inspec/inspec/pull/6859))














