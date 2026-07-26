# Public EFI sanitization

This repository contains only the active `EFI/BOOT` and `EFI/OC` trees.

## Excluded

- Every `Backup-*` or similarly named backup directory
- `EFI/OC/oldConfig.plist`
- `.DS_Store` and AppleDouble `._*` metadata
- Log, temporary, `.bak`, `.backup`, and editor backup files
- Local source trees, build directories, crash logs, browser profiles, and test output

## Cleared from `EFI/OC/config.plist`

The following fields are present with the original OpenCore data types but empty values:

- `PlatformInfo.Generic.SystemSerialNumber` (`string`)
- `PlatformInfo.Generic.MLB` (`string`)
- `PlatformInfo.Generic.SystemUUID` (`string`)
- `PlatformInfo.Generic.ROM` (`data`)

OpenCore password hash/salt are empty and `ApECID` is zero. The public
configuration intentionally retains non-unique settings required for booting,
including `SystemProductName`, ACPI entries, device properties, kernel patches,
and Kext paths.

Before publishing, the final tracked tree was checked for backup filenames,
common secret/token patterns, local usernames and paths, serial/UUID-like
values, IP addresses, email addresses, and unexpected large files. Binary EFI
drivers and Kext executables were treated as upstream/runtime artifacts; their
property lists and the OpenCore configuration were validated separately.

The sanitization and audit were completed with assistance from OpenAI Codex.
