## 2.0.0

- **BREAKING**: Removed the dissolved `AN` (Netherlands Antilles) country entry and added the official ISO 3166-1 `BQ` (Bonaire, Sint Eustatius and Saba) entry (maintaining 250 active countries and territories: 249 ISO 3166-1 codes + `XK` Kosovo).
- **BREAKING**: Standardized `Country.numeric` to ISO 3166-1 3-digit zero-padded strings (e.g., `"4"` -> `"004"`, `"20"` -> `"020"`).
- **BREAKING**: Updated official and short country names to match current ISO/UN standards (e.g., `TR` `Türkiye`, `SZ` `Eswatini`, `MK` `North Macedonia`, `CZ` `Czechia`, `CV` `Cabo Verde`).
- Refreshed currencies (`HR` and `BG` -> `Euro`, `ZW` -> `Zimbabwe Gold`), capitals (`BI` `Gitega`, `GQ` `Ciudad de la Paz`, `UA` `Kyiv`, `MN` `Ulaanbaatar`, `CH` `Bern`, `LY` `Tripoli`, `TF` `Port-aux-Français`), canonical IANA capital time zones, and fixed `SX` `nativeName`.
- Refreshed `Country.extra` statistics (`gdp`, `internetUsers`, `phones(Mobile)`, `phones(Landline)`, `areaKM2`) from the World Bank Open Data API (2026-12 release), populated missing `emoji` / `geoNameId` / `frenchShortName` / `japaneseShortName` values, and updated all 628 `localized_names` JSON files to Unicode CLDR v49.1.0.
- Updated example app iOS and Android build configurations (Gradle 9.5.0, AGP 9.3.1, Kotlin 2.4.20, Java 17) for Flutter 3.50+ compatibility.

## 1.0.2

- Replace deprecated `package:flutter/material.dart` import with style-neutral `package:flutter/widgets.dart` for Flutter 3.50+ compatibility (and migrate example app to `package:material_ui`).

## 1.0.1

- Add isLocalizationSupported

## 1.0.0+3

- Update docs.

## 1.0.0+2

- Update docs.

## 1.0.0+1

- Update docs.

## 1.0.0

- Initial release