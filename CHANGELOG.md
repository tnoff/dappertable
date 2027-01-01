# Changelog

All notable changes to DapperTable will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.19] - 2027-01-01

### Changed

- Fixed `zero_pad` leaving the tenth row unpadded and keeping the extra digit after `remove_row`: rows are now refreshed whenever the row count changes digit width.

## [1.1.18] - 2026-12-27

### Changed

- Raise `DapperTableError` when a prefix or suffix plus the enclosures cannot fit `PaginationLength`, instead of rendering pages over the limit.

## [1.1.17] - 2026-12-27

### Changed

- Fixed oversized `PaginationLength` pages when a long row followed a short one on the first page or a prefix and suffix shared a page.

## [1.1.16] - 2026-12-10

### Changed

- Bumped wcwidth to v0.9.6

## [1.1.15] - 2026-11-27

### Changed

- Changed the release workflow to assemble the changelog as a dedicated GitHub App

## [1.1.14] - 2026-11-25

### Changed

- Bumped wcwidth to v0.9.5

## [1.1.13] - 2026-10-28

### Changed

- Bumped wcwidth to v0.9.4

## [1.1.12] - 2026-10-21

### Changed

- Bumped wcwidth to v0.9.3

## [1.1.11] - 2026-10-20

### Changed

- Changed tox to test Python 3.13-3.15 (3.11 and 3.12 dropped) with pylint and bandit on 3.15

## [1.1.10] - 2026-10-07

### Changed

- Bumped wcwidth to v0.9.2

## [1.1.9] - 2026-09-30

### Changed

- Bumped wcwidth to v0.9.1

## [1.1.8] - 2026-09-24

### Changed

- Bumped wcwidth to v0.9.0

## [1.1.7] - 2026-08-28

### Changed

- Bumped wcwidth to v0.8.3

## [1.1.6] - 2026-08-26

### Changed

- CI moved from GitLab to GitHub Actions. Tests, spellcheck, secret scanning, dependency updates, tagging and releases now all run on GitHub; the GitLab project stays as a break-glass mirror.
- The test matrix runs on GitHub-hosted runners across Python 3.11 to 3.14, replacing the dynamically generated GitLab child pipeline.

## [1.1.5] - 2026-07-01

### Changed

- Bumped wcwidth to v0.8.2

## [1.1.4] - 2026-05-10

### Changed
- Source tarballs attached to GitLab Releases now contain only the runnable package plus install metadata (`LICENSE`, `pyproject.toml`, `VERSION`); tests, CI configs, and top-level docs are excluded via `.gitattributes`

## [1.1.3] - 2026-05-10

### Added
- GitLab Release is now published automatically on each new tag, with release notes pulled from the matching CHANGELOG section
- Renovate MRs now bump CHANGELOG.md alongside VERSION via the shared bump-version template's BUMP_CHANGELOG option

### Changed
- Moved diff-cover check into the tox suite
- Tightened renovate branch matching logic

## [1.1.2] - 2026-05-03

### Changed
- Bumped wcwidth to v0.7.0
- Bumped tox to v4.53.1
- Added TruffleHog secret scanning and Markdown spellcheck to CI
- Tightened Renovate manager configuration

## [1.1.1] - 2026-04-30

### Changed
- Migrated CI from GitHub Actions to GitLab CI
- Added bandit security scanning to tox test suite
- Configured Renovate for pip and GitLab CI dependency updates
- Dropped Python 3.10 from test matrix

## [1.0.0] - 2026-03-05

### Changed
- **Breaking**: Renamed `DapperTableHeader` to `Column` and `DapperTableHeaderOptions` to `Columns`
- **Breaking**: `Column.length` renamed to `Column.width`
- **Breaking**: `Column.zero_pad_index` renamed to `Column.zero_pad`
- **Breaking**: `DapperTable` init parameter `header_options` renamed to `columns`
- **Breaking**: `DapperTable.print()` renamed to `DapperTable.render()`
- **Breaking**: `DapperTable.print_rows()` renamed to `DapperTable.format_page()`
- **Breaking**: `DapperTable.get_paginated_rows()` renamed to `DapperTable.get_pages()`
- **Breaking**: `DapperTableException` renamed to `DapperTableError`
- Internal helper functions `chunk_list` and `chunk_list_by_length` are no longer part of the public API (prefixed with `_`)
- `PaginationOptions` enum renamed to `PaginationType`; `PaginationSetting` base class is no longer part of the public API
- Rewrote README with clearer examples based on real-world Discord bot usage

