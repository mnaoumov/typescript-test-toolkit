# CHANGELOG

## 1.2.1

This release has 2 fixes and 4 documentation changes. 15 maintenance commits (tests, build, CI, refactoring, dependencies) are not listed.

### Fixed

- **setup:** do not let an operation that never ends fail every later test
- **strict-proxy:** read the current value of a getter or reassigned property

### Documentation

- say the typescript-lib dependency range is deliberate
- add the Support section with the Buy Me a Coffee button
- refresh the See also comparison
- add the README badge line

## 1.2.0

This release has 1 new feature.

### New

- **node-web-globals:** restore TextEncoder and TextDecoder, which jest-environment-jsdom lacks

## 1.1.0

This release has 1 new feature and 5 documentation changes. 8 maintenance commits (tests, build, CI, refactoring, dependencies) are not listed.

### New

- **deps:** accept @mnaoumov/typescript-lib 4 alongside 3.1

### Documentation

- **changelog:** regroup the published release notes for readers
- **readme:** add a Changelog section linking CHANGELOG.md
- drop the Obsidian resources link from See also
- **readme:** compare related test-support libraries
- add issue-filing instructions for AI agents

## 1.0.3

This release has 1 documentation change. 4 maintenance commits (tests, build, CI, refactoring, dependencies) are not listed.

### Documentation

- check guide snippets and retired obsidian-dev-utils references

## 1.0.2

This release has 3 documentation changes. 3 maintenance commits (tests, build, CI, refactoring, dependencies) are not listed.

### Documentation

- **site:** replace the logo and favicon with the approved mark
- show the package logo as the documentation site's hero image
- link mnaoumov.dev/typescript-test-toolkit from the README

## 1.0.1

This release has 3 documentation changes. 1 maintenance commit (tests, build, CI, refactoring, dependencies) is not listed.

### Documentation

- publish the documentation site at mnaoumov.dev/typescript-test-toolkit
- name the setup and tracking endpoints by this package, not obsidian-dev-utils
- drop the stale note about the seeded lock holding obsidian 1.13.1

## 1.0.0

- Initial release as a standalone repository: the package moved out of the [`obsidian-dev-utils`](https://github.com/mnaoumov/obsidian-dev-utils) workspace with its history, and its version line restarts at `1.0.0`
