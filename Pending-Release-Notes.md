## New Features

- You can now mark controls as being administratively expected to fail - we call this "[waivers](https://www.inspec.io/docs/reference/waivers/)". 

## Improvements

- What Do You Call...?: The `interface` resource now has a `name` property.
- Dazed and Conf-user-ed: Expanded user resource to include the `passwordage`, `maxbadpasswords`, and `badpasswordattempts` properties on windows. (https://github.com/inspec/inspec/issues/4452)

## Bug Fixes

- Repaired: Fixed a regression in which most RSpec-based matchers were broken [#4564](https://github.com/inspec/inspec/issues/4564).
- No More Misdirection: The `apt` resources now correctly parse quoted repository addresses.
- Back In Action: `inspec env` works again, instead of erroneously stacktracing.
- 

## Backward Incompatibilities

-
