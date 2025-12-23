Release date: January 15, 2026

## Improvements
- Added build support for Amazon Linux 2023 ([#7636](https://github.com/inspec/inspec/pull/7636))
- Added build support for RHEL 10 ([#7649](https://github.com/inspec/inspec/pull/7649))
- Added build support for Windows 2025 ([#7659](https://github.com/inspec/inspec/pull/7659))
- Removed Omnibus build support for macOS 12 ([#7615](https://github.com/inspec/inspec/pull/7615))
- Updated documentation for SOCKS5 proxy support and Kerberos authentication CLI options ([#7510](https://github.com/inspec/inspec/pull/7510))
- Fixed tar profile handling ([#7651](https://github.com/inspec/inspec/pull/7651))
- This implements security best practices for Windows named pipe usage in the local transport. (train [#797](https://github.com/inspec/train/pull/797))
- Detect and identify Chainguard's linux distros, Wolfi and Chainguard OS. These were originally forked from alpine but are now independent, based on glibc amongst other things. However, like alpine and others, by default the distros use busybox for core system utilities like stat instead of coreutils, and so when train/inspec is used to gather information from these platforms, the simplified version of stat needs to be used. (train [#812](https://github.com/inspec/train/pull/812))
## Dependency updates
- Update ffi dependency to allow versions >= 1.16.0 and < 1.18 (train [#814](https://github.com/inspec/train/pull/814))
- Update multi_json requirement from ~> 1.15.0 to ~> 1.18.0 ([#7647](https://github.com/inspec/inspec/pull/7647))
## Security Fixes
- Updated rack to a more secure version ([#7652](https://github.com/inspec/inspec/pull/7652))
- Remove old rexml bundled gems ([#7653](https://github.com/inspec/inspec/pull/7653))
- Remove old net-imap gem ([#7654](https://github.com/inspec/inspec/pull/7654)), ([#7687](https://github.com/inspec/inspec/pull/7687))
- Updated resolv dependency ([#7656](https://github.com/inspec/inspec/pull/7656))
## Bug Fixes
- Fix reading/writing tar profiles issue ([#7651](https://github.com/inspec/inspec/pull/7651))


