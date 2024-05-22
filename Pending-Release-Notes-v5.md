## Bug Fixes

- Fixed the `virtualization.virtual_system?` helper in the virtualization resource to correctly return `true` if run against a Podman container. ([#6949](https://github.com/inspec/inspec/pull/6949))
- Silenced warnings about transforming the URL fetcher into the git fetcher when executing profiles from a Git repository. This message is now added to the debug log. ([#6956](https://github.com/inspec/inspec/pull/6956))
- Fixed the `Uninitialized constant Parser::AST::Processor::Mixin` error to resolve the failure with InSpec Core usage. ([#7036](https://github.com/inspec/inspec/pull/7036))
- Fixed an error with the URL fetcher which failed to work when the current directory is not a Git repository. ([#7023](https://github.com/inspec/inspec/pull/7023))

## Improvements

- Updated the output of the `cmp` matcher when a control fails while using a negation such as 'should_not'. ([#6986](https://github.com/inspec/inspec/pull/6986))

  For example, if the value of `key` is `3`, then this fails:
  
  ```ruby
  its(key) { should_not cmp "3" }
  ```
  
  and returns this output:
  
  ```plain
  expected: 3
       got: 3
  ```
  
  The updated output returns:
  
  ```plain
  expected it not to be == "3"
       got: 3
  ```

  Thanks [@Taknok](https://github.com/Taknok)!
