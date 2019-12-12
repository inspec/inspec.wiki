## New Features
-
## Improvements
* When fetching a profile fails, issue a nice message to the user (and internally throw a standardized exception) instead of a big stacktrace
- Updated to rspec 3.9. This changes the output on failures from "X should be Y" to "X is expected to be Y". #4771
- Added last login date to WindowsUser. Thank you @mbaitelman! #4724
- Wired up `control` blocks so they can use resources. #4768
## Bug Fixes
- Fixes in preparation for ruby 2.7. We're still waiting on some upstream dependencies to be updated. #4739
- Fixed `inspec detect` so `--log-level=<level>` works properly. #4760
## Backward Incompatibilities
- Move lib/fetchers to lib/inspec/fetchers and re-namspace #4734