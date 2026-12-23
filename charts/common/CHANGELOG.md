# Changelog

## [3.1.0](https://github.com/dave-inc/charts/compare/common-3.0.0...common-3.1.0) (2026-12-23)


### Features

* **SET-3710:** add nativeSidecar option to cloudsql proxy ([#312](https://github.com/dave-inc/charts/issues/312)) ([8b299e8](https://github.com/dave-inc/charts/commit/8b299e8aa52483deeb2c58ee7bccf812d84dff98))

## [3.0.0](https://github.com/dave-inc/charts/compare/common-2.1.0...common-3.0.0) (2026-12-17)


### ⚠ BREAKING CHANGES

* **common:** strict json schema validations ([#380](https://github.com/dave-inc/charts/issues/380))

### Features

* **common:** strict json schema validations ([#380](https://github.com/dave-inc/charts/issues/380)) ([eba744b](https://github.com/dave-inc/charts/commit/eba744be7d8b1bc05d29cf4b6e68db291c04fca1))

## [2.1.0](https://github.com/dave-inc/charts/compare/common-2.0.0...common-2.1.0) (2026-12-01)


### Features

* **common:** kedaScaling.cooldownPeriod [SRE-8020] ([#374](https://github.com/dave-inc/charts/issues/374)) ([e4269f2](https://github.com/dave-inc/charts/commit/e4269f26018fe2d09c2cbbe54cefb6adffeb1668))

## [2.0.0](https://github.com/dave-inc/charts/compare/common-1.5.1...common-2.0.0) (2026-11-24)


### ⚠ BREAKING CHANGES

* **common:** replace base annotations on service.copies items instead of merging ([#372](https://github.com/dave-inc/charts/issues/372))

### Bug Fixes

* **common:** replace base annotations on service.copies items instead of merging ([#372](https://github.com/dave-inc/charts/issues/372)) ([83bce88](https://github.com/dave-inc/charts/commit/83bce88b41425586189769a4f46f86752abf804c))

## [1.5.1](https://github.com/dave-inc/charts/compare/common-1.5.0...common-1.5.1) (2026-11-24)


### Bug Fixes

* **common:** keep Services correct when mixed with other common versions [SRE-7970] ([#370](https://github.com/dave-inc/charts/issues/370)) ([e96bc9b](https://github.com/dave-inc/charts/commit/e96bc9bdf6e53790b455839c24db6cd86105b248))

## [1.5.0](https://github.com/dave-inc/charts/compare/common-1.4.0...common-1.5.0) (2026-11-23)


### Features

* **common:** per-copy canary override for service.copies [SRE-7968] ([#368](https://github.com/dave-inc/charts/issues/368)) ([f04a1ea](https://github.com/dave-inc/charts/commit/f04a1ea1f78ca4541ce195250fa287a367203cd6))

## [1.4.0](https://github.com/dave-inc/charts/compare/common-1.3.0...common-1.4.0) (2026-11-18)


### Features

* **common:** default service copy suffix to ca0 ([#363](https://github.com/dave-inc/charts/issues/363)) ([bb6a1c1](https://github.com/dave-inc/charts/commit/bb6a1c1c161c4e75d8bb19444c75d67d10e4ee7f))

## [1.3.0](https://github.com/dave-inc/charts/compare/common-1.2.0...common-1.3.0) (2026-10-26)


### Features

* **common:** implement `service.copies` ([#350](https://github.com/dave-inc/charts/issues/350)) ([d12fb07](https://github.com/dave-inc/charts/commit/d12fb079da55b940e8a1a3b55f9493d6ce93e4e0))

## [1.2.0](https://github.com/dave-inc/charts/compare/common-1.1.0...common-1.2.0) (2026-10-22)


### Features

* **common:** add optional service.appProtocol [SRE-7620] ([#351](https://github.com/dave-inc/charts/issues/351)) ([e5626b2](https://github.com/dave-inc/charts/commit/e5626b295fb0aee9c9eb68faf669de496d8582cf))

## [1.1.0](https://github.com/dave-inc/charts/compare/common-1.0.0...common-1.1.0) (2026-09-29)


### Features

* **common:** make KEDA ScaledObject sync-wave opt-in [SRE-7633] ([#345](https://github.com/dave-inc/charts/issues/345)) ([a764594](https://github.com/dave-inc/charts/commit/a76459458d2a0db4694def5373bf0daf79f34065))

## [1.0.0](https://github.com/dave-inc/charts/compare/common-0.13.0...common-1.0.0) (2026-09-22)


### ⚠ BREAKING CHANGES

* cut a SemVer major for every chart [SRE-7326] ([#343](https://github.com/dave-inc/charts/issues/343))

### Features

* cut a SemVer major for every chart [SRE-7326] ([#343](https://github.com/dave-inc/charts/issues/343)) ([80d483a](https://github.com/dave-inc/charts/commit/80d483ad149220af9b11d867f050ef035775c820))

## [0.13.0](https://github.com/dave-inc/charts/compare/common-0.12.3...common-0.13.0) (2026-09-21)


### Features

* **common:** publish 0.13.0 to Artifact Registry [SRE-7519] ([#341](https://github.com/dave-inc/charts/issues/341)) ([e603e37](https://github.com/dave-inc/charts/commit/e603e37b2e338d46d05c69e2291afd4c7d6d0a61))
