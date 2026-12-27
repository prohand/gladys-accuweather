# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under the Unreleased heading below as you make it. The Release workflow moves that
section under the version it ships, and the section becomes the notes of the GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [0.1.5] - 2026-12-22

- Maintenance release, no functional change.

## [0.1.4] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.3] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [0.1.2] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.1] - 2026-10-25

- Maintenance release, no functional change.

## [0.1.0] - 2026-10-25

### Added

- "House to watch" setting: pick, among the Gladys houses, the one whose weather the widgets and
  the scene triggers follow (empty = the first house placed on the map, as before).
- More precise conditions from the SDK 0.16 weather pivot: fog at or below 0 °C is "freezing
  fog", a thunderstorm falling as snow is "thundersnow" (current conditions, hours and days), and
  the daily forecast reports heavy rain. The "sky changed" trigger can filter on both new
  conditions.
- Search keywords for the Gladys catalog (météo, wetter, tiempo, RealFeel, MeteoAlarm…).

### Changed

- Gladys 5.3.0 or later is now required.
- SDK `@gladysassistant/integration-sdk` 0.16.
- Alert types are more precise: freezing fog alerts are fog, freeze and frost warnings are cold,
  storm surge, tsunami and rip current alerts are coastal, dust storms are wind.
- The night is only ever carried by `is_day`, never by the deprecated `night` condition.
- CI: the pull-request store check skips the image check; the Release workflow runs the full
  store check on the released tag once the image is published.

## [0.0.2] - 2026-10-23

- Maintenance release, no functional change.

## [0.0.1] - 2026-10-16

### Added

- AccuWeather as the weather provider of Gladys: current conditions, 12-hour and 5-day forecasts
  and official alerts, in metric or US units.
- Scene triggers: new weather alert, the sky changed, rain expected within 3 hours, frost
  expected.
- Scene actions: read the forecast (today, tomorrow, the day after), read the current weather,
  refresh now.
- Dashboard widgets: "AccuWeather now" (conditions, next 12 hours, alerts, rain to come,
  requests used) and "AccuWeather 5 days".
- Configuration screen buttons: "Test the connection" and "Refresh the weather now".
- A cache kept across restarts and a request counter, so the default settings stay under 50
  AccuWeather requests a day.
- English, French, German and Spanish for the configuration screen, messages, widgets and
  documentation.
- `SECURITY.md`, `CLAUDE.md`, CI (Node 22 and 24, store checks, Docker build), Release, Build and
  GitHub releases workflows, Dependabot.

[Unreleased]: https://github.com/prohand/gladys-accuweather/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/prohand/gladys-accuweather/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/prohand/gladys-accuweather/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/prohand/gladys-accuweather/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/prohand/gladys-accuweather/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/prohand/gladys-accuweather/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/prohand/gladys-accuweather/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/prohand/gladys-accuweather/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/prohand/gladys-accuweather/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-accuweather/releases/tag/v0.0.1
