## Enhancement

* Enhanced error handling for licensing issues related to software entitlement. ([#7121](https://github.com/inspec/inspec/pull/7121))

## Improvements

* Improved regex to load readme from InSpec profiles. ([#7198](https://github.com/inspec/inspec/pull/7198))

## Bug fixes

* The oracledb_session resource has the following bug fixes:

   * oracledb_session resource now correctly executes profiles against Oracle Database 12 on Solaris.
   * The oracledb_session resource now correctly passes queries with certain special characters and escape backslashes to Oracle SQL. Previously queries with special characters like , or $ that were escaped using a double backslash (for example, \\,) were converted by oracledb_session to have four backslashes (for example \\\\,). ([#7136](https://github.com/inspec/inspec/pull/7136))

* The postgres_session resource now correctly returns an error when the password authentication fails. ([#7154](https://github.com/inspec/inspec/pull/7154))


