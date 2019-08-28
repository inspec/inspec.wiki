## New Features

- A new resource for managing Postfix mail transfer agent configurations is now available. All Postfix config settings are exposed through the resource. Thanks to [@dmgasper](https://github.com/dmgasper) for this!
- InSpec now is ready to accept the `input` option from the audit cookbook and the kitchen-inspec plugin. Another step on the journey of renaming 'attributes' to 'inputs'!

## Improvements
- The `inspec check` command will now issue a warning if the `inspec_version` constraint listed in the profile metadata cannot be satisfied by the current version of InSpec being used to perform the check

## Bug Fixes

- Fixed a bug in which resources were not always fully initialized in some cases, leading to broken messaging during reporting.

## Backward Incompatibilities
-
