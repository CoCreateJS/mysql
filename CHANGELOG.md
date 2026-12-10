## [3.0.2](https://github.com/CoCreateJS/mysql/compare/v3.0.1...v3.0.2) (2026-12-10)


### Bug Fixes

* update CoCreate dependency ranges ([00c6873](https://github.com/CoCreateJS/mysql/commit/00c68738872a46a51807e346e6c1e587de422b7f))

## [3.0.1](https://github.com/CoCreateJS/mysql/compare/v3.0.0...v3.0.1) (2026-12-10)


### Bug Fixes

* update dependencies and release automation ([5bf9351](https://github.com/CoCreateJS/mysql/commit/5bf9351fcc812818171eac0065576ff7fdbbb00e))

# [3.0.0](https://github.com/CoCreateJS/mysql/compare/v2.0.2...v3.0.0) (2026-12-04)


* feat!: use camelCase identity fields ([bf42826](https://github.com/CoCreateJS/mysql/commit/bf428267a51dbe32de4067c4d98ae69a133f2170))


### Bug Fixes

* standardize execute database payloads ([9996967](https://github.com/CoCreateJS/mysql/commit/99969675879726cac4771f47c5f54dd445f01ac9))
* update server dependencies and database behavior ([735d4c0](https://github.com/CoCreateJS/mysql/commit/735d4c01a0fcd17353577c8ef522d18b268779dc))


### BREAKING CHANGES

* Replace organization_id and user_id contracts with organizationId and userId.

## [2.0.2](https://github.com/CoCreateJS/mysql/compare/v2.0.1...v2.0.2) (2026-11-07)


### Bug Fixes

* bump CoCreate dependency versions ([3ce3e3e](https://github.com/CoCreateJS/mysql/commit/3ce3e3e1c87dbfae9d00e85701318a44bf0edc69))

## [2.0.1](https://github.com/CoCreateJS/mysql/compare/v2.0.0...v2.0.1) (2026-11-05)


### Bug Fixes

* upgrade CoCreate dependencies to v2 ([be05a75](https://github.com/CoCreateJS/mysql/commit/be05a756c4bda07852b3f4384de37cae9daaf6f4))

# [2.0.0](https://github.com/CoCreateJS/mysql/compare/v1.2.1...v2.0.0) (2026-11-02)


### Bug Fixes

* add Deno specific entries to .gitignore ([044890f](https://github.com/CoCreateJS/mysql/commit/044890fb531f346698d2b3f0c582bfe861771d2a))
* apply dotted unset operators to stored records ([66702c2](https://github.com/CoCreateJS/mysql/commit/66702c268a66712ceeb5f1ae63369fa1cc0f7a5c))
* bump [@cocreate](https://github.com/cocreate) dependencies ([206d50e](https://github.com/CoCreateJS/mysql/commit/206d50ef929446c90f2d0f3b23c2cab29d5735df))
* bump versions ([384472b](https://github.com/CoCreateJS/mysql/commit/384472bc1d86c3747402facd5ae1c45ae8c276eb))
* bump versions ([74e4dbf](https://github.com/CoCreateJS/mysql/commit/74e4dbf3c7125ccc37a63642c7b04ec4a0e45e4f))
* bumped dependencies ([052c0e1](https://github.com/CoCreateJS/mysql/commit/052c0e1a3c2a50a2cbd1ab5e2eabb9bdd7def8d4))
* remove trailing slash from node_modules entry in .gitignore ([0639ac4](https://github.com/CoCreateJS/mysql/commit/0639ac404ad9fe599ead317a62b9752f2067a16a))
* remove unused error handling and worker thread logic from index.js ([1a6b617](https://github.com/CoCreateJS/mysql/commit/1a6b61750970403709e3043f5692d2d1410ff860))
* replace legacy $filter field with filter ([30ce249](https://github.com/CoCreateJS/mysql/commit/30ce24918831cd271b0f525b6596abaf7a875c00))
* update exports path for dist in package.json ([98ede5f](https://github.com/CoCreateJS/mysql/commit/98ede5f8fbaa6fb03ac5de8ba49f2667c551c19e))
* update git url ([ebe1998](https://github.com/CoCreateJS/mysql/commit/ebe1998af2a4a8f6848661e56e8b3712f6c43061))
* update GitHub Actions to use latest versions and sync package.json description ([52e7806](https://github.com/CoCreateJS/mysql/commit/52e7806b82efe86128466508bf040bde0e53b5ef))


### chore

* record package identity migration as breaking ([d1fee7c](https://github.com/CoCreateJS/mysql/commit/d1fee7c0925339163801da3d93bbfd448ca7b74d))


### Features

* add MySQL database adapter with array, database, and object operations ([4d719b9](https://github.com/CoCreateJS/mysql/commit/4d719b9e32cde27dc324687933415278dc743c7d))
* aded dist ([b026fcc](https://github.com/CoCreateJS/mysql/commit/b026fccaa7bc95eefa85d60690d5f0f1fb4e6468))
* bump all dependencies ([e7a6be1](https://github.com/CoCreateJS/mysql/commit/e7a6be124dd757ac3e7e88a4674878d0a2447c38))
* bumped all dependency versions ([f75ca40](https://github.com/CoCreateJS/mysql/commit/f75ca40fc5e89f60fda9b678c87d5837dc1d94e4))
* dist build ([564f630](https://github.com/CoCreateJS/mysql/commit/564f63086681495d5f564d957058993d65e7b147))
* enhance MySQL worker isolate with error handling and CRUD execution support ([43e7a99](https://github.com/CoCreateJS/mysql/commit/43e7a99db3c294a78afc5c75181ec015a9b5d138))
* enhance package exports and add self-cleaning bundle plugin ([57a80ca](https://github.com/CoCreateJS/mysql/commit/57a80ca38583c7b72d83735f3b56338de305c5c7))
* integrate SelfCleaningBundlePlugin into webpack configuration and remove installer config ([73a0ff1](https://github.com/CoCreateJS/mysql/commit/73a0ff143847f8f6aa37fbd355b923bf280b4f2c))


### BREAKING CHANGES

* Consumers must install @cocreate/mysql and use the CoCreateJS repository identity; previous package and repository identities are no longer supported.

## [1.2.1](https://github.com/CoCreateJS/CoCreate-mysql/compare/v1.2.0...v1.2.1) (2026-07-19)


### Bug Fixes

* set default branch to main ([342cf86](https://github.com/CoCreateJS/CoCreate-mysql/commit/342cf86faecb87d16721eb24310d4715730d54cf))

# [1.2.0](https://github.com/CoCreateJS/CoCreate-mysql/compare/v1.1.0...v1.2.0) (2026-07-19)


### Features

* update README.md to reflect MySQL integration and enhance documentation ([e2546cb](https://github.com/CoCreateJS/CoCreate-mysql/commit/e2546cb459dd85d71f76e1d7335d2c8a8bea1ce1))

# [1.1.0](https://github.com/CoCreateJS/CoCreate-mysql/compare/v1.0.0...v1.1.0) (2026-07-18)


### Features

* update package.json description and keywords; migrate to ES modules in index.js ([1d6710a](https://github.com/CoCreateJS/CoCreate-mysql/commit/1d6710a5c0f0251762d3560eef9b1a49021e12ba))

# 1.0.0 (2026-07-18)


### Features

* Initial Release ([75ee5ef](https://github.com/CoCreateJS/CoCreate-mysql/commit/75ee5efc1714249150b96acbc28ff255ee3cf499))
