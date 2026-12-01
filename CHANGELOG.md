# Changelog

## [2.0.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.11.2...v2.0.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* **lint:** Lint plugins now receive the native Markdown-it 15 parser.

### Features

* **lint:** preserve CLI include attribution and directive diagnostics ([5aee8da](https://github.com/diplodoc-platform/yfmlint/commit/5aee8dae332540d1cbd61d8836019fd9cf0942c8))
* **lint:** run YFM linting on Markdown-it 15 ([54156de](https://github.com/diplodoc-platform/yfmlint/commit/54156de5c4cfbc7e82b3415f752ba53db735a52f))
* **lint:** use upstream markdownlint in YFMLint ([536a57c](https://github.com/diplodoc-platform/yfmlint/commit/536a57cd1097ab49ae6819084cdd21aa49b79758))


### Bug Fixes

* **deps:** use stable ranges for linter fixtures ([03308d9](https://github.com/diplodoc-platform/yfmlint/commit/03308d971cefe83da1dfe24a41dcd911a7cf11b1))
* isolate metadata exposed by token getters ([3413611](https://github.com/diplodoc-platform/yfmlint/commit/341361144b3087e18fd1ad13af5b01e01585a52e))
* **lint:** ignore configuration crossing the front matter boundary ([a4fb339](https://github.com/diplodoc-platform/yfmlint/commit/a4fb3398cca14c1e5e7db159344167d79932d849))
* **lint:** isolate front matter from body directives ([fef0cae](https://github.com/diplodoc-platform/yfmlint/commit/fef0cae74c42b46eb573a180bf222da73690b323))
* **lint:** preserve front matter offsets and metadata getters ([a611841](https://github.com/diplodoc-platform/yfmlint/commit/a611841151b4f22669f8e358248eba7bb56b1180))
* **lint:** preserve MD025 behavior after Markdown preambles ([80ff36d](https://github.com/diplodoc-platform/yfmlint/commit/80ff36d6b55769a870a816ed78b406e934cc5f8b))
* **lint:** preserve retained tokens and original front matter titles ([eba9ed5](https://github.com/diplodoc-platform/yfmlint/commit/eba9ed536cbcc655316fa03af4ddb503c609d0be))
* **lint:** reduce adapter overhead and declare runtime requirements ([849dc54](https://github.com/diplodoc-platform/yfmlint/commit/849dc54cb728f7966434ea4d9987f16ac85afdc7))
* **lint:** remove non-null assertions from include tests ([3838148](https://github.com/diplodoc-platform/yfmlint/commit/383814850568a09e4ceefa526587775503cb6df3))


### Performance Improvements

* **lint:** skip redundant work on metadata and plain documents ([aca97d0](https://github.com/diplodoc-platform/yfmlint/commit/aca97d087eb134d96552db68b264f11e7dd152ab))

## [1.11.2](https://github.com/diplodoc-platform/yfmlint/compare/v1.11.1...v1.11.2) (2026-10-30)


### Bug Fixes

* report only failed anchor destinations in context DOCSTOOLS-7022 ([8ab9744](https://github.com/diplodoc-platform/yfmlint/commit/8ab974438a94c3d1fab1792db0d7146ceb433b97))

## [1.11.1](https://github.com/diplodoc-platform/yfmlint/compare/v1.11.0...v1.11.1) (2026-10-26)


### Bug Fixes

* build exported artifacts reliably on Windows ([912ca72](https://github.com/diplodoc-platform/yfmlint/commit/912ca72b1afb45be2eb1e3408ab1907dd39eee55))
* verify exported artifacts only before publishing ([18152b4](https://github.com/diplodoc-platform/yfmlint/commit/18152b4ea3349360da58def341e13d5c2f74407f))

## [1.11.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.10.0...v1.11.0) (2026-10-14)


### Features

* warn on ambiguous custom heading anchors (YFM024) ([fa2dd13](https://github.com/diplodoc-platform/yfmlint/commit/fa2dd13c8164cf18d5761131de9b1b0bc5365844))


### Bug Fixes

* restrict YFM024 to empty shorthand heading anchors ([8e9d2c4](https://github.com/diplodoc-platform/yfmlint/commit/8e9d2c407152bc8b566f52b03bc0b2e588d44bf6))

## [1.10.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.9.4...v1.10.0) (2026-09-15)


### Features

* validate visibility audiences ([2060756](https://github.com/diplodoc-platform/yfmlint/commit/2060756eda55400f98939bfbd8ac745690b0b06d))


### Bug Fixes

* **yfmlint:** align visibility validation with parser DOCSTOOLS-6553 ([66df025](https://github.com/diplodoc-platform/yfmlint/commit/66df0250cd1bd008a4cd76b84db4d0b5c9b9fad0))

## [1.9.4](https://github.com/diplodoc-platform/yfmlint/compare/v1.9.3...v1.9.4) (2026-08-27)


### Bug Fixes

* **yfmlint:** utf16 in headers [#6545](https://github.com/diplodoc-platform/yfmlint/issues/6545) ([1f9afd9](https://github.com/diplodoc-platform/yfmlint/commit/1f9afd91cba7879f308b3e0c3c6f7043eaea7ded))

## [1.9.3](https://github.com/diplodoc-platform/yfmlint/compare/v1.9.2...v1.9.3) (2026-08-27)


### Bug Fixes

* **deps:** Update dev:@diplodoc/transform@4.77.15 ([3a44a4f](https://github.com/diplodoc-platform/yfmlint/commit/3a44a4f3c18cde870d4956455ba2fc7fa3ff3b8b))

## [1.9.2](https://github.com/diplodoc-platform/yfmlint/compare/v1.9.1...v1.9.2) (2026-08-25)


### Bug Fixes

* fixed directive regex ([#85](https://github.com/diplodoc-platform/yfmlint/issues/85)) ([88aaddd](https://github.com/diplodoc-platform/yfmlint/commit/88aaddd4f83d12e072121641328047c2a877f8fe))

## [1.9.1](https://github.com/diplodoc-platform/yfmlint/compare/v1.9.0...v1.9.1) (2026-08-07)


### Bug Fixes

* Upgrade typescript to 5.9.3 DOCSTOOLS-6357 ([4e11702](https://github.com/diplodoc-platform/yfmlint/commit/4e11702f3d8bd782ba4987a559ad5ee7f28e5eca))
* Upgrade typescript to 6.0.3 DOCSTOOLS-6359 ([e574f6e](https://github.com/diplodoc-platform/yfmlint/commit/e574f6ec20e886dcfc638a5a723d52d402e910fb))

## [1.9.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.8.0...v1.9.0) (2026-07-23)


### Features

* **yfmlint:** detect non-BMP (UTF-16) characters, set LogLevel = warn [[#367](https://github.com/diplodoc-platform/yfmlint/issues/367)] ([1d69223](https://github.com/diplodoc-platform/yfmlint/commit/1d6922342c21ed53f44b03d39bb2f483d64b089a))

## [1.8.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.7...v1.8.0) (2026-07-22)


### Features

* **yfmlint:** detect non-BMP (UTF-16) characters [#367](https://github.com/diplodoc-platform/yfmlint/issues/367) ([0f61b86](https://github.com/diplodoc-platform/yfmlint/commit/0f61b866dfad4d36978e9d829433715b03f8131a))

## [1.7.7](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.6...v1.7.7) (2026-07-14)


### Bug Fixes

* **yfmlint:** keep error level after double normalization [#5243](https://github.com/diplodoc-platform/yfmlint/issues/5243) ([c6ae569](https://github.com/diplodoc-platform/yfmlint/commit/c6ae5692f684f3610e8229f8d941f088fd27122e))

## [1.7.6](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.5...v1.7.6) (2026-05-28)


### Bug Fixes

* bootstrap ([93fbc01](https://github.com/diplodoc-platform/yfmlint/commit/93fbc0182640c83fdff88802d158c45a55e02ad6))
* **deps:** updated node to 24 ([0df0eb1](https://github.com/diplodoc-platform/yfmlint/commit/0df0eb158c613c116601f0f7a4fe17b61b008180))
* **deps:** updated node to 24 ([fa781a0](https://github.com/diplodoc-platform/yfmlint/commit/fa781a0d6b61524abcd67045814bb0051cbbe39c))

## [1.7.5](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.4...v1.7.5) (2026-04-27)


### Bug Fixes

* trimming pc blocks ([5aa4abc](https://github.com/diplodoc-platform/yfmlint/commit/5aa4abc004eb8af0cc1e2a0c3baa7705170d8b7a))
* trimming pc blocks ([1c256ab](https://github.com/diplodoc-platform/yfmlint/commit/1c256abe3930077f6f0552ef4759652ca8b8b9f9))

## [1.7.4](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.3...v1.7.4) (2026-04-27)


### Bug Fixes

* trimming pc blocks ([289ac6b](https://github.com/diplodoc-platform/yfmlint/commit/289ac6b4751dd6ce3c64065e9c85d6067ac6f3e7))
* trimming pc blocks ([ee93614](https://github.com/diplodoc-platform/yfmlint/commit/ee93614c58ca0e0c604a2bf30124a47c1875024d))

## [1.7.3](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.2...v1.7.3) (2026-04-16)


### Bug Fixes

* fixed YFM005 ([0c58e20](https://github.com/diplodoc-platform/yfmlint/commit/0c58e2043c2802c6b93f09120f5ec0417178d039))
* fixed YFM005 ([403c82d](https://github.com/diplodoc-platform/yfmlint/commit/403c82d680a4c1428aefb1a6a01aaeefe758e713))

## [1.7.2](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.1...v1.7.2) (2026-04-16)


### Bug Fixes

* fixed YFM020 ([5e5edf2](https://github.com/diplodoc-platform/yfmlint/commit/5e5edf2aa82eef8e8e8b482af2c390b3ccef3829))
* fixed YFM020 ([55f8fa6](https://github.com/diplodoc-platform/yfmlint/commit/55f8fa6206483b9a7df1cb3f268d4ab00282f351))

## [1.7.1](https://github.com/diplodoc-platform/yfmlint/compare/v1.7.0...v1.7.1) (2026-04-15)


### Bug Fixes

* fixed YFM005 ([02ef9fa](https://github.com/diplodoc-platform/yfmlint/commit/02ef9fa729fd79939f50a61adff682d8053c71bc))
* fixed YFM005 ([0b966d4](https://github.com/diplodoc-platform/yfmlint/commit/0b966d4e34642b5e8e93db68a9c2b3b140147939))

## [1.7.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.6.0...v1.7.0) (2026-04-13)


### Features

* added new rules ([2b90bf4](https://github.com/diplodoc-platform/yfmlint/commit/2b90bf48c4b4056871294d39c60c7e7afd9e5775))
* added rules 19-23 ([81c45f3](https://github.com/diplodoc-platform/yfmlint/commit/81c45f3120e35d72d463265f523b904500ae6ab0))


### Bug Fixes

* added customDirectives ([1b9ca14](https://github.com/diplodoc-platform/yfmlint/commit/1b9ca14ac34fc4a2c918acc05fb1893db39cadcf))
* added findInterleavedDirectiveIssues ([03039ef](https://github.com/diplodoc-platform/yfmlint/commit/03039ef45ddf8c8999a55f28532902d7d0117aaa))
* fixed rules ([8a77479](https://github.com/diplodoc-platform/yfmlint/commit/8a77479aaff0fb468608b907b4d2115af78fa2a1))
* fixed tests ([0030a7b](https://github.com/diplodoc-platform/yfmlint/commit/0030a7b5dacd75e710aaaa14774b6804da233d5f))
* sync package-lock.json with package.json ([dbdd38c](https://github.com/diplodoc-platform/yfmlint/commit/dbdd38c047feda13c856d6f40000b231b8c53da1))
* sync package-lock.json with package.json ([a15e8a0](https://github.com/diplodoc-platform/yfmlint/commit/a15e8a022a35b54c1e62c9c02eea90d8825862fd))
* YFM005 -&gt; WARN ([d1ff7b4](https://github.com/diplodoc-platform/yfmlint/commit/d1ff7b4cc50600d7f4bb180c1431d739f8ddb157))

## [1.6.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.5.0...v1.6.0) (2026-03-23)


### Features

* Change yfm009 to error, add yfm018 ([3a1b63f](https://github.com/diplodoc-platform/yfmlint/commit/3a1b63f9f76bb59b8d3b73f9132821a5eb0bd1e0))
* Expose getLogLevel helper ([0b0c4c3](https://github.com/diplodoc-platform/yfmlint/commit/0b0c4c30b7ff842b4125410519f4811c1101d83a))
* Expose normalizeConfig util ([31f0746](https://github.com/diplodoc-platform/yfmlint/commit/31f0746086859bf099a61326e69d48c8c17a43d1))
* **yfmlint:** use token source metadata for include chain in error context ([392c5b2](https://github.com/diplodoc-platform/yfmlint/commit/392c5b272bb14a76f3f7ba8e7a71a0ea2680553a))


### Bug Fixes

* add autotitle anchor rule ([fef7c96](https://github.com/diplodoc-platform/yfmlint/commit/fef7c965c4bed0de2ecbf6bd1f0b8d649ffa2175))
* add rule for max inline svg size ([aea1e3a](https://github.com/diplodoc-platform/yfmlint/commit/aea1e3a97d4ae2a7fc8277d5c9eaa68ba2f4397d))
* Change level to loglevel ([419f512](https://github.com/diplodoc-platform/yfmlint/commit/419f512f34502daaaed9810e11e9d6ad6a0b5f15))
* configure ESLint to properly handle config files and build directory ([a015d67](https://github.com/diplodoc-platform/yfmlint/commit/a015d6757b2e8d26d0550224020562f181f8664d))
* error in lineNumber DOCSTOOLS-5294 ([6168924](https://github.com/diplodoc-platform/yfmlint/commit/61689247a8bdf560357f8bf49c5038c0820edeca))
* Fix deps ([329716c](https://github.com/diplodoc-platform/yfmlint/commit/329716ccf9061023971954c9947af84bcfe2b7b6))
* fix package config ([7a2e3ad](https://github.com/diplodoc-platform/yfmlint/commit/7a2e3ad66e176bdeeb981d4d86c3d1597d8add45))
* Fix readme and ysage ([69fedd8](https://github.com/diplodoc-platform/yfmlint/commit/69fedd8320a8c16112e3a24c9ea3d3adf1dbc77d))
* fix reason description in yfm003 ([d392818](https://github.com/diplodoc-platform/yfmlint/commit/d392818c17c2e84127e58363f8a7eb85864f544f))
* fix reason description in yfm003 ([a2e140a](https://github.com/diplodoc-platform/yfmlint/commit/a2e140a3ca8d75bf6435c773b637ce4bb9088fea))
* Fix types ([b186a11](https://github.com/diplodoc-platform/yfmlint/commit/b186a11fca760ed81acc948834e64aad537f48cb))
* fixed line number ([d29d30c](https://github.com/diplodoc-platform/yfmlint/commit/d29d30c301b806d7dbfae0c667a844b44fd8b705))
* fixed line number ([524fc1f](https://github.com/diplodoc-platform/yfmlint/commit/524fc1fef2190a48def947e49912b7489a77d5a8))
* Lot of architecture fixes ([9320f11](https://github.com/diplodoc-platform/yfmlint/commit/9320f113e2664f514a69eba07825f17ab4fdf1dc))
* properly configure ESLint to ignore build directory and config files ([2a6aac8](https://github.com/diplodoc-platform/yfmlint/commit/2a6aac83cb182f0cd180a5299f64e6d64b1b5525))
* remove console.log statement ([878ba7d](https://github.com/diplodoc-platform/yfmlint/commit/878ba7d53295725d132b24992f8ee2b7b01ea62e))
* update .eslintignore to properly exclude build directory ([7147d9b](https://github.com/diplodoc-platform/yfmlint/commit/7147d9bb64c87da5ef770534940b7441cbce4014))
* Update api and tests ([8dbeaf8](https://github.com/diplodoc-platform/yfmlint/commit/8dbeaf80a73f01362bee10781398cecec8ffad86))
* Update config.ts ([c97ff47](https://github.com/diplodoc-platform/yfmlint/commit/c97ff4746a4059221a89c8b97b786fc8187e6089))
* Update infra to v1.13.2 ([7418bb5](https://github.com/diplodoc-platform/yfmlint/commit/7418bb55cf730519d8eb2e53b49e2f0eaa8fef32))
* Update readme ([6ffc4ca](https://github.com/diplodoc-platform/yfmlint/commit/6ffc4cac8f364d9361f6c231845573d50005f093))
* update yfm003 error context ([c72879b](https://github.com/diplodoc-platform/yfmlint/commit/c72879bdf7329d2062f44816d2c85bf52d76a353))
* use correct token types in YFM009 rule ([124c600](https://github.com/diplodoc-platform/yfmlint/commit/124c600c3147a5121a00ff266c2cc55ffe64cd9c))
* Use unstable markdownlint with perf fix ([d514de6](https://github.com/diplodoc-platform/yfmlint/commit/d514de687507f066bb644e79797641d610b38058))
* warning in YFM003 ([165e0e3](https://github.com/diplodoc-platform/yfmlint/commit/165e0e3ca63adc1e4ddf73354457c95161767687))
* warning in YFM003 ([0ff43d6](https://github.com/diplodoc-platform/yfmlint/commit/0ff43d63b5a5374a79e58615a452f471606065ae))
* warning in YFM003 ([73a0682](https://github.com/diplodoc-platform/yfmlint/commit/73a06822cf615ac64a52a666b7b3c990e3c88e9d))
* warning in YFM003 ([5ef4da1](https://github.com/diplodoc-platform/yfmlint/commit/5ef4da1df6771043f913a7ffcea4be4255d756cc))
* yfm003 error -&gt; warn ([b8b280c](https://github.com/diplodoc-platform/yfmlint/commit/b8b280c7e4e2231dbd94a9cc86e8d81291c3182c))
* YFM010 error -&gt; warn ([6791b93](https://github.com/diplodoc-platform/yfmlint/commit/6791b93facef5d7118f8436f52eef143a4768bc8))

## [1.5.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.4.0...v1.5.0) (2026-03-23)


### Features

* Change yfm009 to error, add yfm018 ([3a1b63f](https://github.com/diplodoc-platform/yfmlint/commit/3a1b63f9f76bb59b8d3b73f9132821a5eb0bd1e0))

## [1.4.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.5...v1.4.0) (2026-03-05)


### Features

* **yfmlint:** use token source metadata for include chain in error context ([392c5b2](https://github.com/diplodoc-platform/yfmlint/commit/392c5b272bb14a76f3f7ba8e7a71a0ea2680553a))

## [1.3.5](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.4...v1.3.5) (2026-02-23)


### Bug Fixes

* error in lineNumber DOCSTOOLS-5294 ([6168924](https://github.com/diplodoc-platform/yfmlint/commit/61689247a8bdf560357f8bf49c5038c0820edeca))
* Update infra to v1.13.2 ([7418bb5](https://github.com/diplodoc-platform/yfmlint/commit/7418bb55cf730519d8eb2e53b49e2f0eaa8fef32))

## [1.3.4](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.3...v1.3.4) (2026-01-12)


### Bug Fixes

* configure ESLint to properly handle config files and build directory ([a015d67](https://github.com/diplodoc-platform/yfmlint/commit/a015d6757b2e8d26d0550224020562f181f8664d))
* Fix deps ([329716c](https://github.com/diplodoc-platform/yfmlint/commit/329716ccf9061023971954c9947af84bcfe2b7b6))
* properly configure ESLint to ignore build directory and config files ([2a6aac8](https://github.com/diplodoc-platform/yfmlint/commit/2a6aac83cb182f0cd180a5299f64e6d64b1b5525))
* remove console.log statement ([878ba7d](https://github.com/diplodoc-platform/yfmlint/commit/878ba7d53295725d132b24992f8ee2b7b01ea62e))
* update .eslintignore to properly exclude build directory ([7147d9b](https://github.com/diplodoc-platform/yfmlint/commit/7147d9bb64c87da5ef770534940b7441cbce4014))
* use correct token types in YFM009 rule ([124c600](https://github.com/diplodoc-platform/yfmlint/commit/124c600c3147a5121a00ff266c2cc55ffe64cd9c))

## [1.3.3](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.2...v1.3.3) (2025-12-04)


### Bug Fixes

* fix reason description in yfm003 ([a2e140a](https://github.com/diplodoc-platform/yfmlint/commit/a2e140a3ca8d75bf6435c773b637ce4bb9088fea))

## [1.3.2](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.1...v1.3.2) (2025-12-01)


### Bug Fixes

* fixed line number ([524fc1f](https://github.com/diplodoc-platform/yfmlint/commit/524fc1fef2190a48def947e49912b7489a77d5a8))

## [1.3.1](https://github.com/diplodoc-platform/yfmlint/compare/v1.3.0...v1.3.1) (2025-11-26)


### Bug Fixes

* warning in YFM003 ([0ff43d6](https://github.com/diplodoc-platform/yfmlint/commit/0ff43d63b5a5374a79e58615a452f471606065ae))
* warning in YFM003 ([73a0682](https://github.com/diplodoc-platform/yfmlint/commit/73a06822cf615ac64a52a666b7b3c990e3c88e9d))
* warning in YFM003 ([5ef4da1](https://github.com/diplodoc-platform/yfmlint/commit/5ef4da1df6771043f913a7ffcea4be4255d756cc))

## [1.3.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.9...v1.3.0) (2025-11-25)


### Features

* Expose getLogLevel helper ([0b0c4c3](https://github.com/diplodoc-platform/yfmlint/commit/0b0c4c30b7ff842b4125410519f4811c1101d83a))
* Expose normalizeConfig util ([31f0746](https://github.com/diplodoc-platform/yfmlint/commit/31f0746086859bf099a61326e69d48c8c17a43d1))


### Bug Fixes

* add autotitle anchor rule ([fef7c96](https://github.com/diplodoc-platform/yfmlint/commit/fef7c965c4bed0de2ecbf6bd1f0b8d649ffa2175))
* add rule for max inline svg size ([aea1e3a](https://github.com/diplodoc-platform/yfmlint/commit/aea1e3a97d4ae2a7fc8277d5c9eaa68ba2f4397d))
* Change level to loglevel ([419f512](https://github.com/diplodoc-platform/yfmlint/commit/419f512f34502daaaed9810e11e9d6ad6a0b5f15))
* fix package config ([7a2e3ad](https://github.com/diplodoc-platform/yfmlint/commit/7a2e3ad66e176bdeeb981d4d86c3d1597d8add45))
* Fix readme and ysage ([69fedd8](https://github.com/diplodoc-platform/yfmlint/commit/69fedd8320a8c16112e3a24c9ea3d3adf1dbc77d))
* Fix types ([b186a11](https://github.com/diplodoc-platform/yfmlint/commit/b186a11fca760ed81acc948834e64aad537f48cb))
* Lot of architecture fixes ([9320f11](https://github.com/diplodoc-platform/yfmlint/commit/9320f113e2664f514a69eba07825f17ab4fdf1dc))
* Update api and tests ([8dbeaf8](https://github.com/diplodoc-platform/yfmlint/commit/8dbeaf80a73f01362bee10781398cecec8ffad86))
* Update config.ts ([c97ff47](https://github.com/diplodoc-platform/yfmlint/commit/c97ff4746a4059221a89c8b97b786fc8187e6089))
* Update readme ([6ffc4ca](https://github.com/diplodoc-platform/yfmlint/commit/6ffc4cac8f364d9361f6c231845573d50005f093))
* update yfm003 error context ([c72879b](https://github.com/diplodoc-platform/yfmlint/commit/c72879bdf7329d2062f44816d2c85bf52d76a353))
* Use unstable markdownlint with perf fix ([d514de6](https://github.com/diplodoc-platform/yfmlint/commit/d514de687507f066bb644e79797641d610b38058))
* yfm003 error -&gt; warn ([b8b280c](https://github.com/diplodoc-platform/yfmlint/commit/b8b280c7e4e2231dbd94a9cc86e8d81291c3182c))
* YFM010 error -&gt; warn ([6791b93](https://github.com/diplodoc-platform/yfmlint/commit/6791b93facef5d7118f8436f52eef143a4768bc8))

## [1.2.9](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.8...v1.2.9) (2025-11-25)


### Bug Fixes

* add rule for max inline svg size ([aea1e3a](https://github.com/diplodoc-platform/yfmlint/commit/aea1e3a97d4ae2a7fc8277d5c9eaa68ba2f4397d))
* fix package config ([7a2e3ad](https://github.com/diplodoc-platform/yfmlint/commit/7a2e3ad66e176bdeeb981d4d86c3d1597d8add45))

## [1.2.9](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.8...v1.2.9) (2025-11-25)


### Bug Fixes

* add rule for max inline svg size ([aea1e3a](https://github.com/diplodoc-platform/yfmlint/commit/aea1e3a97d4ae2a7fc8277d5c9eaa68ba2f4397d))

## [1.2.8](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.7...v1.2.8) (2025-08-22)


### Bug Fixes

* YFM010 error -&gt; warn ([6791b93](https://github.com/diplodoc-platform/yfmlint/commit/6791b93facef5d7118f8436f52eef143a4768bc8))

## [1.2.7](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.6...v1.2.7) (2025-08-13)


### Bug Fixes

* build ([8407bba](https://github.com/diplodoc-platform/yfmlint/commit/8407bba2d43201d03dbadedfd1ed0c842e88f440))

## [1.2.6](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.5...v1.2.6) (2025-06-20)


### Bug Fixes

* add autotitle anchor rule ([fef7c96](https://github.com/diplodoc-platform/yfmlint/commit/fef7c965c4bed0de2ecbf6bd1f0b8d649ffa2175))

## [1.2.5](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.4...v1.2.5) (2025-05-26)


### Bug Fixes

* Update config.ts ([c97ff47](https://github.com/diplodoc-platform/yfmlint/commit/c97ff4746a4059221a89c8b97b786fc8187e6089))
* Update readme ([6ffc4ca](https://github.com/diplodoc-platform/yfmlint/commit/6ffc4cac8f364d9361f6c231845573d50005f093))

## [1.2.4](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.3...v1.2.4) (2025-05-22)


### Bug Fixes

* update yfm003 error context ([c72879b](https://github.com/diplodoc-platform/yfmlint/commit/c72879bdf7329d2062f44816d2c85bf52d76a353))

## [1.2.3](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.2...v1.2.3) (2025-05-21)


### Bug Fixes

* yfm003 error -&gt; warn ([b8b280c](https://github.com/diplodoc-platform/yfmlint/commit/b8b280c7e4e2231dbd94a9cc86e8d81291c3182c))

## [1.2.2](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.1...v1.2.2) (2025-04-14)


### Bug Fixes

* Use unstable markdownlint with perf fix ([d514de6](https://github.com/diplodoc-platform/yfmlint/commit/d514de687507f066bb644e79797641d610b38058))

## [1.2.1](https://github.com/diplodoc-platform/yfmlint/compare/v1.2.0...v1.2.1) (2025-03-16)


### Bug Fixes

* Change level to loglevel ([419f512](https://github.com/diplodoc-platform/yfmlint/commit/419f512f34502daaaed9810e11e9d6ad6a0b5f15))

## [1.2.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.1.0...v1.2.0) (2025-03-13)


### Features

* Expose getLogLevel helper ([0b0c4c3](https://github.com/diplodoc-platform/yfmlint/commit/0b0c4c30b7ff842b4125410519f4811c1101d83a))

## [1.1.0](https://github.com/diplodoc-platform/yfmlint/compare/v1.0.0...v1.1.0) (2025-03-11)


### Features

* Expose normalizeConfig util ([31f0746](https://github.com/diplodoc-platform/yfmlint/commit/31f0746086859bf099a61326e69d48c8c17a43d1))

## 1.0.0 (2025-03-11)


### Bug Fixes

* Fix readme and ysage ([69fedd8](https://github.com/diplodoc-platform/yfmlint/commit/69fedd8320a8c16112e3a24c9ea3d3adf1dbc77d))
* Fix types ([b186a11](https://github.com/diplodoc-platform/yfmlint/commit/b186a11fca760ed81acc948834e64aad537f48cb))
* Lot of architecture fixes ([9320f11](https://github.com/diplodoc-platform/yfmlint/commit/9320f113e2664f514a69eba07825f17ab4fdf1dc))
* Update api and tests ([8dbeaf8](https://github.com/diplodoc-platform/yfmlint/commit/8dbeaf80a73f01362bee10781398cecec8ffad86))
