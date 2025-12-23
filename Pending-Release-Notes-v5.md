Release date: January 15, 2026

## Improvements
- Added build support for Amazon Linux 2023 ([#7636](https://github.com/inspec/inspec/pull/7636))
- Added build support for RHEL 10 ([#7649](https://github.com/inspec/inspec/pull/7649))
- Added build support for Windows 2025 ([#7659](https://github.com/inspec/inspec/pull/7659))
- Removed Omnibus build support for macOS 12 ([#7615](https://github.com/inspec/inspec/pull/7615))
- Updated documentation for SOCKS5 proxy support and Kerberos authentication CLI options ([#7510](https://github.com/inspec/inspec/pull/7510))
- Fixed tar profile handling ([#7651](https://github.com/inspec/inspec/pull/7651))
- Improved Windows local transport security (train [#797](https://github.com/inspec/train/pull/797))

This implements security best practices for Windows named pipe usage in the local transport.
Randomizes pipe names
Sets strict ACLs on named pipes
Verifies pipe ownership before connecting
Ensures fully qualified paths are used for PowerShell execution
- add chainguard/wolfi linux distro (train [#812](https://github.com/inspec/train/pull/812))

Detect and identify Chainguard's linux distros, Wolfi and Chainguard OS. These were originally forked from alpine but are now independent, based on glibc amongst other things. However, like alpine and others, by default the distros use busybox for core system utilities like stat instead of coreutils, and so when train/inspec is used to gather information from these platforms, the simplified version of stat needs to be used.
## Dependency updates
- Update ffi dependency to allow versions >= 1.16.0 and < 1.18 ([#814](https://github.com/inspec/train/pull/814))
## Security Fixes



