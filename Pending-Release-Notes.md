## Improvements
- Accurate InSpec CLI input parsing for numeric values and structured data, which were previously treated as strings. Numeric values are cast to an integer or float; YAML or JSON structures are converted to a hash or an array. (https://github.com/inspec/inspec/pull/5011)
- Suppress deprecation warnings on `inspec exec` with the `--silence-deprecations` option. (https://github.com/inspec/inspec/pull/5026)
- Extended `only_if` in controls [InSpec DSL documentation](https://www.inspec.io/docs/reference/dsl_inspec/). (https://github.com/inspec/inspec/pull/5038)
## Bug Fixes
- Fixed an issue with testing for file existence on Solaris 10 (https://github.com/inspec/train/issues/587)

