## New Features
- For mysql and postgres session resources, added functionality that protects passwords from printing out to the console. https://github.com/inspec/inspec/pull/5124
## Improvements
- The Scientific Linux platform is now supported for the `service` resource. https://github.com/inspec/inspec/pull/5164
- Fixed documentation examples for the `passwd` resource. https://github.com/inspec/inspec/pull/5171
## Bug Fixes
- Fixed a bug where failure messages would always end with `[TRUNCATED]` if truncation was enabled. This meant you would even get the truncation text even if your message was short enough to begin with. https://github.com/inspec/inspec/pull/5165
## Backward Incompatibilities
-
