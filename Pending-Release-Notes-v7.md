Release Date: October 16th, 2025

## New features

### Resource modernization

We've removed several sets of resources from InSpec core and are now releasing them separately in the following resource packs:

-  Elasticsearch ([#7188](https://github.com/inspec/inspec/pull/7188))
-  Docker ([#7170](https://github.com/inspec/inspec/pull/7170))
-  IBM DB2 ([#7190](https://github.com/inspec/inspec/pull/7190))
-  MongoDB ([#7169](https://github.com/inspec/inspec/pull/7169))
-  OPA ([#7314](https://github.com/inspec/inspec/pull/7314))
-  Podman ([#7238](https://github.com/inspec/inspec/pull/7238))
-  RabbitMQ ([#7183](https://github.com/inspec/inspec/pull/7183))
-  Sybase ([#7171](https://github.com/inspec/inspec/pull/7171))

These resource packs are released as Ruby gems and can be added as profile dependencies. For example:


```yaml
depends:
  - name: inspec-ibmdb2-resources
    gem: inspec-ibmdb2-resources
```

We've added these features: 

- Automatic fallback to install missing resource pack gems, ensuring backward compatibility ([#7097](https://github.com/inspec/inspec/pull/7097))
- Automatic resolution of gem conflicts ([#7258](https://github.com/inspec/inspec/pull/7258))
- Improved dependency and source management for gem-based resources ([#7244](https://github.com/inspec/inspec/pull/7244))
- Version support for gem-based resources ([#7239](https://github.com/inspec/inspec/pull/7239))
- Support for vendoring gem-based resources ([#7355](https://github.com/inspec/inspec/pull/7355)) 


This modular approach streamlines InSpec core, maintains full profile compatibility, and enables independent development and delivery of future resource packs.

#### Resource pack availability

At the time of this release, the following resource packs aren't available:

- Ibmdb2
- Sybase
- Opa

These resource packs will be made available as Ruby gems from Chef's Ruby gem server in a future release.

### Licensing changes

Licensing requirements for Chef InSpec 7 depend on the distribution method:
   
- No license is required for official distributions, like the Chef Habitat package.
- A License is required for unofficial distributions, for example, when installing with the `inspec` gem.

Licensing is automatically managed based on the distribution and can't be manually enabled or disabled.

## Improvements

- Added support for `--log-level trace`, providing the most detailed logging for troubleshooting complex profile execution and resource loading issues. ([#7513](https://github.com/inspec/inspec/pull/7513))

## Bug fixes

- Resolved a gem version comparison type mismatch issue.  ([#7252](https://github.com/inspec/inspec/pull/7252))

## Dependency updates

- Upgraded Ruby to 3.4.2. ([#7380](https://github.com/inspec/inspec/pull/7380))
- Upgraded Habitat package for Ruby 3.4.x:
  - Windows ([#7401](https://github.com/inspec/inspec/pull/7401))
  - Linux ([#7400](https://github.com/inspec/inspec/pull/7400))
- Updated `tomlrb` from  >= 1.2  to  >= 1.3  ([#7328](https://github.com/inspec/inspec/pull/7328))
- Updated `faraday_middleware` from  >= 0.12.2, < 1.1  to  ~> 1.2, >= 1.2.1 . ([#7286](https://github.com/inspec/inspec/pull/7286))
- Updated `ostruct` from  ~> 0.1.0  to  >= 0.1, < 0.7  ([#7548](https://github.com/inspec/inspec/pull/7548))
- Updated `rubyzip` from  >= 1.2.2, < 3.0  to  >= 1.2.2, < 4.0  ([#7550](https://github.com/inspec/inspec/pull/7550))
- Updated `thor` from  >= 0.20, < 1.3.0  to  >= 0.20, < 1.5.0  ([#7551](https://github.com/inspec/inspec/pull/7551))
- Updated `parslet` from  >= 1.5, < 2.0  to  >= 1.5, < 3.0  ([#7552](https://github.com/inspec/inspec/pull/7552))
- Updated `rspec-its` from  ~> 1.2  to  >= 1.2, < 3.0  ([#7553](https://github.com/inspec/inspec/pull/7553))