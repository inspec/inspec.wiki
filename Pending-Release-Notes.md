## New Features

## Improvements
- Add aliyun3 support to service resource ([#5578](https://github.com/inspec/inspec/pull/5578))
- Replace use of `wmic` from `security_identifier` resource as it will be deprecated soon ([#5636](https://github.com/inspec/inspec/pull/5636))
- Adjust exit code to Normal when attempting to install a plugin that is already installed ([#5625](https://github.com/inspec/inspec/pull/5625))

## Bug Fixes

- Fixed range based filtering in filter tables ([#5598](https://github.com/inspec/inspec/pull/5598))
- Fixed `apache_conf` issue when Server Root is not present in configuration ([#5601](https://github.com/inspec/inspec/pull/5601))
- Fixed `--insecure` not working when `exec`ing a profile ([#5600](https://github.com/inspec/inspec/pull/5600))
- Fixed `inspec --chef-license=accept` invocation to only show license accepted message and not show usage message ([#5609](https://github.com/inspec/inspec/pull/5609))
- Fixed `postgres_session` error "Unable to connect to database" ([#5619](https://github.com/inspec/inspec/pull/5619))
- Fixed merging of included conf and main conf params in `apache_conf` ([#5623](https://github.com/inspec/inspec/pull/5623))
- Updated inspec-aws git url used when running `inspec init` to replace branch from `master` to `main` ([#5637](https://github.com/inspec/inspec/pull/5637))
- Changed `master` to `main` branch for `inspec-gcp` and `inspec-azure` repos ([#5642](https://github.com/inspec/inspec/pull/5642))
- Fix for `security_policy` resource does not return array for local groups ([#5629](https://github.com/inspec/inspec/pull/5629))
- Fixed url fetcher when profile default git branch is not `master` ([#5638](https://github.com/inspec/inspec/pull/5638))
- Fixed regression related to processing of certain formats of `tag` control metadata, related to `--tags` CLI option ([#5643](https://github.com/inspec/inspec/pull/5643))

## Backwards Incompatibilities