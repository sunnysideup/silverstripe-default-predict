# Changelog

## [Unreleased] — from 6840d87 to 9cd5176 (2026-11-29)

### Changed
- The module has been upgraded for Silverstripe 5. The default prediction extension is now a standard `Extension` rather than a `DataExtension`. It adds no database fields of its own, so this matches how it is used.
- Class-specific predictions are now merged with the base predictions using the `+=` operator. The result is the same as before.
- Small internal tidy-ups: a closure was replaced with an arrow function, and spacing was adjusted. Behaviour is unchanged.
- Dependencies for the `sunnysideup` packages were aligned with Silverstripe 5 (see commit log). The `composer.json` diff only shows a file permission change, from executable to non-executable.

### Fixed
- The "fields that must be equal" check now uses `in_array` to see whether a field is in the list of field names. The old `isset` test on the array keys did not match the field names correctly. As a result, the "must be equal" filter was probably not applied, so predictions could be based on records that should have been excluded. Predictions should now be more accurate.

### ⚠️ Review carefully
- The extension's base class changed, so any code that relies on it being a `DataExtension` (for example, `updateCMSFields` or database-related hooks) should be checked.
- The fix to the "must be equal" check changes which records feed the predictions. Default values pre-filled in the CMS may differ from before for classes that use this setting.
- The upgrade targets Silverstripe 5. The project must be on Silverstripe 5 before deploying.
- No composer dependency delta file was attached, so I could not summarise version changes. Check the lock file separately.

---
To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
