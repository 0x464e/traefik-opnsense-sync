# Changelog

## [0.4.0](https://github.com/0x464e/traefik-opnsense-sync/compare/v0.3.2...v0.4.0) (2026-12-11)


### Features

* **sync:** add a configurable delay to DNS override deletion ([#9](https://github.com/0x464e/traefik-opnsense-sync/issues/9)) ([928bfce](https://github.com/0x464e/traefik-opnsense-sync/commit/928bfce0dd49acf038ec8b0f2b19ece92ae72ab2))


### Continuous Integration

* **release-please:** update changelog sections to include more common semantic commit entries ([2165bb4](https://github.com/0x464e/traefik-opnsense-sync/commit/2165bb4994f8051b550d6933ba98db25efbde2a2))

## [0.3.2](https://github.com/0x464e/traefik-opnsense-sync/compare/v0.3.1...v0.3.2) (2026-09-19)


### Bug Fixes

* **opnsense:** fix invalid opnsense api request silently ignoring search criteria ([71ea579](https://github.com/0x464e/traefik-opnsense-sync/commit/71ea579093a27b8a9a60a1ad6b841ae1c2789851)), closes [#6](https://github.com/0x464e/traefik-opnsense-sync/issues/6)

## [0.3.1](https://github.com/0x464e/traefik-opnsense-sync/compare/v0.3.0...v0.3.1) (2025-11-10)


### Bug Fixes

* **logs:** print out actual invalid domain as opposed to empty match ([c8e42f8](https://github.com/0x464e/traefik-opnsense-sync/commit/c8e42f86981cb3c2740ccf890e5f0c264ffe7496))

## [0.3.0](https://github.com/0x464e/traefik-opnsense-sync/compare/v0.2.0...v0.3.0) (2025-11-10)


### ⚠ BREAKING CHANGES

* **config:** move dry_run option from top-level to sync config
* **config:** rename config entry reconcile to sync

### Code Refactoring

* **config:** move dry_run option from top-level to sync config ([15349f6](https://github.com/0x464e/traefik-opnsense-sync/commit/15349f6ce63070a0e44876a9fd27216306bee608))
* **config:** rename config entry reconcile to sync ([15349f6](https://github.com/0x464e/traefik-opnsense-sync/commit/15349f6ce63070a0e44876a9fd27216306bee608))

## [0.2.0](https://github.com/0x464e/traefik-opnsense-sync/compare/v0.1.0...v0.2.0) (2025-11-05)


### Features

* add commandline argument to print version ([309fbdb](https://github.com/0x464e/traefik-opnsense-sync/commit/309fbdb9a0c94d18d03cbd957aae3d5fb267989c))

## 0.1.0 (2025-10-31)


### Features

* initial release ([ab80ad3](https://github.com/0x464e/traefik-opnsense-sync/commit/ab80ad33ef8109bf78f4a57714e6a6cc53fca553))
