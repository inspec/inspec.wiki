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
- Upgraded ffi from `~> 1.16.0` to `>= 1.16.0`, `< 1.18` (train [#814](https://github.com/inspec/train/pull/814))
- Upgraded multi_json in Omnibus from `1.15.0` to `1.18.0` ([#7647](https://github.com/inspec/inspec/pull/7647))
## Security Fixes
- Upgraded rack in Omnibus from `2.2.14` to `2.2.1` ([#7652](https://github.com/inspec/inspec/pull/7652))
- Remove rexml `< 3.4.2` from Omnibus ([#7653](https://github.com/inspec/inspec/pull/7653))
- Remove net-imap `< 0.2.5` from Omnibus ([#7654](https://github.com/inspec/inspec/pull/7654)), ([#7687](https://github.com/inspec/inspec/pull/7687))
- Upgraded resolv in Omnibus from `0.2.1` to `0.2.3` ([#7656](https://github.com/inspec/inspec/pull/7656))
- Upgraded openssl in Omnibus from `3.2.4` to `3.2.6` ([#7719](https://github.com/inspec/inspec/pull/7719))

## Bug Fixes
- Fixed the `uninitialized constant Gem::Package::TarWriter` error by adding the required dependency ([#7651](https://github.com/inspec/inspec/pull/7651))


