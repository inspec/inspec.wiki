## New Features
- You may now directly refer to settings in the `nginx_conf` resource using the `its` syntax - thanks [@rgeissert](https://github.com/rgeissert)! ([#5285](https://github.com/inspec/inspec/pull/5285))
- You may now specify the the shell type for WinRM connections using the `--winrm-shell-type` option - thanks [@catriona1](https://github.com/catriona1)! ([#5263](https://github.com/inspec/inspec/pull/5263))
- Plugin settings may now be set programmatically - thanks [@tecracer-theinen](https:/github.com/tecracer-theinen)! ([#5393](https://github.com/inspec/inspec/pull/5393))
## Improvements
-
## Bug Fixes
- Update `oracledb_session` to use more general invocation options - thanks [@pacopal](https://github.com/pacopal)! ([#5193](https://github.com/inspec/inspec/pull/5193))
- Fix an error with the `http` resource when packaged with Chef Infra Client by including `faraday_middleware` in the gemspec ([#5391](https://github.com/inspec/inspec/pull/5391))
- Fix an incompatibility between `parslet` and `toml` when used with Chef Infra ([#5394](https://github.com/inspec/inspec/pull/5394))
- Improve programmatic plugin configuration ([#5395](https://github.com/inspec/inspec/pull/5395))
## Backward Incompatibilities

-
