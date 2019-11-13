## New Features

-

## Improvements

- (zenspider) Made pushing the website easier.

## Bug Fixes

- You can now use inputs in `describe.one` blocks (#4666)
- `npm` resource now works on Windows with a custom path (#4548)
- `npm` resource now works on Unix under sudo (#4548)
- (zenspider) Changed `Inspec::FileProvider` to try to encode UTF-8 and convert newlines (for Windows).
- (zenspider) Rearranged lib/inspec/metadata.rb to break circularity on load.
- (zenspider) Fixed up duplicate aws resources on the website.
- (zenspider) Pre-load the gem resource to override the global gem method.
- (zenspider) Removed all aws doco (comes from inspec-aws instead).

## Breaking Changes

-
