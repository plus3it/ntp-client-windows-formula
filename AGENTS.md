# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

Salt formula that configures the Windows Time Service to sync with one or more NTP servers. The single state, `ntp-client-windows`, sets the `SpecialPollInterval`, `NtpServer`, and `Type` registry values and runs the `W32Time` service. When a registry value changes, the state runs `w32tm /config /update`. It supports Windows only. CI tests it on `windows-2019` and `windows-2022`.

### Formula-specific files

- `tests/pillar/test-empty/` holds only a `.gitkeep`. `test.yml` does not use it. `tests/pillar/test-main/` is the only test pillar that has data and the only one `test.yml` uses.
