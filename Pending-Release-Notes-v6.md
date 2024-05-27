## New Features
- Added new ssh_key resource to verifies different types of ssh keys like RSA, ECDSA, DSA, Ed25519   https://github.com/inspec/inspec/pull/6656 ([Vasu1105](https://github.com/Vasu1105))

## Improvements
- Added delay for InSpec parallel status reporter for clear reporting. https://github.com/inspec/inspec/pull/6993 ([Nik08](https://github.com/Nik08))
## Bug Fixes
- Fix uninitialized constant Parser::AST::Processor::Mixin https://github.com/inspec/inspec/pull/7030 ([stanhu](https://github.com/stanhu))
- CHEF-6000: Fix URL fetcher failure to work when current directory is not a Git repository https://github.com/inspec/inspec/pull/7023 ([ahasunos](https://github.com/ahasunos))
- CHEF-9848 - Exclude Warning "Unrecognized feature name" for Custom InSpec plugins. https://github.com/inspec/inspec/pull/6988 ([Vasu1105](https://github.com/Vasu1105))
- Allow the negate formating for cmp https://github.com/inspec/inspec/pull/6862 ([Taknok](https://github.com/Taknok))
- CHEF-6412: Fix for virutalization resource undefined method file_read https://github.com/inspec/inspec/pull/6947 ([Vasu1105](https://github.com/Vasu1105))
- CHEF-4442 Streaming reporter fix to capture progress correctly https://github.com/inspec/inspec/pull/6912 ([Nik08](https://github.com/Nik08))
- CHEF-4191 Waivers backward compatibility support with Chef Client https://github.com/inspec/inspec/pull/6919 ([Nik08](https://github.com/Nik08))
- CHEF-8990 Remove dependency on active-support function blank? https://github.com/inspec/inspec/pull/6914 ([Nik08](https://github.com/Nik08))
- CHEF-8416: Patch for broken reporter integration for compliance phase https://github.com/inspec/inspec/pull/6859 ([ahasunos](https://github.com/ahasunos))














