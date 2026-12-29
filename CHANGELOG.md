# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.2.0] - 2026-12-29

### Added
- Orphan *Programs and Features* entries (products Windows Installer no longer knows) are saved in the backup and removed, instead of blocking the cleanup at every run.
- Detection of Java 5 (`J2SE ...`).
- Time limit for the winget step.

### Changed
- Exit code for "completed with warnings" is now `10`. `1` is what PowerShell returns when it cannot run the script at all, and the two cases could not be told apart.
- `JAVA_HOME` and the Java `PATH` entries are kept if a product failed to uninstall, because Java is still there.
- winget problems are no longer counted as warnings: the next step checks and uninstalls whatever is left.
- The log no longer contains the computer and user name.

### Fixed
- A damaged registry entry of any other program hid every Java product: the script deleted the Java folders and reported success without uninstalling anything.
- `JavaSoft\Prefs`, where other Java programs save their settings, was deleted.
- Pressing Ctrl+C at the menu and then answering `N` started the removal.
- Nothing happened after the administrator prompt when the folder name contained characters such as `&` or `(1)`; scripts on a network drive now get a clear message.
- winget refused to uninstall a package installed in more than one version, and tried to uninstall a non-existent `AdoptOpenJDK` package.
- A `JAVA_HOME` pointing to a non-Java folder could remove unrelated `PATH` entries, including those of Windows.
- From the 32-bit PowerShell the script reported success without seeing 64-bit Java: it now stops with an error.
- A relative `-OutputDir` could put the log and the backup in two different folders.
- The unit tests could pass even if a function was missing.

## [1.1.0] - 2026-09-29

### Added
- Dry run mode: shows everything that would be removed and changes nothing.
- Backup of the environment variables and of the Java registry keys (`.reg` files) before any change.
- Support for Amazon Corretto, BellSoft Liberica and Microsoft Build of OpenJDK.
- Removal of `JDK_HOME`, `JRE_HOME` and of the `HKCU\Software\JavaSoft` key.
- Exit codes: `0` success, `1` completed with warnings, `2` fatal error.
- Unit tests and a GitHub Actions workflow (PSScriptAnalyzer, tests, dry run).

### Changed
- The confirmation prompt is now `[Y]` uninstall, `[D]` dry run, `[N]` cancel.
- The removal logic and the log now live in `uninstall-java.ps1`; `uninstall-java.bat` only handles elevation and confirmation.
- winget packages are uninstalled by exact ID.
- Programs and Features entries are matched with stricter patterns, and uninstallers time out after 10 minutes.
- Folders and registry keys are no longer deleted if a product failed to uninstall.
- The README documents exactly what is removed; the banner was redrawn.

### Fixed
- `ProgramData\Oracle` was deleted entirely instead of `ProgramData\Oracle\Java`.
- `PATH` entries of Temurin, Zulu, Corretto and Microsoft OpenJDK were not removed, while unrelated entries containing "Java" were.
- `PATH` was rewritten as plain `REG_SZ`, expanding its `%VARIABLES%`; the original value type is now preserved.
- winget removed nothing when several Java versions were installed.
- Non-MSI uninstallers could hang the script indefinitely.
- Elevation failed with apostrophes in the path and gave no feedback when denied.
- The scripts could be downloaded with LF line endings, which can break `.bat` labels.

## [1.0.0] - 2026-07-16

Initial release.

[1.2.0]: https://github.com/lorenzocaputodev/java-uninstaller/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/lorenzocaputodev/java-uninstaller/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/lorenzocaputodev/java-uninstaller/releases/tag/v1.0.0
