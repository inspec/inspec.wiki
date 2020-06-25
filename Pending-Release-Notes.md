## New Features
- New `html2` reporter to replace the current rspec-based `html` reporter. The `html2` reporter shows you all the data from your InSpec run and even allows you to configure custom JS and css files to render the report with! (https://github.com/inspec/inspec/pull/5045)
## Improvements
- Several improvements have been made to the `interface` resource: (https://github.com/inspec/inspec/pull/5036)
  - The resource is now supported for MacOS/BSD
  - The resource now has a pluralised `interfaces` to query multiple interfaces.
  - New `ipv4_address` and `ipv6_address` properties will return the primary IP address for an interface.
## Bug Fixes
- Fixed a performance issue when targeting hosts over ssh where InSpec was re-opening a new ssh connection for each command sent to the target. (https://github.com/inspec/train/pull/613) 
## Backward Incompatibilities
-
