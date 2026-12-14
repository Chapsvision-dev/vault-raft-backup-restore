# Changelog

All notable changes to this project will be documented in this file. See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [1.0.4](https://github.com/Chapsvision-dev/vault-raft-backup-restore/compare/v1.0.3...v1.0.4) (2026-12-14)

### Dependencies

* **deps:** update indirect Go modules ([c083d70](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/c083d7016be829e0b78963b692f5d08650075656))

## [1.0.3](https://github.com/Chapsvision-dev/vault-raft-backup-restore/compare/v1.0.2...v1.0.3) (2026-12-14)

### Bug Fixes

* **deps:** bump github.com/klauspost/compress to v1.20.5 ([bce42d1](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/bce42d10112a6092dff4c75ff8a2d5e268f8aec2))

## [1.0.2](https://github.com/Chapsvision-dev/vault-raft-backup-restore/compare/v1.0.1...v1.0.2) (2026-12-14)

### Bug Fixes

* **deps:** bump golang.org/x/net to v0.65.0 ([a1145e1](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/a1145e18171b32353e35c4d18f8c8e6749315b7a))
* **release:** let chore(deps) commits trigger a patch release ([c2ea01b](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/c2ea01bf81f72403da2caf87e8c0160409ca7760))

### Dependencies

* **deps:** Update Azure SDK ([4403ecc](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/4403eccf9cf6519db76b4623b6c4c07a6e15d8d7))
* **deps:** Update dependency golang to v1.27.5 ([e43a8a7](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/e43a8a74e5983206baa50ce2818110b9c9da5afa))
* **deps:** Update Docker images ([70c348b](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/70c348bf7795dcfb40571b48de06b9a0cac230ec))
* **deps:** Update GitHub Actions ([10a87ba](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/10a87ba2c03562f8a0a79be5ca5b679a11427fc7))
* **deps:** Update module github.com/rs/zerolog to v1.35.1 ([9a898e1](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/9a898e1b9e8b9075ba13e9f8c003d22ec0fab1ec))

## [1.0.1](https://github.com/Chapsvision-dev/vault-raft-backup-restore/compare/v1.0.0...v1.0.1) (2025-12-23)

### Bug Fixes

* trigger release for dependency security updates ([b9cf355](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/b9cf355fbb7ce40a8f1b854658411a37fee967e7))

### Documentation

* add comprehensive deployment examples ([29a64bc](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/29a64bc7e80916a77949940d0f256752996ffa25))
* update main README with deployment examples section ([1abfc66](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/1abfc665b530a4c8001c1ccf9ddca909654292f5))

### Dependencies

* add Renovate config and Docker Hub documentation ([ae30c3a](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/ae30c3a565599ef00c1521b79f294de48a82f3de))
* configure semantic-release to create patch releases for dependency updates ([6d280ad](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/6d280ad90a9ca03de4328105f689c63617ab2556))
* **deps:** update Go dependencies to fix security vulnerabilities ([f3dbce6](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/f3dbce63eeed8b2e69ad772dbe4b11d42b708d9b))
* expand Renovate security coverage for critical dependencies ([f52012c](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/f52012c8ed0f135c5b588578fb78b2d87aa3178a))

## 1.0.0 (2025-12-23)

### ⚠ BREAKING CHANGES

* establishes first versioned release with semver workflow

### Features

* add automated semver release system with Docker Hub multi-arch builds ([992fb2e](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/992fb2e02a82a1ab58acf98d3915d17cc0fddea6))
* initial release of vault-raft-backup-restore ([b558f6c](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/b558f6c4a1264cd934018812ae808e10e9ae223d))

### Bug Fixes

* prevent releases from being created as drafts ([6c3613f](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/6c3613fa8c5d7b0f45f062357202c6a94bc2aa86))

### Code Refactoring

* **azure:** reduce Backup() cyclomatic complexity from 17 to 8 ([3c4f9b5](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/3c4f9b5355e2a2f5981086dbcc99287076dbf97e))
* **config:** reduce Load() cyclomatic complexity from 30 to 11 ([e467a3a](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/e467a3ade3c0a34bf0b19b2a7f3f4f1147aebfc8))
* **vault:** reduce snapshot functions cyclomatic complexity ([ca9a95e](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/ca9a95ec88130188f7368e7f21aa8c5b44bcb651))

### Documentation

* add asdf setup instructions for Go version management ([2042541](https://github.com/Chapsvision-dev/vault-raft-backup-restore/commit/204254119b59e63cf64b38372770c038bae25df2))
