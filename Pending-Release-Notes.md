## New Features

- Read SSL certificate contents from files or content you provide #4845 (@frezbo)
- MacOS packaging now supports notarization process (@jonsmorrow)
- Added --inspect option to inspect shell command. #4864 (zenspider)
* Add support for yocto linux in service resource #4843 (michaellihs)
* Add suport for freebsd package resource #4789 (fzipi)

### TODO: CALL BLOG OUT

* The `archive` command now has an `--airgap` mode which allows it to re-package archives that have remote dependencies without failing due to trying to re-fetch them #4806 (@clintoncwolfe) 

## Improvements

* Fix up the platform on etc_hosts, virtualization, ini, and xml resources to fix OS disparity. #4862 (zenspider)

## Bug Fixes

- Correct the name of the option `--winrm-basic-auth-only` to match that provided by train #4834 (thanks @shawnifoley!)
- Fixed a bug involving a missing quoted in `oracledb_session` (#4852) - thanks @miah!
* make command.exist? conform to POSIX #4822 (PiQuer)
* Properly report errors with bad tarball files. #4825 (zenspider)
* Fixed duplicate groups on osx by merging members by gid. #4833 (zenspider)
* Fixed empty attributes array in json reporter #4815 (nazliBeit)
* powershell doesnt care if 'regular executables' fail #4800 (miah)
* postfix_conf: Changed supported platform to unix #4794 (fzipi)

## Big and Scary

- Removed most metaprogramming from ControlEvalContext, LibraryEvalContext, & Resource #4814 (zenspider)

## Backward Incompatibilities

-
