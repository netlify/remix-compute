# Changelog

## [4.0.1](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v4.0.0...vite-plugin-react-router-v4.0.1) (2026-12-07)


### Bug Fixes

* **deps:** update dependency @netlify/edge-functions to v4 ([#726](https://github.com/netlify/remix-compute/issues/726)) ([1896cfc](https://github.com/netlify/remix-compute/commit/1896cfcff7492b650d85595f2e8f626bd2fd0f97))
* **deps:** update dependency @netlify/functions to v6 ([#729](https://github.com/netlify/remix-compute/issues/729)) ([923d0de](https://github.com/netlify/remix-compute/commit/923d0de3b13e83272d69058eafe4b469664b3de8))
* **deps:** update dependency @remix-run/node-fetch-server to v1 ([#727](https://github.com/netlify/remix-compute/issues/727)) ([05317dd](https://github.com/netlify/remix-compute/commit/05317dda584437d4b8640116ade65a8ef1b185b6))

## [4.0.0](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v3.1.1...vite-plugin-react-router-v4.0.0) (2026-06-18)


### ⚠ BREAKING CHANGES

* publish ESM only, remove CJS build ([#713](https://github.com/netlify/remix-compute/issues/713))
* require vite 6+, node.js 22.22+ ([#712](https://github.com/netlify/remix-compute/issues/712))

### Features

* publish ESM only, remove CJS build ([#713](https://github.com/netlify/remix-compute/issues/713)) ([1dece2c](https://github.com/netlify/remix-compute/commit/1dece2c82ff3011e20dfb953149f932cdf42e6ce))
* require vite 6+, node.js 22.22+ ([#712](https://github.com/netlify/remix-compute/issues/712)) ([a99b5c4](https://github.com/netlify/remix-compute/commit/a99b5c48be7cfb9ac4f1b87856c97bfdecb3f53f))
* support Vite Env API and React Router 8 ([#714](https://github.com/netlify/remix-compute/issues/714)) ([eeb3a82](https://github.com/netlify/remix-compute/commit/eeb3a82695d56ac5c98b1a9b0df77f44a76d90c9))

## [3.1.1](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v3.1.0...vite-plugin-react-router-v3.1.1) (2026-03-16)


### Bug Fixes

* **deps:** update dependency @remix-run/node-fetch-server to ^0.13.0 ([#654](https://github.com/netlify/remix-compute/issues/654)) ([7738224](https://github.com/netlify/remix-compute/commit/773822488bd9a7a3b2a3564614b56c03996784e4))

## [3.1.0](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v3.0.0...vite-plugin-react-router-v3.1.0) (2026-03-13)


### Features

* **vite-plugin-react-router:** support Hydrogen sites ([#641](https://github.com/netlify/remix-compute/issues/641)) ([923d9dc](https://github.com/netlify/remix-compute/commit/923d9dcba02ff6027d85bba697bd6cf1f1d09329))


### Bug Fixes

* actually use Hydrogen entry in dev ([#651](https://github.com/netlify/remix-compute/issues/651)) ([c8f93a2](https://github.com/netlify/remix-compute/commit/c8f93a2d2aeeb95f68d9cc5e2c9b876f8d875aff))

## [3.0.0](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.1.3...vite-plugin-react-router-v3.0.0) (2026-02-25)


### ⚠ BREAKING CHANGES

* Node.js 18 reached EOL in April 2024 and is no longer supported. The minimum required version is now Node.js 20.

### Features

* drop Node.js 18 support, require &gt;=20 ([#623](https://github.com/netlify/remix-compute/issues/623)) ([dc9c499](https://github.com/netlify/remix-compute/commit/dc9c4998e1909aa1a79116f7925249b0fb44b9f1))

## [2.1.3](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.1.2...vite-plugin-react-router-v2.1.3) (2026-01-19)


### Bug Fixes

* **vite-plugin-react-router:** fix prerendering by not clobbering SSR bundle entries ([#620](https://github.com/netlify/remix-compute/issues/620)) ([54851a9](https://github.com/netlify/remix-compute/commit/54851a92c4361c9987dc1cb34186bf73ddb1a38e))

## [2.1.2](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.1.1...vite-plugin-react-router-v2.1.2) (2025-11-08)


### Bug Fixes

* **vite-plugin-react-router:** fix custom `build.assetsDir` edge case ([#578](https://github.com/netlify/remix-compute/issues/578)) ([7316d95](https://github.com/netlify/remix-compute/commit/7316d95ea087e19dffe9414749c891642096c4cd))

## [2.1.1](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.1.0...vite-plugin-react-router-v2.1.1) (2025-11-06)


### Bug Fixes

* **@netlify/vite-plugin-react-router:** fix local dev with `edge: true` ([#572](https://github.com/netlify/remix-compute/issues/572)) ([dfb27c1](https://github.com/netlify/remix-compute/commit/dfb27c1cb52d253063b2c19dd52b05fb5ec8f4ce))

## [2.1.0](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.0.1...vite-plugin-react-router-v2.1.0) (2025-11-05)


### Features

* **@netlify/vite-plugin-react-router:** add edge support ([#562](https://github.com/netlify/remix-compute/issues/562)) ([bbcb41e](https://github.com/netlify/remix-compute/commit/bbcb41e9d6ffdb5483759fbb94fb5258092adf87))

## [2.0.1](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v2.0.0...vite-plugin-react-router-v2.0.1) (2025-10-20)


### Bug Fixes

* populate value for Netlify React Router context in dev ([#550](https://github.com/netlify/remix-compute/issues/550)) ([8d2c9fd](https://github.com/netlify/remix-compute/commit/8d2c9fd21090ca063d99a9e7094393932d870801))

## [2.0.0](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v1.0.1...vite-plugin-react-router-v2.0.0) (2025-10-16)

### ⚠ BREAKING CHANGES

* **@netlify/vite-plugin-react-router:** require React Router 7.9.0+ ([#546](https://github.com/netlify/remix-compute/issues/546))

Please make sure to upgrade `react-router` and other `@react-router/*` dependencies to 7.9.0 or later. Older versions are no longer supported.

### Features

* **@netlify/vite-plugin-react-router:** support React Router middleware ([#546](https://github.com/netlify/remix-compute/issues/546)) ([435fa15](https://github.com/netlify/remix-compute/commit/435fa158d80d78e86b0259c3a668c774ef70c565))

## [1.0.1](https://github.com/netlify/remix-compute/compare/vite-plugin-react-router-v1.0.0...vite-plugin-react-router-v1.0.1) (2025-04-04)


### Bug Fixes

* **deps:** support and test against Vite 6 ([#507](https://github.com/netlify/remix-compute/issues/507)) ([58c378a](https://github.com/netlify/remix-compute/commit/58c378ac6e1a723300f240756c1e26e577b00d44))

## 1.0.0 (2024-12-13)


### Features

* add @netlify/vite-plugin-react-router to support React Router 7 ([#472](https://github.com/netlify/remix-compute/issues/472)) ([aeeb979](https://github.com/netlify/remix-compute/commit/aeeb9792887838767d3ebd6f2e6bd05d4a379f4e))

## Changelog
