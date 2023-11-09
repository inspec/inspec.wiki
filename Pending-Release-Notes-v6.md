## Chef licensing

Chef InSpec now requires a license key to run.
Before you can execute scans with InSpec, you must accept the Chef EULA and add a license key.

Commercial users can find their license key in [Chef Support Hub](https://community.progress.com/s/products/chef).  Users can [request a Free or Trial license](https://www.chef.io/licensing/inspec/license-generation-free-trial) that comes with product limitations. See the license tiers section below.

For more information on adding a license key to InSpec and Chef licenses, see [Chef InSpec's licensing documentation](https://docs.chef.io/inspec/license/) and [Chef licensing documentation](https://docs.chef.io/licensing/).

### License tiers

We've updated the Chef End User License Agreement (EULA). The terms of the EULA are the same as they were before, but we've created three license tiers: Free, Trial, and Commercial.

The Free tier allows personal/non-commercial users to scan 10 targets for an unlimited period of time.
The Trial tier allows trial users to scan unlimited targets for 30 days.
The Commercial tier gives users the features and benefits that come with the subscription they've purchased.

Users who would like to try Chef InSpec 6 can [request a free or trial license](https://www.chef.io/licensing/inspec/license-generation-free-trial), which come with product limitations.

See our [licensing documentation](https:://docs.chef.io/licensing/) or contact [Chef Support](https://community.progress.com/s/products/chef) for more information.

## New features

### InSpec Parallel

The new `inspec parallel` command allows you to simultaneously run multiple audits on multiple cloud or on-prem targets.
This can speed up audits and allow you to remediate problems more quickly.

For more information, see the [InSpec Parallel documentation](https://docs.chef.io/inspec/parallel/)

### Audit Logging (Preview)

If you set the environment variable `CHEF_PREVIEW_AUDIT_LOGGING` to any non-empty value, Chef InSpec 6 will now start writing a file named `~/.inspec/logs/inspec-audit-TIMESTAMP-PID.log` in JSON format with details about the commands and file accesses that the underlying Train connection is experiencing. This feature is limited in capability and is in preview, seeking user feedback for future feature development. For more details, see [InSpec Audit Log](https://docs.chef.io/inspec/audit_log/).

### Mandatory Profile Signing (Preview)

If you set the environment variable `CHEF_PREVIEW_MANDATORY_PROFILE_SIGNING` to any non-empty value, Chef InSpec 6 will now require all profile execution to occur on signed profiles only. Signed profiles, or `.iaf` files, are digital artifacts created using the `inspec sign` command. They can be used to create a chain of trust between your content author and your compliance target.  For more information on the feature, which is in preview in Chef InSpec 6 but will be enabled in a future major version, please see [InSpec Signing](https://docs.chef.io/inspec/signing/).

## Enhancements


## Bug Fixes

### Waiver files

We improved how InSpec handles malformed waiver files. ([6644](https://github.com/inspec/inspec/pull/6644))

Previously InSpec would run until it finished processing a profile and then return an error if there was a problem with a waiver file. Error messages could be quite long and it could take InSpec hours to complete large profiles, wasting users' time.

Now InSpec exits immediately and returns an error if it detects a malformed waiver file. This includes waiver files missing required parameters and YAML files that fail linting.

### InSpec Check and InSpec Export

The `inspec check` and `inspec export` commands have been overhauled to now be parser-based ([6816](https://github.com/inspec/inspec/pull/6816)).

## Breaking Changes

- We no longer support Ruby 2.7 since it became end-of-life (EOL) in March 2023.
