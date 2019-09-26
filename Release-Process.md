## Rough Draft:

* View https://github.com/inspec/inspec/releases to see if there are tags that are not promoted (ie, they don't have release notes attached and there is a "Show N newer tags" above the latest release).
* Update https://github.com/inspec/inspec/wiki/Pending-Release-Notes and get it edited and approved.
* When the release is ready to go out, go into slack and execute:
```
/expeditor promote inspec/inspec:master x.y.z
```
* Watch the `#inspec-notify` channel to monitor progress.

If you need to update the website follow these steps:

1. `cd www`
1. `BUNDLE_GEMFILE=./Gemfile bundle install`
1. `bundle exec rake www` - this will take a few minutes to rebuild the tutorial and all the site content. Do not type `yes` to proceed!
1. When prompted whether to proceed, validate the built site:
    * Open another terminal window and cd into the InSpec project directory.
    * Run: `ruby -run -e httpd . -p 8000`
    * Open a browser to http://localhost:8000 and spot-check the website:
      * Verify the "resources" section is alphabetized and that resources are rendering correctly
      * Verify that `http://localhost:8000/tutorial.html` is functional (Note: clicking `Try the Demo` does not work at this time)
    * `Control-c` to stop the local web server after validating the site content.
1. In the original terminal window, press `y` to release.