### Added
- `DapperTable.__len__()` support so `len(table)` works alongside the existing `.size` property

## [0.2.4] - 2025-12-23

## Changed
- Updated `chunk_list_by_length` to account for newlines in pagination length

## [0.2.3] - 2025-12-17

### Added
- `enclosure_start` and `enclosure_end` parameters to wrap table content on every page
- Enclosure wrapping accounts for character width in pagination calculations
- Support for separate opening and closing enclosure strings
- Common use case: wrapping tables in markdown code blocks for Discord/Slack bots

### Changed
- Updated `chunk_list_by_length` to account for enclosure overhead
- Print method now wraps content with enclosures before adding prefix/suffix

## [0.2.2] - 2025-12-17

### Added
- `prefix` and `suffix` parameters to DapperTable
- Prefix appears only on first page, suffix only on last page
- Smart pagination accounting for prefix/suffix lengths with `PaginationLength`
- Automatic handling of overflow - creates separate pages for prefix/suffix if content doesn't fit
- Validation to ensure prefix/suffix don't exceed pagination length

### Changed
- Updated `chunk_list_by_length` to handle prefix on first chunk and suffix on last chunk
- Print method updated to add prefix/suffix at appropriate positions

## [0.2.1] - 2025-10-11

### Added
- `get_paginated_rows()` method to access paginated row data before printing
- `print_rows()` method to print specific row lists
- Ability to manually edit `DapperRow` objects after pagination

### Changed
- Refactored pagination logic to allow access to rows before final output

## [0.2.0] - 2025-10-02

### Changed
- **Breaking**: Switched from custom CJK width calculation to `wcwidth` library
- Improved accuracy of display width calculations for wide characters
- Cleaned up string width and formatting logic
- Better handling of non-printable characters

### Fixed
- More accurate CJK character width calculations using industry-standard wcwidth

## [0.1.6] - 2025-09-20

### Fixed
- Removed unnecessary trailing spaces in last column when formatting tables
- Improved table alignment and readability

## [0.1.5] - 2025-09-20

### Fixed
- Improved East Asian character formatting logic
- Better handling of mixed CJK and ASCII content
- More accurate padding calculations for wide characters

## [0.1.4] - 2025-09-20

### Added
- `PaginationLength` option to split tables by total character length
- Useful for API message length limits (e.g., Discord max message length)
- Automatic calculation of optimal page breaks

## [0.1.3] - 2025-09-17

### Added
- `zero_pad_index` option for table headers
- Automatically pads index columns with leading zeros for cleaner output
- Dynamic zero padding adjusts as table grows

## [0.1.2] - 2025-09-17

### Added
- `edit_row()` method to modify existing table rows
- Validation for edit operations
- Support for editing both formatted and unformatted rows

## [0.1.1] - 2025-09-16

### Added
- `collapse_newlines` option (default: True)
- Removes double newlines from table output for cleaner formatting
- Can be disabled for cases where precise newline control is needed

## [0.1.0] - 2025-09-12

### Changed
- **Breaking**: Major refactor from message pagination to table printing library
- Renamed from MessagePagination to DapperTable
- Complete rewrite focused on table formatting with CJK character support
- New header system with `DapperTableHeader` and `DapperTableHeaderOptions`
- Support for pagination by rows (`PaginationRows`)

### Added
- Proper table formatting with headers and separators
- Column width management with automatic truncation
- East Asian character width support
- Custom separators between columns

## [0.0.9] - 2024-11-27

### Changed
- Modernized codebase
- Updated dependencies
- Code quality improvements
