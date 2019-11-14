## New Features

-

## Improvements

-

## Bug Fixes

- You can now use inputs in `describe.one` blocks (#4666)
- The `npm` resource now works with a custom path on Windows  (#4548)
- The `npm` resource now works under sudo on Unix (#4548)
- (zenspider) Changed `Inspec::FileProvider` to try to encode UTF-8 and convert newlines (for Windows). [How does this affect users? What behavior changes as a result?]
- (zenspider) Rearranged lib/inspec/metadata.rb to break circularity on load. [How does this affect users? What behavior changes as a result?]
- (zenspider) Pre-load the gem resource to override the global gem method. [How does this affect users? What behavior changes as a result?]

## Breaking Changes

-
