# Changelog

All release notes are auto-generated from commits by `make release`.
See the [GitHub Releases](https://github.com/LukStankovic/hedgiemate-notifier/releases) page for the canonical source.

<!-- new releases inserted below this line -->

## v1.6.0 — 2027-01-01

New: Live Activity refresh rate can be tuned by the relay, no notifier update needed. The relay can also request extra TeslaMate MQTT fields, off by default.

Maintenance: updated MQTT library with a reconnect fix, Go 1.27.5 and Alpine 3.25.


## What's Changed
* Match the module path to the repo, build on Go 1.27 by @LukStankovic in https://github.com/LukStankovic/hedgiemate-notifier/pull/2
* chore(deps): bump paho.mqtt to v1.5.1, Go 1.27.3, Alpine 3.24 by @LukStankovic in https://github.com/LukStankovic/hedgiemate-notifier/pull/3

## New Contributors
* @LukStankovic made their first contribution in https://github.com/LukStankovic/hedgiemate-notifier/pull/2

**Full Changelog**: https://github.com/LukStankovic/hedgiemate-notifier/compare/v1.5.0...v1.6.0


## v1.5.0 — 2026-06-25

New: Sentry Mode recording notification

**Full Changelog**: https://github.com/LukStankovic/hedgiemate-notifier/compare/v1.4.7...v1.5.0

