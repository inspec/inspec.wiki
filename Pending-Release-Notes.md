## New Features

- `inspec exec` now supports a new CLI option, `--input name=value` which allows you to set an Input directly on the command line. While YAML files are still more practical for large numbers of inputs, it is super convenient to set just one or two using the `--input` option.
- A new resource for managing Postfix mail transfer agent configurations is now available. All Postfix config settings are exposed through the resource. Thanks to [@dmgasper](https://github.com/dmgasper) for this!
- InSpec now is ready to accept the `input` option from the audit cookbook and the kitchen-inspec plugin. Another step on the journey of renaming 'attributes' to 'inputs'! You can use this immediately with kitchen-inspec, and stay tuned for the audit cookbook!
- InSpec and Train plugins may now store configuration data in the user configuration file at `~/.inspec/config.json`. This allows plugins to store things like authentication tokens, service discovery addresses, or other information in one place. Plugins are not *required* to use the configuration file, but it is one option.

## Improvements
- The `inspec plugin list` command saw a near-complete overhaul. We fixed the table format, modified the output to include plugins that are included with the InSpec system, added CLI options to choose which kinds of plugins to list, fixed a bug in which installed plugins usually did not display their version, and fixed a couple of obscure bugs.  
- The `inspec check` command will now issue a warning if the `inspec_version` constraint listed in the profile metadata cannot be satisfied by the current version of InSpec being used to perform the check

## Bug Fixes

- Fixed a bug in which resources were not always fully initialized in some cases, leading to broken messaging during reporting.

## Backward Incompatibilities
-
