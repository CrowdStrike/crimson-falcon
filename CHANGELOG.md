# Changelog

## [2.0.1](https://github.com/CrowdStrike/crimson-falcon/compare/v2.0.0...v2.0.1) (2026-12-28)


### Bug Fixes

* allow jwt 3.x and require patched jwt &gt;= 2.10.4 ([#75](https://github.com/CrowdStrike/crimson-falcon/issues/75)) ([02b6fec](https://github.com/CrowdStrike/crimson-falcon/commit/02b6fec10468cc68791a95378011803c01f29a82)), closes [#68](https://github.com/CrowdStrike/crimson-falcon/issues/68)


### Miscellaneous

* stop tracking .vscode editor settings ([#73](https://github.com/CrowdStrike/crimson-falcon/issues/73)) ([2e4dd35](https://github.com/CrowdStrike/crimson-falcon/commit/2e4dd35984e4be5b8ce2ba7592ede33ea40740a9))

## [2.0.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.6.0...v2.0.0) (2026-12-18)


### ⚠ BREAKING CHANGES

* crimson-falcon now requires Ruby >= 3.3. Users on Ruby 3.2 or earlier stay on the 1.x releases.

### Features

* regenerate SDK from latest swagger spec ([93df24e](https://github.com/CrowdStrike/crimson-falcon/commit/93df24e5a3169331a46276b2827a9237e726bf5f))
* require Ruby 3.3 or later ([631ddbb](https://github.com/CrowdStrike/crimson-falcon/commit/631ddbbba5fc4bbc174ab2087f8675366ac563d4))


### Miscellaneous

* harden GitHub Actions workflows ([#69](https://github.com/CrowdStrike/crimson-falcon/issues/69)) ([486ae24](https://github.com/CrowdStrike/crimson-falcon/commit/486ae24567e2e79dcec8e89fe5ed5303666b55b3))

## [1.6.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.5.0...v1.6.0) (2026-10-26)


### Features

* regenerate SDK from latest swagger spec ([25a6000](https://github.com/CrowdStrike/crimson-falcon/commit/25a60002f817dbdcb5242095b2538d814de877de))


### Bug Fixes

* group the authorization server metadata endpoint with oauth2 ([79f95b8](https://github.com/CrowdStrike/crimson-falcon/commit/79f95b8e7d11d236267ccff4d789e3fd2b20fedd))
* keep client_secret required on /oauth2/token ([aa8a742](https://github.com/CrowdStrike/crimson-falcon/commit/aa8a742752f6c8549dd3259a18707f8db4d7d4c9))
* restore the empty sensor update stage enum value ([e0fa057](https://github.com/CrowdStrike/crimson-falcon/commit/e0fa0579326d9450f826d1ce37a04fdbc461d51c))
* shorten the supported SaaS integration definition names ([3702084](https://github.com/CrowdStrike/crimson-falcon/commit/3702084869497e41d1e1fe223649d54068c6b4c3))

## [1.5.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.4.0...v1.5.0) (2026-10-12)


### Features

* regenerate SDK from latest swagger spec ([#64](https://github.com/CrowdStrike/crimson-falcon/issues/64)) ([4abfa90](https://github.com/CrowdStrike/crimson-falcon/commit/4abfa903bf628c7ae99aa661afeff93eb38a9198))

## [1.4.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.3.0...v1.4.0) (2026-07-23)


### Features

* regenerate SDK from latest swagger spec ([#62](https://github.com/CrowdStrike/crimson-falcon/issues/62)) ([8ec8d2d](https://github.com/CrowdStrike/crimson-falcon/commit/8ec8d2d8f03a938405e75481a89902d9ff122ba2))

## [1.3.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.2.0...v1.3.0) (2026-05-07)


### Features

* add make sync-wiki to publish docs to wiki repo ([#60](https://github.com/CrowdStrike/crimson-falcon/issues/60)) ([f93fbae](https://github.com/CrowdStrike/crimson-falcon/commit/f93fbaeb417620aecdbb2a3609ad37196fa2e475))
* regenerate SDK from latest swagger spec ([#61](https://github.com/CrowdStrike/crimson-falcon/issues/61)) ([bad2891](https://github.com/CrowdStrike/crimson-falcon/commit/bad2891bbbd860b4f41eeb5357a1dee9d782e71f))


### Bug Fixes

* harden GitHub Actions workflows for security ([#56](https://github.com/CrowdStrike/crimson-falcon/issues/56)) ([e4a3cc6](https://github.com/CrowdStrike/crimson-falcon/commit/e4a3cc6976a06cc7f32f3111624a54943ef3b4ac))


### Miscellaneous

* move generated docs to wiki repo ([#57](https://github.com/CrowdStrike/crimson-falcon/issues/57)) ([4413bee](https://github.com/CrowdStrike/crimson-falcon/commit/4413beefbd47c9afbe8cf573ba7c165299791921))

## [1.2.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.1.0...v1.2.0) (2025-07-08)


### Features

* latest SDK based on 7-8-20205 ([#53](https://github.com/CrowdStrike/crimson-falcon/issues/53)) ([437dc39](https://github.com/CrowdStrike/crimson-falcon/commit/437dc3979ab2071ba9ce6c14b2ba15ab68d922c9))

## [1.1.0](https://github.com/CrowdStrike/crimson-falcon/compare/v1.0.1...v1.1.0) (2025-06-04)


### Features

* latest SDK based on 6-4-2025 API spec ([718a002](https://github.com/CrowdStrike/crimson-falcon/commit/718a00277d4c57974297033152cdfce905ca4319))


### Bug Fixes

* rename object_id to avoid Ruby's method collision ([#51](https://github.com/CrowdStrike/crimson-falcon/issues/51)) ([7b5053e](https://github.com/CrowdStrike/crimson-falcon/commit/7b5053eaa0e9889cfeb9da57aba4fe141b638f28)), closes [#50](https://github.com/CrowdStrike/crimson-falcon/issues/50)

## [1.0.1](https://github.com/CrowdStrike/crimson-falcon/compare/v1.0.0...v1.0.1) (2025-04-02)


### Bug Fixes

* prevent recursion by using instance variable of hash ([#48](https://github.com/CrowdStrike/crimson-falcon/issues/48)) ([ba27d93](https://github.com/CrowdStrike/crimson-falcon/commit/ba27d936181f1228b37ac393ff694bb21ae5eb2b))

## [1.0.0](https://github.com/CrowdStrike/crimson-falcon/compare/v0.5.0...v1.0.0) (2025-01-27)


### ⚠ BREAKING CHANGES

* removes API suffix from classes ([#41](https://github.com/CrowdStrike/crimson-falcon/issues/41))

### Features

* 2025-01-27 swagger updates ([#45](https://github.com/CrowdStrike/crimson-falcon/issues/45)) ([f9451ee](https://github.com/CrowdStrike/crimson-falcon/commit/f9451eef2deb4c95d1643b869fdfe678025b92ab))
* removes API suffix from classes ([#41](https://github.com/CrowdStrike/crimson-falcon/issues/41)) ([94a8175](https://github.com/CrowdStrike/crimson-falcon/commit/94a81755e69c9f9d28c1c0ca3adf587a55fabb02))

## [0.5.0](https://github.com/CrowdStrike/crimson-falcon/compare/v0.4.1...v0.5.0) (2024-11-15)


### Features

* **sdk:** swagger updates for 2024-11-15  ([#40](https://github.com/CrowdStrike/crimson-falcon/issues/40)) ([d243d3a](https://github.com/CrowdStrike/crimson-falcon/commit/d243d3ab68462b59025611eab27feb60be5b161f))


### Bug Fixes

* **api_client:** fixes issue with token not renewing ([#37](https://github.com/CrowdStrike/crimson-falcon/issues/37)) ([ce3d7fe](https://github.com/CrowdStrike/crimson-falcon/commit/ce3d7fe10bc1ec80980b79331fa62de5e25d7f85))
* update swagger issues and update generation flow ([#39](https://github.com/CrowdStrike/crimson-falcon/issues/39)) ([4753d94](https://github.com/CrowdStrike/crimson-falcon/commit/4753d9468673b0163104aac38fc77d158a6b9bd6))

## [0.4.1](https://github.com/CrowdStrike/crimson-falcon/compare/v0.4.0...v0.4.1) (2024-02-20)


### Bug Fixes

* default encoding for array params should be :multi ([#31](https://github.com/CrowdStrike/crimson-falcon/issues/31)) ([cc4ef22](https://github.com/CrowdStrike/crimson-falcon/commit/cc4ef22c24c00f53f025197c456e3b99cf842595)), closes [#26](https://github.com/CrowdStrike/crimson-falcon/issues/26)

## [0.4.0](https://github.com/CrowdStrike/crimson-falcon/compare/v0.3.0...v0.4.0) (2024-02-16)


### Features

* **sdk:** swagger updates for 2024-01-26 release ([#28](https://github.com/CrowdStrike/crimson-falcon/issues/28)) ([58b7df7](https://github.com/CrowdStrike/crimson-falcon/commit/58b7df7b89c5ac0b601e63bee50958312c643182))

## [0.3.0](https://github.com/CrowdStrike/crimson-falcon/compare/v0.2.1...v0.3.0) (2023-08-05)


### Features

* **sdk:** swagger updates for 2023-08-03 release ([#24](https://github.com/CrowdStrike/crimson-falcon/issues/24)) ([e86ebf9](https://github.com/CrowdStrike/crimson-falcon/commit/e86ebf99d7a11a9fd7ab4c4b1caad0d5b2ef9b6c))

## [0.2.1](https://github.com/CrowdStrike/crimson-falcon/compare/v0.2.0...v0.2.1) (2023-07-20)


### Bug Fixes

* update gsub regex to prevent ReDoS ([#22](https://github.com/CrowdStrike/crimson-falcon/issues/22)) ([f2c205e](https://github.com/CrowdStrike/crimson-falcon/commit/f2c205e7251dd82b378789b746959fc349f364fd))
* update json_mime logic to prevent ReDoS issues ([#20](https://github.com/CrowdStrike/crimson-falcon/issues/20)) ([de40575](https://github.com/CrowdStrike/crimson-falcon/commit/de4057575b1ef4852bd204b10fe19654fd05da4e))

## [0.2.0](https://github.com/CrowdStrike/crimson-falcon/compare/v0.1.2...v0.2.0) (2023-07-18)


### Features

* new hosts sample - list hosts by sensor version ([7573ee1](https://github.com/CrowdStrike/crimson-falcon/commit/7573ee114cb1661db113fba443d5b48e2414e792))


### Bug Fixes

* add correct url for doc link + rubocop update ([15df0e9](https://github.com/CrowdStrike/crimson-falcon/commit/15df0e9c3e5117dac7739388c13400d5a79262c3))
* put cli first, before env, updated options ([8801084](https://github.com/CrowdStrike/crimson-falcon/commit/880108458a7c7cbb00d21d39a7d8fea6ee3921b6))

## [0.1.2](https://github.com/CrowdStrike/crimson-falcon/compare/v0.1.1...v0.1.2) (2023-07-14)


### Bug Fixes

* adding inline comment to manage version in template ([30ca291](https://github.com/CrowdStrike/crimson-falcon/commit/30ca29176684978d24b5341abcf4ef5d402aa9d9))
* README ([32e093c](https://github.com/CrowdStrike/crimson-falcon/commit/32e093c0658898ed25c729e2f48d9755e7c8a81c))
* update openapi config version template ([588a8a8](https://github.com/CrowdStrike/crimson-falcon/commit/588a8a85a92b699aec1e9dc3bce3ae638ec0f337))

## [v0.1.1](https://github.com/CrowdStrike/crimson-falcon/tree/v0.1.1) (2023-06-24)

[Full Changelog](https://github.com/CrowdStrike/crimson-falcon/compare/b06a0cabc2a773a3f1a5893a3bbd18fd0191618b...v0.1.1)

**Implemented enhancements:**

- Samples-init [\#3](https://github.com/CrowdStrike/crimson-falcon/pull/3) ([carlosmmatos](https://github.com/carlosmmatos))
- Additional changes prior to samples [\#2](https://github.com/CrowdStrike/crimson-falcon/pull/2) ([carlosmmatos](https://github.com/carlosmmatos))

**Closed issues:**

- test [\#1](https://github.com/CrowdStrike/crimson-falcon/issues/1)
