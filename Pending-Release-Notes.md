## New Features
-
## Improvements
 * When fetching a profile fails, issue a nice message to the user (and internally throw a standardized exception) instead of a big stacktrace
## Bug Fixes
-
## Backward Incompatibilities
-
## Unsorted
- Wire up backend to rspec metadata, allowing for example groups to use resources #4768
- Hook up logger to inspec detect. #4760
- Add last login date to WindowsUser #4724
- Fix ruby 2.7 warnings/errors #4739
- Move lib/fetchers to lib/inspec/fetchers and re-namspace #4734
- Bump rspec to 3.9 and fix broken tests. #4771
