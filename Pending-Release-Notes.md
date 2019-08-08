## New Features
- The `service` resource now has a `startuser` property, which lets you examine the username that under which the service is to be started.

## Improvements
-
## Bug Fixes
- Looks like we had some syntax errors in our examples in the documentation for the `wmi` resource, which Jeff Brimager pointed out - a few commas later and all is well!
- And another typo in the umask example - pluralization matters.
- On MacOS, the `group` resource was not working correctly (it under-reported membership). That's been fixed, so if you're on Mac, you are are a `staff` member. Congratulations!
## Backward Incompatibilities
- We've dropped support for SuSE Linux 11, which was EOL'd March 31 2019.