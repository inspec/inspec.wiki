Release Date: 17th October, 2025
## New Features
- Remove elasticsearch resources. ([#7188](https://github.com/inspec/inspec/pull/7188))
- Remove podman resources. ([#7238](https://github.com/inspec/inspec/pull/7238))
- Cleanup MongoDB resources and documentation from InSpec. ([#7169](https://github.com/inspec/inspec/pull/7169))
- Cleanup ibmdb2 resources from Inspec repo. ([#7190](https://github.com/inspec/inspec/pull/7190))
- Cleanup RabbitMQ resources and documentation from InSpec. ([#7183](https://github.com/inspec/inspec/pull/7183))
- Remove the sybase resources from core. ([#7171](https://github.com/inspec/inspec/pull/7171))
- Remove docker resources from core. ([#7170](https://github.com/inspec/inspec/pull/7170))
- Remove Opa resources from Inspec. ([#7314](https://github.com/inspec/inspec/pull/7314))
- Auto-resolve gem conflicts functionality. ([#7258](https://github.com/inspec/inspec/pull/7258))
- Implement sources handling for gem dependencies. ([#7244](https://github.com/inspec/inspec/pull/7244))
- Implement version handling of resource pack gem via git fetcher. ([#7239](https://github.com/inspec/inspec/pull/7239))
- Private rubygem server integration. ([#7275](https://github.com/inspec/inspec/pull/7275))
- Resource pack fallback support. ([#7097](https://github.com/inspec/inspec/pull/7097))
- Gem-based resource packs. ([#7096](https://github.com/inspec/inspec/pull/7096))
- Resolve inspec config dir in habitat. ([#7342](https://github.com/inspec/inspec/pull/7342))
- Support resource packs with vendor. ([#7355](https://github.com/inspec/inspec/pull/7355))
- Added support to use trace level debug with log level flag. ([#7513](https://github.com/inspec/inspec/pull/7513))

## Improvements
- Fix type mismatch comparison. ([#7252](https://github.com/inspec/inspec/pull/7252))
- Troubleshooting steps documentation for resource pack dependency issue. ([#7278](https://github.com/inspec/inspec/pull/7278))
- Documentation change for gem based resource packs dependencies. ([#7274](https://github.com/inspec/inspec/pull/7274))

## Bug Fixes
- Update groups resource to use `getent` utility. ([#7290](https://github.com/inspec/inspec/pull/7290))
- Fix inspec check for a profile with only comments or empty file. ([#7333](https://github.com/inspec/inspec/pull/7333))
- Improve error handling for audit_policy resource. ([#7335](https://github.com/inspec/inspec/pull/7335))
- Waivers error handling fix. ([#7344](https://github.com/inspec/inspec/pull/7344))
- Fix unspecified class error while running waiver file with --filter-waived-controls flag. ([#7395](https://github.com/inspec/inspec/pull/7395))

## Dependency Updates
- Ruby upgrade 3.4.2. ([#7380](https://github.com/inspec/inspec/pull/7380))
- Habitat package upgrade for Ruby 3.4.x - Windows. ([#7401](https://github.com/inspec/inspec/pull/7401))
- Habitat package upgrade for Ruby 3.4.x - Linux. ([#7400](https://github.com/inspec/inspec/pull/7400))
- Tomlrb dependency update from `">= 1.2"` to `">= 1.3"` ([#7328](https://github.com/inspec/inspec/pull/7328))
- Update Faraday middleware from `">= 0.12.2", "< 1.1"` to `"~> 1.2", ">= 1.2.1"`. ([#7286](https://github.com/inspec/inspec/pull/7286))