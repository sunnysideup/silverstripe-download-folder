# Upgrade to Silverstripe CMS 6

This module's upgrade consists of dependency changes only. No PHP, template, or YAML config files were modified.

## Requirements

### ⚠️ BREAKING CHANGE: Silverstripe 6 required
- `silverstripe/framework` changes from `^5.0` to `^6.0`. The module no longer installs on Silverstripe 5.

### ⚠️ BREAKING CHANGE: `sunnysideup/download` dependency
- Change from `5.x-dev` to `dev-main`. Update any project-level constraints or aliases that pinned `5.x-dev`.

**🚨 CRITICAL REVIEW REQUIRED: `sunnysideup/download` is only constrained to `dev-main`. Confirm that this branch supports Silverstripe 6 and that a tagged release exists. Until then, installs depend on an unstable branch (and on `minimum-stability: dev`).**

### Dev dependencies

**🚨 CRITICAL REVIEW REQUIRED: `silverleague/ideannotator: *` is unchanged. Confirm that a Silverstripe 6-compatible version resolves in your project.**

## Configuration

**🚨 CRITICAL REVIEW REQUIRED: `_config/*.yml` uses `After: '#assetsflysystem'`. This was not changed. Verify that this config name still exists in the Silverstripe 6 assets module. If it does not, the ordering is silently ignored or the config is not applied as expected.**

## Code

- No changes were made to `src/`. **🚨 CRITICAL REVIEW REQUIRED: This upgrade has not been checked against Silverstripe 6 API removals (e.g. deprecated `File`/asset APIs, extension signatures). Review the code and run the test suite yourself.** The automated final review (`docs/en/FINAL_REVIEW.md`) reported no SS5-only code, but it is not a substitute for testing.

## Housekeeping

- `composer.json` was re-indented from 2 to 4 spaces (no functional change).
- `.agents/` is added to `.gitignore`.
- `docs/en/FINAL_REVIEW.md` is added, listing the open follow-ups above.
