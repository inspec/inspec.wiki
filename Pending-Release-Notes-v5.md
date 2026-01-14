Release date: January 15, 2026

## Improvements
- Added build support for Amazon Linux 2023 ([#7636](https://github.com/inspec/inspec/pull/7636))
- Added build support for RHEL 10 ([#7649](https://github.com/inspec/inspec/pull/7649))
- Added build support for Windows 2025 ([#7659](https://github.com/inspec/inspec/pull/7659))
- Added os detection support for Chainguard Linux distros (Wolfi and Chainguard OS) (train [#812](https://github.com/inspec/train/pull/812))
- Added support to allow TCPS connection to Oracle DB while using oracledb_session resource (([#7684](https://github.com/inspec/inspec/pull/7684))
     
        The user can use the following additional parameters for TCPS connection

       `tns_alias`: TNS alias from tnsnames.ora (recommended for TCPS/SSL connections)
       `env`: ash of environment variables (e.g., TNS_ADMIN, LD_LIBRARY_PATH, ORACLE_HOME)
   
        Example:
        `sql = oracledb_session(
        user: 'my_user',
        password: 'password',
        tns_alias: 'MYDB_TCPS',
        env: {
          'TNS_ADMIN' => '/path/to/tnsnames',
          'LD_LIBRARY_PATH' => '/opt/oracle/instantclient'
         }
        )

        describe sql.query('SELECT * FROM dual').row(0).column('dummy') do
          its('value') { should eq 'X' }
        end`

## Dependency updates
- Upgraded `ffi` from `~> 1.16.0` to `>= 1.16.0`, `< 1.18` (train [#814](https://github.com/inspec/train/pull/814))
- Upgraded `multi_json` in `Omnibus` to `1.18.0` ([#7647](https://github.com/inspec/inspec/pull/7647))
- Upgraded `ostruct` from `~> 0.1.0` to `~> 0.6.0` (train [#819](https://github.com/inspec/train/pull/819))
## Security Fixes
- Upgraded the `rack` gem to 3.2.4. ([#7652](https://github.com/inspec/inspec/pull/7652))
- Removed vulnerable bundled versions of the `rexml` gem. ([#7653](https://github.com/inspec/inspec/pull/7653))
- Removed vulnerable bundled versions of the `net-imap` gem. ([#7654](https://github.com/inspec/inspec/pull/7654)), ([#7687](https://github.com/inspec/inspec/pull/7687))
- Upgraded `resolv` gem to 0.2.1. ([#7656](https://github.com/inspec/inspec/pull/7656))
- Upgraded `openssl` to 3.2.6 ([#7719](https://github.com/inspec/inspec/pull/7719))
- Upgraded `aws-sdk-s3` to `~> 1.208.0` (train-aws [#588](https://github.com/inspec/train-aws/pull/588))
- Upgraded `aws-partitions` to `~> 1.992.0` (train-aws [#588](https://github.com/inspec/train-aws/pull/588))
- Upgraded `aws-sdk-core` to `~> 3.234.0` (train-aws [#588](https://github.com/inspec/train-aws/pull/588))
- Pinned `connection_pool` to `>= 2.5`, `< 3.0` ([#7703](https://github.com/inspec/inspec/pull/7703))
- Enhanced Windows named pipe security by enforcing strict ownership validation before connection. (train [#818](https://github.com/inspec/train/pull/818))

## Bug Fixes
- Fixed the `uninitialized constant Gem::Package::TarWriter` error by adding the required dependency ([#7651](https://github.com/inspec/inspec/pull/7651))

## Packaging
We no longer build packages for:
- macOS 12 x86-64
- macOS 12 ARM64


