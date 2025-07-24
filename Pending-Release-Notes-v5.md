Release Date: 31 July,2025

## Bug fixes
- Fixed Git fetcher logic to clear empty or invalid cache directory on fetch ([#7398](https://github.com/inspec/inspec/pull/7398))
- Fixed `Tried to load unspecified class: Date error` exception that occurred when running an InSpec profile with a waiver file containing `expiration_date` while using the `--filter-waived-controls` flag. ([#7391](https://github.com/inspec/inspec/pull/7391))

## CVEs
- Upgraded Rack dependency in Omnibus from `2.2.11` to `2.2.14` to address [CVE-2025-46727](https://nvd.nist.gov/vuln/detail/cve-2025-46727)([#7428](https://github.com/inspec/inspec/pull/7428))
- Upgraded `thor` from `>= 0.20, < 1.3.0` to `>= 0.20, < 1.5.0` to address [CVE-2025-54314](https://nvd.nist.gov/vuln/detail/CVE-2025-54314)([#7442](https://github.com/inspec/inspec/pull/7442))
- Upgraded `thor` dependency in Omnibus from `1.3.1` to `1.4.0` to address [CVE-2025-54314](https://nvd.nist.gov/vuln/detail/CVE-2025-54314)([#7461](https://github.com/inspec/inspec/pull/7461))

## Dependency Updates
- Dropped Ruby 3.0 support ([#7359](https://github.com/inspec/inspec/pull/7359))
- Upgraded Ruby and Ruby Devkit to 3.1.7 for Habitat packages ([#7417](https://github.com/inspec/inspec/pull/7417))
- Upgraded Ruby and Ruby Devkit to 3.1.7 for Omnibus packages ([#7423](https://github.com/inspec/inspec/pull/7423))
- Upgraded `rspec-its` from `~> 1.2` to `>= 1.2, < 3.0` ([#7436](https://github.com/inspec/inspec/pull/7436))
- Upgraded `rspec` from `>= 3.9, <= 3.12` to `>= 3.9, <= 3.14` ([#7432](https://github.com/inspec/inspec/pull/7432))
