# Breaking changes: 5 -> main

Compared: `5` (41b109b) -> `main` (15d8f88), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 (^6.3.10) and the `main` branch of `sunnysideup/download`. No PHP API, database, template or config changes were found in this repository.

## Breaking changes

### Composer

- `silverstripe/framework` constraint raised from `^5.0` to `^6.3.10`. Sites still on Silverstripe 5 cannot install this branch. Upgrade the project to Silverstripe 6 first.
- `sunnysideup/download` constraint changed from `5.x-dev` to `dev-main`. The project must be able to install this dev branch (check `minimum-stability` / stability flags). It may also bring in its own breaking changes.
- `silverleague/ideannotator` removed from `require-dev`. Projects that relied on it being installed through this module must require it directly.
