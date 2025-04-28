Release Date: To be decided

## Improvements
- Improved error handling for the `audit_policy` resource by raising a resource failure when the exit status is non-zero. This fixes issues such as `Error 0x00000057 occurred: The parameter is incorrect` on Windows clients. ([#7319](https://github.com/inspec/inspec/pull/7319))
## Bug Fixes
- Fix in `inspec check` command to successfully run on profiles containing empty files or files with only comments and no tests. ([#7332](https://github.com/inspec/inspec/pull/7332))
- Fix in waivers functionality to run with an empty waivers file.([#7339](https://github.com/inspec/inspec/pull/7339))
- Fixes in Waiver files functionality on how InSpec handles malformed waiver files. ([6644](https://github.com/inspec/inspec/pull/6644))

## Dependency update
-
