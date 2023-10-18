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

## Enhancements

### Security

We modified the `inspec archive` CLI command to not check or export profiles by default.
Previously, `inspec archive` would run `inspec check` and `inspec export` automatically before archiving a profile.
These commands could execute malicious code if it were included in an InSpec profile.

If you want InSpec to check and export a profile when running `inspec archive`, you must now add the `--check` and `--export` options. ([#6721](https://github.com/inspec/inspec/pull/6721))

## Bug Fixes

### Waiver files

We improved how InSpec handles malformed waiver files. ([6644](https://github.com/inspec/inspec/pull/6644))

Previously InSpec would run until it finished processing a profile and then return an error if there was a problem with a waiver file. Error messages could be quite long and it could take InSpec hours to complete large profiles, wasting users' time.

Now InSpec exits immediately and returns an error if it detects a malformed waiver file. This includes waiver files missing required parameters and YAML files that fail linting.

## Breaking Changes

- We no longer support Ruby 2.7 since it became end-of-life (EOL) in March 2023.
