## New Features
- Deprecation notice about moving core resource packs to their individual gems from next major release ([#7219](https://github.com/inspec/inspec/pull/7219))

- Added the `--legacy` flag to the inspec automate upload command. ([#7200](https://github.com/inspec/inspec/pull/7200)) 

  The `inspec automate upload` command runs `inspec check` and `inspec export`, which were overhauled in Chef InSpec 5.22.36. This overhaul led to a bug with InSpec profiles with `=begin =end`.
 
  Use the `--legacy` flag with profiles where the newer export and check methods may fail to parse older profiles correctly, particularly due to limitations in AST parsing.

## CVEs

- Fixes HTTP Request Smuggling in ruby webrick. ([#7214](https://github.com/inspec/inspec/pull/7214))
- Fixes REXML denial of service vulnerability. ([#7199](https://github.com/inspec/inspec/pull/7199))
- Fixes REXML ReDoS vulnerability. ([#7199](https://github.com/inspec/inspec/pull/7199))
- Upgraded Ruby Webrick from 1.8.1 to 1.9.1 to address [CVE-2024-47220](https://nvd.nist.gov/vuln/detail/cve-2024-47220). ([#7236](https://github.com/inspec/inspec/pull/7236))

## Improvements
- Use of a better cryptographic hashing algorithm on sensitive data. ([#7261](https://github.com/inspec/inspec/pull/7261))
- Improvements in error handling of plugin installation error ([#7161](https://github.com/inspec/inspec/pull/7161))

## Dependency Updates


