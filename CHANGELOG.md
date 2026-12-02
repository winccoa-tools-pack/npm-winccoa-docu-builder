# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.4] - 2026-12-02

### Fixed

- resolve katex and js-yaml security alerts in dev dependencies (#62)

### Changed

- deps-dev(deps-dev): bump @types/node (#68)
- bump @winccoa-tools-pack/npm-winccoa-register-project (#67)
- bump @winccoa-tools-pack/npm-winccoa-core (#66)
- deps-dev(deps-dev): bump typescript-eslint from 8.73.0 to 8.74.0 (#65)
- replace the old Pre-Release (Develop) workflow with the Pre-Release (Alpha) variant (#57)
- deps-dev(deps-dev): bump markdownlint-cli from 0.50.0 to 0.50.1 (#61)

## [0.2.3] - 2026-11-26

### Fixed

- resolve katex and js-yaml security alerts in dev dependencies (#62)

### Changed

- replace the old Pre-Release (Develop) workflow with the Pre-Release (Alpha) variant (#57)
- deps-dev(deps-dev): bump markdownlint-cli from 0.50.0 to 0.50.1 (#61)

## [0.2.2] - 2026-09-17

### Added

- Use more common wordings (#11)
- support multi-path external projectDocu merge
- initial worker + DocuBuilder documentation builder (#5)

### Changed

- upmerge main into release/v0.2.2 (#9)
- apply prettier formatting

## [0.2.1] - 2026-09-17

### Fixed

- Restore `--project-docu` CLI support in the published package and merge
  external `projectDocu` sources into the worker project before docs builds

## [0.2.0] - 2026-09-17

### Added

- Repeatable `--project-docu <path>` CLI option and `DocuBuildOptions.projectDocuPaths`
- Merge external projectDocu directories into `{worker}/data/projectDocu` before build (org theme + project overrides)
- `advanced_doxygenConfig.txt` fragments are concatenated in path order; other top-level files use last-wins overwrite
- Public helpers: `mergeProjectDocuSources`, `normalizeProjectDocuPaths`, `listProjectDocuFiles`, `substituteDoxygenVersionInFile`

## [0.1.0] - 2026-09-16

### Added

- Initial package: worker + DocuBuilder model for WinCC OA help generation
- CLI `winccoa-docu-builder` with `build` and `register` commands
- Bundled non-runnable sub-project `winccoa/DocuBuilder/scripts/buildHelp.ctl`
- Durable materialize path for CI/Docker (`GITHUB_WORKSPACE/.artifacts/DocuBuilder`)
- Registration helpers `scripts/register-docubuilder-projects.{sh,ps1}`
- Optional `%WINCCOA_VERSION%` substitution in worker advanced doxygen config

---

<center>Made with ❤️ for and by the WinCC OA community</center>
