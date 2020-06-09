## New Features
-
## Improvements
- InSpec now parses Input values passed at the CLI (previously they were always treated as strings). Numeric values will be cast to an integer or float; and a structure expressed as a YAML or JSON string will be converted to a hash or array. (https://github.com/inspec/inspec/pull/5011)
- `inspec exec` now has a `--silence-deprecations` option to suppress deprecation warnings. (https://github.com/inspec/inspec/pull/5026)
- Improved the [InSpec DSL documentation](https://www.inspec.io/docs/reference/dsl_inspec/) for usage of `only_if` in controls. (https://github.com/inspec/inspec/pull/5038)
## Bug Fixes
- Fixed an issue with testing for file existence on Solaris 10 (https://github.com/inspec/train/issues/587)
## Backward Incompatibilities
-
