## New Features
- New resources for `windows_firewall` and `windows_firewall_rule` have been added https://github.com/inspec/inspec/pull/4979
- We have begun testing against MacOS 11 betas, in order to be 100% ready for its release https://github.com/inspec/inspec/pull/5217
## Improvements
- The JUnit Reporter internally has been converted to a plugin. Nothing about using the JUnit Reporter has changed (but it's a great example of a plugin if you wanted to build your own!) https://github.com/inspec/inspec/pull/5084
- More robust Darwin detection has now been included internally https://github.com/inspec/inspec/pull/5175
- Unused dependencies have been removed and the gem no longer ships with the README, making InSpec more lightweight https://github.com/inspec/inspec/pull/5201 && https://github.com/inspec/inspec/pull/5203 && https://github.com/inspec/inspec/pull/5202
- Omnibus builds have been bumped to Ruby 2.6.6 for improved security https://github.com/inspec/inspec/pull/5198/files
## Bug Fixes
- A recent feature introduced an unexpected bug around `mysql_session` `stdout`, that is now fixed https://github.com/inspec/inspec/pull/5219
## Backward Incompatibilities
- We no longer build packages for EOL Debian 8 https://github.com/inspec/inspec/pull/5197