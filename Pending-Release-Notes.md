## New Features
 * The sys_info resource has two new properties - manufacturer and model, which let you determine information about the hardware you are inspecting
-
## Improvements
 * After listening to user feedback, the `service` resource will no longer issue a deprecation warning when the `should be_running` matcher is used. There are no plans to remove this matcher in the foreseeable future.

-
## Bug Fixes
 * When installing plugins, the installer no longer tries to extract documentation from the underlying libraries (a process which usually failed).  This makes plugin installation much faster, more stable, and requires less disk space.
 * If an incompatible resource was used on an unsupported platform (such as a `file` resource on `aws`), under some circumstances a stackstace error could result. This has been improved to capture the error and.... (@rdavis)? 

-
## Backward Incompatibilities
-
