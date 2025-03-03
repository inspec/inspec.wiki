Release Date: To be decided
## Improvements
- Updated the group's resource to use the `getent` utility ([#7284](https://github.com/inspec/inspec/pull/7284)).

  The PR updates the `groups` resource to retrieve group information using the `getent` utility instead of directly reading from the `/etc/group` file. This resolves failures when groups exist but are not listed in the `/etc/group` file.

## Bug Fixes
- Bug fix in `postgres_session` resource for special characters in password ([#7276](https://github.com/inspec/inspec/pull/7276)).
  
  Formatted and encoded the password variable for `postgres_session` to avoid breaking the connection string.

## Dependency update
- Updating `train-winrm` to pull in new dependencies to overcome CVE's downstream ([#7296](https://github.com/inspec/inspec/pull/7296)).
