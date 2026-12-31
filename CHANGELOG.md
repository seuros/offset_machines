# Changelog

## [0.5.2](https://github.com/seuros/offset_machines/compare/offset_machines/v0.5.1...offset_machines/v0.5.2) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([3913867](https://github.com/seuros/offset_machines/commit/39138678db9f64ab4c746ff8eb2b6f6d2123a895))

## [0.5.1](https://github.com/seuros/offset_machines/compare/offset_machines/v0.5.0...offset_machines/v0.5.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([2c922c7](https://github.com/seuros/offset_machines/commit/2c922c777837a19e8d10535d473616c7b95217b7))

## [0.5.0](https://github.com/seuros/offset_machines/compare/offset_machines/v0.4.2...offset_machines/v0.5.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* seal Tracker, add Tracker.assigned and word-skipping gaps

### Features

* seal Tracker, add Tracker.assigned and word-skipping gaps ([e1e46e8](https://github.com/seuros/offset_machines/commit/e1e46e845103b9b356fa480938dd49df29056ce4))

## [0.4.2](https://github.com/seuros/offset_machines/compare/offset_machines/v0.4.1...offset_machines/v0.4.2) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([2eb009b](https://github.com/seuros/offset_machines/commit/2eb009bca4484ce5c18051152640f02c8c75ab2b))

## [0.4.1](https://github.com/seuros/offset_machines/compare/offset_machines/v0.4.0...offset_machines/v0.4.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 ([444c58e](https://github.com/seuros/offset_machines/commit/444c58e13ba7858a1a08c50ff9ff07690ac0136e))

## [0.4.0](https://github.com/seuros/offset_machines/compare/offset_machines/v0.3.0...offset_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* build the binding on matryona-machines 0.2; optional marks, compiler-checked symbols; ship no test files

### Features

* build the binding on matryona-machines 0.2; optional marks, compiler-checked symbols; ship no test files ([57a0356](https://github.com/seuros/offset_machines/commit/57a03561720799184005b4ff9b9debe857f80fb7))

## [0.3.0](https://github.com/seuros/offset_machines/compare/offset_machines/v0.2.0...offset_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* validate Status through the core, seal it, and consolidate tracker internals

### Features

* validate Status through the core, seal it, and consolidate tracker internals ([3cc7dd3](https://github.com/seuros/offset_machines/commit/3cc7dd3e160c178f1d368464b1dd4029a60be7bd))

## [0.2.0](https://github.com/seuros/offset_machines/compare/offset_machines/v0.1.1...offset_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. Ruby ack answers :recorded; reassign answers :exhausted instead of nil.

### Features

* report refusals through Result&lt;_, Refusal&gt;, keep duplicate acks and commits honoured, add is_acked ([d1ac915](https://github.com/seuros/offset_machines/commit/d1ac9152bfc994abcc5f6bab20220a3961b5043b))

## [0.1.1](https://github.com/seuros/offset_machines/compare/offset_machines-v0.1.0...offset_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([e061fd5](https://github.com/seuros/offset_machines/commit/e061fd59c8326783c70701e249d48f55805996e8))
