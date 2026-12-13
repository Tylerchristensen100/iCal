# iCal Architecture

Go library for generating RFC 5545 iCalendar files.

- Events, recurrence rules (daily/weekly/monthly/yearly with exceptions), reminders (display, email, audio), To-Dos, Journals, participants and images.
- Time zones come from a compressed embedded dataset (`timezones/`, built from iCal_VTIMEZONE).
- Layout: one file per component, each with a matching `_test.go`, plus `example_test.go` for godoc examples. `test/` holds integration and validation tests.
- CI runs on GitHub Actions with Codecov coverage and is published on pkg.go.dev.

**Skills shown:** public API design, spec implementation, thorough testing, packaging a reusable library.
