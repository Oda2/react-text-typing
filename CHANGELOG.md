# Changelog

All notable changes to this project will be documented in this file.

## [0.7.1] - 2026-12-29

### Security

- Fixed Dependabot security alerts in development and transitive dependencies:
  - `cross-spawn` from 7.0.6 to 7.1.2 (#676)
  - `minimatch`, `glob`, `@vitest/mocker` and `uuid` via lockfile updates (#713)

### Dependencies

- Bumped `typescript-eslint` from 8.73.0 to 8.79.0 (#666, #700, #713)
- Bumped `cypress` from 16.3.0 to 16.7.0 (#668, #696, #713)
- Bumped `@types/node` from 26.6.6 to 26.6.12 (#670, #708)
- Bumped `@types/react` from 19.3.0 to 19.3.4 (#672, #713)
- Bumped `eslint-plugin-storybook` from 10.6.8 to 11.1.2 (#674, #713)
- Bumped `eslint-plugin-jest-dom` from 5.11.0 to 5.12.7 (#680, #713)
- Bumped `eslint-config-prettier` from 10.1.8 to 10.2.0 (#669, #713)
- Bumped `prettier` from 3.10.1 to 3.10.3 (#683, #702)
- Bumped `vitest` and `@vitest/coverage-v8` from 5.1.1 to 5.1.2 (#684, #689)
- Bumped `vite` from 8.3.8 to 8.4.6 (#686, #705, #713)
- Bumped `@microsoft/api-extractor` from 7.60.1 to 7.61.2 (#691, #713)
- Updated Storybook (`storybook`, `@storybook/addon-docs`, `@storybook/addon-links`, `@storybook/react`, `@storybook/react-vite`) from 10.6.x to 11.1.2 (#671, #713)
- Updated `jsdom` from 29.1.1 to 31.3.0 (#713)
- Updated `package-lock.json`, added `.storybook/storybook.lock` and adjusted the `fontSize` test for jsdom 31 computed style resolution (#713)

### Notes

- No runtime or public API changes.

[0.7.1]: https://github.com/Oda2/react-text-typing/compare/0.7.0...0.7.1
