# Changelog

## [0.2.6](https://github.com/meysam81/terraform-modules/compare/v0.2.5...v0.2.6) (2026-12-24)


### Bug Fixes

* **ci:** make kubescape's SARIF readable before uploading it ([#40](https://github.com/meysam81/terraform-modules/issues/40)) ([0d3915b](https://github.com/meysam81/terraform-modules/commit/0d3915b6418affc07abd04576d12c9a1db4f2d2a))


### Build & Dependencies

* **deps:** update actions/checkout action to v7 ([#35](https://github.com/meysam81/terraform-modules/issues/35)) ([0521640](https://github.com/meysam81/terraform-modules/commit/0521640589b22bd117bc574d1a5e10b71330e7d5))
* **deps:** update actions/configure-pages action to v6 ([#32](https://github.com/meysam81/terraform-modules/issues/32)) ([362efb8](https://github.com/meysam81/terraform-modules/commit/362efb8e198cfa5cdec3975045794596145d1396))
* **deps:** update actions/setup-python action to v7 ([#36](https://github.com/meysam81/terraform-modules/issues/36)) ([5ea1de6](https://github.com/meysam81/terraform-modules/commit/5ea1de649fd4e63c66a2c49c20be0cc0119a4db8))
* **deps:** update actions/upload-artifact action to v6 ([#45](https://github.com/meysam81/terraform-modules/issues/45)) ([f94fd29](https://github.com/meysam81/terraform-modules/commit/f94fd29f6f17063ce3abd6f9f696cd3019d9bc42))
* **deps:** update opentofu/setup-opentofu action to v2 ([#31](https://github.com/meysam81/terraform-modules/issues/31)) ([5a2348d](https://github.com/meysam81/terraform-modules/commit/5a2348dd5006db402dee489044f3506daf5f3c4d))
* **deps:** update pre-commit hooks ([#43](https://github.com/meysam81/terraform-modules/issues/43)) ([fd694e7](https://github.com/meysam81/terraform-modules/commit/fd694e70d9ea73edff8d1b7da8bc17ffd0b22d46))


### CI

* renovate on the shared preset, release with release-please instead of semantic-release ([#38](https://github.com/meysam81/terraform-modules/issues/38)) ([1d15b92](https://github.com/meysam81/terraform-modules/commit/1d15b920da5f0cd89f9046fe957c3fd9e9c2d08c))


### Documentation

* rewrite the README top, list the modules, add SECURITY.md ([#41](https://github.com/meysam81/terraform-modules/issues/41)) ([f1dee9c](https://github.com/meysam81/terraform-modules/commit/f1dee9ce8d8db1e59979e94dc645f4c35f9a064a))

## [0.2.2](https://github.com/meysam81/terraform-modules/compare/v0.2.1...v0.2.2) (2024-12-17)


### Bug Fixes

* **gh-webhook:** use coalesce for detecting nulls ([1799f56](https://github.com/meysam81/terraform-modules/commit/1799f56cb571f2447945f940253cb96442ac931c))

## [0.2.1](https://github.com/meysam81/terraform-modules/compare/v0.2.0...v0.2.1) (2024-12-17)


### Miscellaneous Chores

* **gh-webhook:** allow overriding the secret phrase ([fe4b685](https://github.com/meysam81/terraform-modules/commit/fe4b685fb62dc38bab788bf75ef5432b5fa5074f))

## [0.2.0](https://github.com/meysam81/terraform-modules/compare/v0.1.7...v0.2.0) (2024-12-07)


### Features

* add gh repo webhook stack ([de914e1](https://github.com/meysam81/terraform-modules/commit/de914e1d05db7d600bf04b5ae94556ce321e45f9))

## [0.1.7](https://github.com/meysam81/terraform-modules/compare/v0.1.6...v0.1.7) (2024-12-05)


### Bug Fixes

* **docs:** specify site-url in mkdocs config ([567247a](https://github.com/meysam81/terraform-modules/commit/567247a3b82562edc0dd735a28e7247f39156d0b))

## [0.1.6](https://github.com/meysam81/terraform-modules/compare/v0.1.5...v0.1.6) (2024-12-05)


### Bug Fixes

* **CI:** deploy static dir to Pages ([2e66347](https://github.com/meysam81/terraform-modules/commit/2e6634798dc32bbbd4627df52863f0954e7565a2))

## [0.1.5](https://github.com/meysam81/terraform-modules/compare/v0.1.4...v0.1.5) (2024-12-05)


### Bug Fixes

* **CI:** switch gear and deploy to pages using GH action ([4aba221](https://github.com/meysam81/terraform-modules/commit/4aba221788da1bdc0fc7d2aeeeddca48b78d757d))

## [0.1.4](https://github.com/meysam81/terraform-modules/compare/v0.1.3...v0.1.4) (2024-12-05)


### Bug Fixes

* **CI:** grant write permission to mike deploy ([cb734f5](https://github.com/meysam81/terraform-modules/commit/cb734f55fe2aa8bf3e90ccad2bb281abfdf89399))

## [0.1.3](https://github.com/meysam81/terraform-modules/compare/v0.1.2...v0.1.3) (2024-12-05)


### Bug Fixes

* **CI:** remove glightbox from plugins ([4652349](https://github.com/meysam81/terraform-modules/commit/4652349af6014664a7d761c1147a73c7cbcd3a5a))

## [0.1.2](https://github.com/meysam81/terraform-modules/compare/v0.1.1...v0.1.2) (2024-12-05)


### Bug Fixes

* **CI:** remoe deprecated mike flag ([79dd28c](https://github.com/meysam81/terraform-modules/commit/79dd28ca105a46f4c43f74fe4cbe7e03e5adc539))

## [0.1.1](https://github.com/meysam81/terraform-modules/compare/v0.1.0...v0.1.1) (2024-12-05)


### Bug Fixes

* **CI:** pin setup-python to v5 ([23ad290](https://github.com/meysam81/terraform-modules/commit/23ad29082fe798ebafb6cee6d3ef1b24109dce29))

## 0.1.0 (2024-12-05)


### Features

* add k8s-oidc-pages-repo TF module ([182011d](https://github.com/meysam81/terraform-modules/commit/182011d3b6006d6541a6308d6253a7077b492d3e))


### Bug Fixes

* **CI:** check for TF doc command first ([ff1ade6](https://github.com/meysam81/terraform-modules/commit/ff1ade635932e2e275e687bea6499cb51342e984))
* **CI:** upload artifact with non-conflicting names ([28ddac5](https://github.com/meysam81/terraform-modules/commit/28ddac50ba9f0e9009d0bebb2c6b08a7054440bc))
