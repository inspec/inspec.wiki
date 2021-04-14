## New Features
- Added ability to pass inputs to InSpec shell using input file and cli ([#5452](https://github.com/inspec/inspec/pull/5452)) For more information, see [How can I set Inputs](https://docs.chef.io/inspec/inputs/#how-can-i-set-inputs) in the InSpec documentation.

## Bug Fixes
- **Fix SSH Timeout PTY allocation ([train #676](https://github.com/inspec/train/pull/676)).** We fixed a bug that caused occasional failures in some command resources that use SSH transport and send input over a pseudoterminal (PTY). In some cases, the PTY changed how the resource was interpreted. This bugfix still uses PTY but ensures that the input is parsed correctly

