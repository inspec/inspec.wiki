## New Features
- Read SSL certificate contents from files or content you provide #4845 (@frezbo)
- MacOS packaging now supports notarization process (@jonsmorrow)
- The `archive` command now has an `--airgap` mode which allows it to re-package archives that have remote dependencies without failing due to trying to re-fetch them #4806 (@clintoncwolfe) 
## Improvements
-
## Bug Fixes
- Correct the name of the option `--winrm-basic-auth-only` to match that provided by train #4834 (thanks @shawnifoley!)
- Fixed a bug involving a missing quoted in `oracledb_session` (#4852) - thanks @miah!
## Backward Incompatibilities
-


### TODO: CALL BLOG OUT

# New Features / Enhancements:

* Added --inspect option to inspect shell command. #4864 (zenspider)
* Add support for yocto linux in service resource #4843 (michaellihs)
* Use an archive if possible when fetching fails and --airgap is provided #4806 (clintoncwolfe)
* Add: certificate content x509_certificate #4845 (frezbo)
* Add suport for freebsd package resource #4789 (fzipi)

# Bug Fixes

* make command.exist? POSIX conform #4822 (PiQuer)
* Remove the references to the core/cacerts so customers can specify it #4848 (TheLunaticScripter)
* Fix up the platform on etc_hosts, virtualization, ini, and xml resources to fix OS disparity. #4862 (zenspider)
* Properly report errors with bad tarball files. #4825 (zenspider)
* Missing end quote in oracledb_session #4852 (miah)
* Fixes all OSX notarization issues #4835 (jonsmorrow)
* Fixed duplicate groups on osx by merging members by gid. #4833 (zenspider)
* Fixed --winrm_basic_auth_only option #4834 (shawnifoley)
* Fixed empty attributes array in json reporter #4815 (nazliBeit)
* Fixed: powershell doesnt care if 'regular executables' fail #4800 (miah)
* postfix_conf: Changed supported platform to unix #4794 (fzipi)

# Other / Scary:

* Removed ~50% of metaprogramming from LibraryEvalContext & Resource #4814 (zenspider)
* Removed all metaprogramming from ControlEvalContext #4778 (zenspider)
