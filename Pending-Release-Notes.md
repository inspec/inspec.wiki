## New Features
- Add option to filter empty profiles from report ([#5425](https://github.com/inspec/inspec/pull/5425))
- Expose conf_path, content, and params on auditd_conf ([#5422](https://github.com/inspec/inspec/pull/5422))
- Add ability to specify `--user` when connecting to docker containers ([train #669](https://github.com/inspec/train/pull/669))
- Add clear_cache CLI option ([#5266](http://github.com/inspec/inspec/pull/5266)) 
## Improvements
- Clarify include matcher docs on crontab resource ([#5419](https://github.com/inspec/inspec/pull/5419))
## Bug Fixes
- Fix `crontab` resource when passing username on AIX ([#5418](https://github.com/inspec/inspec/pull/5418))
- Add git to Docker build ([#5420](https://github.com/inspec/inspec/pull/5420))
- Fix backtrace when using `cmp` to compare with `nil` ([#5427](https://github.com/inspec/inspec/pull/5427))
## Backward Incompatibilities
- Update README to add note about Ruby 2.5 support ([#5424](https://github.com/inspec/inspec/pull/5424))
