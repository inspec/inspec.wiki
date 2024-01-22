## Bug Fixes
- Streaming reporter is fixed to capture progress correctly. ([6936] https://github.com/inspec/inspec/pull/6936)

- Waiver backward compatibility with Chef Infra Client compliance phase. Chef Infra client compliance phase passes waiver information to InSpec via inputs; hence, there needs to be supported to read inputs for waivers. ([6920]https://github.com/inspec/inspec/pull/6920)

- Removed dependency on the activesupport Gem by removing the `blank?` method. ([6916](https://github.com/inspec/inspec/pull/6916))
 