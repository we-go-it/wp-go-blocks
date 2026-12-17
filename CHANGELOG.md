# Changelog

What changed in each version of we-go/wp-go-blocks, newest first. Versions follow semver and match the git tags (`vX.Y.Z`).

## 1.0.2 — 2026-12-17

- PHP 8.6: no deprecation notice on every request from the content API's class. Its constant `ContentApi::NAMESPACE` is now `ContentApi::REST_NAMESPACE`, a name PHP doesn't reserve.
- Tests: the JSON error expected is the running PHP's; 8.6 adds its location.

## 1.0.1 — 2026-11-12

- Licensed under MIT (`LICENSE`); it was proprietary.

## 1.0.0 — 2026-10-30

- First release as a package of its own, split out of wp-base; installs leave out the tests and the build tooling.
