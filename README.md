# JW Daily Text EPUB Collection

Collection of Examining the Scriptures Daily publications for 2026 and 2027.

## Folder contents

All EPUB files are stored directly in this folder.

### manifest.json
Machine-readable catalogue for applications.
Contains publication years, language names, language codes, locales,
scripts, text directions, filenames, source URLs and GitHub URLs.

### languages.csv
Spreadsheet inventory of every language entry for both years.
Shows EPUB availability and download status.

### discovery-errors.json
Languages whose deferred publication information could not be resolved.

### download-errors.json
EPUB downloads that failed or did not pass validation.

## Filename convention

Example:
- es26_E.epub = 2026 English
- es27_E.epub = 2027 English
- es26_F.epub = 2026 French

The language code is the original JW.org publication language code.

## Important

Language names, locales, scripts and text directions come from JW.org metadata.
Regional variants are kept separate when JW.org supplies separate language codes.
Do not infer regional editions solely from locale or language name.

## Application integration

Read manifest.json to find the appropriate EPUB for a selected year
and languageCode.

The downloadUrl field is intended for GitHub Raw hosting.
It will become usable after the EPUB files and manifest are published
to the configured repository branch.

Original publication files are sourced from JW.org.
Check applicable copyright and permissions before redistribution.
