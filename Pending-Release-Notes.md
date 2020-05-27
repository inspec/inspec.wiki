## New Features
- Reporter plugins - it is now possible to code your own plugin to determine how InSpec will report result data. See the [developer documentation](https://github.com/inspec/inspec/blob/master/docs/dev/plugins.md#implementing-reporter-plugins) for a guide on how to implement a reporter plugin (https://github.com/inspec/inspec/pull/5007)
- `inspec archive` will now pack your profile into a tar.gz that includes the JSON form of the profile as the file `inspec.json`. This file can be used to programatically examine what's inside the profile without needing to load it in InSpec (https://github.com/inspec/inspec/pull/5017)
## Improvements
- When providing YAML config for waivers, InSpec now accepts a variety of date formats. Previously only `YYYY-MM-DD` was recognised.
## Bug Fixes
-
## Backward Incompatibilities
-
