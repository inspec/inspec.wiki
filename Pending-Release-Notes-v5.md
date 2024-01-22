## Bug Fixes
- Streaming reporter is fixed to capture progress correctly. ([6936](https://github.com/inspec/inspec/pull/6936))

- Added backward compatibility for waivers with Chef Infra Client compliance phase. Chef Infra client compliance phase passes waiver data to InSpec via inputs; hence, there needs to be support to read inputs for waivers. ([6920](https://github.com/inspec/inspec/pull/6920))

- Removed dependency on the activesupport Gem by removing the `blank?` method. ([6916](https://github.com/inspec/inspec/pull/6916))
 