Release Date: 29 January, 2025.

## New Features

- Added a deprecation notice about moving core resource packs to their individual gems after the next major release. ([#7219](https://github.com/inspec/inspec/pull/7219))

- Added the `--legacy` flag to the `inspec automate upload` command. ([#7200](https://github.com/inspec/inspec/pull/7200)) 

  The `inspec automate upload` command runs `inspec check` and `inspec export`, which were updated in Chef InSpec 5.22.36. This update caused a bug with InSpec profiles with `=begin =end`.
 
  Use the `--legacy` flag with profiles where the newer export and check methods may fail to parse older profiles correctly, mainly due to limitations in AST parsing.

## CVEs

- Fixed HTTP Request Smuggling in Ruby WEBrick [CVE-2024-47220](https://nvd.nist.gov/vuln/detail/cve-2024-47220). ([#7214](https://github.com/inspec/inspec/pull/7214))
- Fixed the REXML denial of service vulnerability [CVE-2024-43398](https://nvd.nist.gov/vuln/detail/CVE-2024-43398). ([#7199](https://github.com/inspec/inspec/pull/7199))
- Fixed the REXML ReDoS vulnerability [CVE-2024-49761](https://nvd.nist.gov/vuln/detail/CVE-2024-49761). ([#7199](https://github.com/inspec/inspec/pull/7199))

## Improvements

- Improved the cryptographic hashing algorithm used by the Automate reporter on sensitive data. ([#7261](https://github.com/inspec/inspec/pull/7261))
- Improved error handling when installing plugins. ([#7161](https://github.com/inspec/inspec/pull/7161))
- Fixed the encoding issues with special characters in passwords for postgres_session resource. ([#7277](https://github.com/inspec/inspec/pull/7277))
