Release Date: To be decided
## Improvements
- Update groups resource to use `getent` utility ([#7284](https://github.com/inspec/inspec/pull/7284))

  This PR updates the `groups` resource to retrieve group information using the `getent` utility instead of directly reading from the `/etc/group` file. Resolves the failures occurring when the groups existed but were not listed in `/etc/group`.

## Bug Fixes
- Bug fix in `postgres_session` resource for special characters in password ([#7276](https://github.com/inspec/inspec/pull/7276))
  
  Formatted and encoded the password variable for `postgres_session` to avoid breaking the connection string.


## Dependency update
- Updating `train-winrm` to pull in new dependencies to overcome CVE's downstream ([#7296](https://github.com/inspec/inspec/pull/7296))
