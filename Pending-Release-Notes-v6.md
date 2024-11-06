## Enhancement

- Improved error handling when evaluating Chef InSpec licenses. ([#7121](https://github.com/inspec/inspec/pull/7121))
- Improved license & entitlement management and disabled telemetry for InSpec under Test Kitchen. ([#7168](https://github.com/inspec/inspec/pull/7168))

## Improvements

- Improved regular expressions used to load README files from InSpec profiles. ([#7198](https://github.com/inspec/inspec/pull/7198))

## Bug fixes

- The oracledb_session resource has the following bug fixes:

   - The oracledb_session resource now correctly executes profiles against Oracle Database 12 on Solaris.
   - The oracledb_session resource now correctly passes queries with certain special characters and escape backslashes to Oracle SQL. Previously, queries with special characters like `,` or `$` that were escaped using a double backslash (for example, `\\,`) were converted by oracledb_session to have four backslashes (for example `\\\\,`). ([#7136](https://github.com/inspec/inspec/pull/7136))

- The postgres_session resource now correctly returns an error when password authentication fails. ([#7154](https://github.com/inspec/inspec/pull/7154))
