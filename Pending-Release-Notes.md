## New Features
- We implemented a mechanism to mark inputs as `sensitive: true`, replacing their values with "***" https://github.com/inspec/inspec/pull/5054
- We created a CLI option `--no-diff` to suppress Diff output for textual tests https://github.com/inspec/inspec/pull/5054
- We put together a CLI option `--sort_results_by=none|control|file|random` to control order of controls in output (not execution order) https://github.com/inspec/inspec/pull/5054
- You can now disable caching of inputs with `cache_inputs: true` https://github.com/inspec/inspec/pull/5211

## Improvements
- `postgres_session` now allows custom ports with `postgres_session('username', 'password', 'host', 'port')` (the default is `5432`) https://github.com/inspec/inspec/pull/5185

## Bug Fixes
- On some linux systems the output of `ps` could be truncated. This may happen when output widths are undefined. This truncation edge-case has been fixed. https://github.com/inspec/inspec/pull/5232

## Backward Incompatibilities
- 
