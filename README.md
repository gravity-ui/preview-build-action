# preview-build-action

A GitHub action that builds Storybook's static files and stores them into workflow artifacts.
It's the first action of sequence "Build -> Deploy".

## Inputs

- `pr` (optional) - PR number. Default: action grabs it from the workflow event.
- `node-version` (optional) - Node.js version used to build static files. Default: 14.
- `node-version-file`, (optional) - which file containing node version to use for running unit tests. If node-version and node-version-file are both provided the action will use version from node-version.

## Example

```yaml
name: Preview Build

on:
  pull_request:

jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
    - uses: gravity-ui/preview-build-action@v1
```
