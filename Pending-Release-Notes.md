## New Features

- Commands can now be set to timeout using the [command resource](https://docs.chef.io/inspec/resources/command/) or the [`--command-timeout`](https://docs.chef.io/inspec/cli/) option in the CLI. Commands timeout by default after one hour. ([#5443](https://github.com/inspec/inspec/pull/5443))
- Added the [`--docker-url`](https://docs.chef.io/inspec/cli/) CLI option, which can be used to specify the URI to connect to the Docker Engine. ([#5445](https://github.com/inspec/inspec/pull/5445))
- Added support for targeting Linux and Windows containers running on Docker Desktop for Windows. ([train #674](https://github.com/inspec/train/pull/674))


## Bug Fixes

- Hash inputs will now be loaded consistently and accessed as strings or symbols. ([#5446](https://github.com/inspec/inspec/pull/5446))

