## Release Date: 13 December,2024
## New Features

- Introduce a `--legacy` flag in the `inspec automate upload` command to provide compatibility with legacy checks and export options. ([#7200](https://github.com/inspec/inspec/pull/7200))

## CVE's

- Version bumped for Ruby Webrick omnibus dependency from 1.8.1 to 1.9.1. An issue was discovered in the Webrick toolkit through 1.8.1 for Ruby. It allows HTTP request smuggling by providing both a Content-Length header and a Transfer-Encoding header. ([#7236](https://github.com/inspec/inspec/pull/7236))

## Improvements

- Improved regular expressions used to load README files from InSpec profiles. ([#7198](https://github.com/inspec/inspec/pull/7198))

## Dependency Updates

- Upgraded Ruby and Ruby Devkit to 3.1.6 due to outdated embedded Perl version in Ruby 3.1.2. ([#7174](https://github.com/inspec/inspec/pull/7174))


