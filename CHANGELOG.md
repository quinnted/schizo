# Changelog

## 0.2.0 (2026-11-28)

Mostly about the report. The first real-machine audit printed a lot of
things that were true but not useful, and a few that were wrong. Rule
changes are small.

### License

schizo is now GPL-3.0. 0.1.0 was MIT.

### Browser extensions

- Chromium-based browsers are now read from the profile's own record of what
  is installed, not just the `Extensions` folder. Leftovers of extensions
  you already removed no longer show up, and when an update is half done the
  version that actually runs is the one reported.
- Extensions report where they came from. Ones a school or employer installed
  by policy get their own list. Ones that are disabled, loaded unpacked or
  added by another program say so.
- Firefox add-ons installed by enterprise policy are recognised the same way,
  and disabled add-ons are marked.
- The same extension is never listed twice. The profile name only appears
  when more than one profile is involved, and two extensions with the same
  name in one profile get the start of their id so you can tell them apart.

### Unknown apps

- `-ShowUnknown` now lists applications only. Runtimes, drivers, language
  packs, Store packages with nothing in the Start menu, parts of Windows and
  Steam games are counted on one line instead.
- New `-ShowUnknownAll` lists everything, each with what schizo took it for.
- Store apps show their real name and publisher from the package manifest
  instead of the package id.
- An app covered by a rule's app definition is no longer listed as unknown
  just because a different entry matched first. One Adobe rule covers every
  Adobe app.
- Uninstall entries with a trailing NUL in their name (Roblox writes these)
  are cleaned up before matching.

### Rules

- Adobe advice now applies to any Adobe desktop app, not only Creative Cloud.
- Microsoft 365 is also detected from its uninstall entry, not only from where
  Word and Excel usually live.
- Adobe and Discord advice text reworded to say exactly what the account
  switch does and doesn't do.

### Output

- Long advice and extension lines wrap at their indent instead of running
  back to column 0.

### Docs

- README rewritten, with a logo and an example of real audit output.
- `docs/not-shipped.md`: Spotify split out from Discord and Adobe, since
  its only documented control is about ads, not usage data.

## 0.1.0 (2026-10-28)

First tagged version. Rule engine, journal and restore; rules for Windows,
Edge, Chrome, Brave, Firefox, Thunderbird, Microsoft 365, OneDrive, VS Code,
Visual Studio, Zoom, 7-Zip, .NET, PowerShell 7, Azure CLI, Azure Functions
Core Tools and GitHub CLI; unit tests, VM integration tests and CI.
