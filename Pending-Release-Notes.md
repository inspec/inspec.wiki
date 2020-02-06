## New Features

- Read SSL certificate contents from files or content you provide. #4845 (@frezbo)
- The `archive` command now has an `--airgap` mode which allows it to re-package archives that have remote dependencies without failing due to trying to re-fetch them. #4806 (@clintoncwolfe) 
* Added `--inspect` option to `inspec shell` command to improve resource debugging experience. #4864 (@zenspider)
* Add support for yocto linux to `service` resource. #4843 (@michaellihs)
* Add support for freebsd to `package` resource. #4789 (@fzipi)

## Improvements

- MacOS packaging now supports notarization process. (@jonsmorrow)
  - For more information, see [our blog post](https://blog.chef.io/chef-software-on-macos-catalina/).
* Removed most meta-programming from `ControlEvalContext`, `LibraryEvalContext`, & `Resource`. #4814 (@zenspider)
* Fix up the platform on `etc_hosts`, `virtualization`, `ini`, and `xml` resources. #4862 (@zenspider)

## Bug Fixes

- Correct the name of the option `--winrm-basic-auth-only` to match that provided by train. #4834 (thanks @shawnifoley!)
- Fixed a bug involving a missing quoted in `oracledb_session`. (#4852) - thanks @miah!
* Make `command.exist?` conform to POSIX. #4822 (@PiQuer)
* Properly report errors with bad tarball files. #4825 (@zenspider)
* Fixed `groups` resource on macOS to not report duplicates anymore. #4833 (@zenspider)
* Fixed empty attributes array in json reporter. #4815 (@nazliBeit)
* Changed supported platform of the `postfix_conf` resource to `unix`. #4794 (@fzipi)

## Backward Incompatibilities

-
