## New Features
 * The sys_info resource has two new properties - manufacturer and model, which let you determine information about the hardware you are inspecting
-
## Improvements
 * After listening to user feedback, the `service` resource will no longer issue a deprecation warning when the `should be_running` matcher is used. There are no plans to remove this matcher in the foreseeable future.

-
## Bug Fixes
 * When installing plugins, the installer no longer tries to extract documentation from the underlying libraries (a process which usually failed).  This makes plugin installation much faster, more stable, and requires less disk space.
 * Properly handles and reports situations where resources are used in transports that are mutually incompatible (eg, using a `file` resource on the `aws` transport).

-
## Backward Incompatibilities
-