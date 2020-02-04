## Rough Draft:

* View https://github.com/inspec/inspec/releases to see if there are tags that are not promoted (ie, they don't have release notes attached and there is a "Show N newer tags" above the latest release).
* Update https://github.com/inspec/inspec/wiki/Pending-Release-Notes and get it edited and approved.

```
hub pr list -s "merged" -b "master" -f "%mI %t (%au %i)%n" -L <number of merged PRs> | sort
```

* When the release is ready to go out, go into slack and execute:
```
/expeditor promote inspec/inspec:master x.y.z
```
* Watch the `#inspec-notify` channel to monitor progress.

If you need to update the website follow these steps:

1. `cd www && bundle && bundle exec rake`
