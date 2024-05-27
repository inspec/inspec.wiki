## New Features
- Added new ssh_key resource to verifies different types of ssh keys like RSA, ECDSA, DSA, Ed25519   ([#6656](https://github.com/inspec/inspec/pull/6656))

## Improvements
- Added delay for InSpec parallel status reporter for clear reporting. ([#6693](https://github.com/inspec/inspec/pull/6993))
- Updated the output of the cmp matcher when a control fails while using a negation such as ‘should_not’. ([#6862](https://github.com/inspec/inspec/pull/6862))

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
- Fixed the Uninitialized constant Parser::AST::Processor::Mixin error with the Parser gem dependency. ([7030](https://github.com/inspec/inspec/pull/7030))
- Fixed an error with the URL fetcher which failed to work when the current directory is not a Git repositor. ([7023](https://github.com/inspec/inspec/pull/7023))
- Exclude Warning "Unrecognized feature name" for Custom InSpec plugins. ([6988](https://github.com/inspec/inspec/pull/6988))
- Allow the negate formatting for cmp https://github.com/inspec/inspec/pull/6862 ([Taknok](https://github.com/Taknok))
- CHEF-6412: Fix for virutalization resource undefined method file_read https://github.com/inspec/inspec/pull/6947 ([Vasu1105](https://github.com/Vasu1105))
- CHEF-4442 Streaming reporter fix to capture progress correctly https://github.com/inspec/inspec/pull/6912 ([Nik08](https://github.com/Nik08))
- CHEF-4191 Waivers backward compatibility support with Chef Client https://github.com/inspec/inspec/pull/6919 ([Nik08](https://github.com/Nik08))
- CHEF-8990 Remove dependency on active-support function blank? https://github.com/inspec/inspec/pull/6914 ([Nik08](https://github.com/Nik08))
- CHEF-8416: Patch for broken reporter integration for compliance phase https://github.com/inspec/inspec/pull/6859 ([ahasunos](https://github.com/ahasunos))














