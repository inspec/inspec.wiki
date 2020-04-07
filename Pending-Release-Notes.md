## New Features
- Omnibus packages of InSpec for Windows 10 are now available.
- The `search` and `install` commands now accept a `--source` option that allows a gem source other than rubygems.org to used.
## Improvements
- The `virtualization` resource now supports detection of VMware, Hyper-V, Virtualbox, KVM and Xen hypervisors.
- The `virtualization` resource now has `virtual_system?` and `physical_system?` helper methods.
## Bug Fixes
- Fixed detection of Windows hosts in the `service` resource ([#4924](https://github.com/inspec/inspec/issues/4924)) 
## Backward Incompatibilities
-
