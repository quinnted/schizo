<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo.png" width="200" alt="schizo: a worried little guy in a tinfoil hat">
  </picture>
</p>

<h1 align="center">schizo</h1>

<p align="center">
  Turns off the Windows and app telemetry that can actually be turned off. Then it leaves.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-111111?style=flat-square" alt="GPL-3.0"></a>
  <img src="https://img.shields.io/badge/powershell-5.1%20%7C%207-111111?style=flat-square" alt="PowerShell 5.1 and 7">
  <img src="https://img.shields.io/badge/windows%2011-24H2%2B-111111?style=flat-square" alt="Windows 11 24H2 or later">
  <a href="https://github.com/quinnted/schizo/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/quinnted/schizo/ci.yml?branch=main&style=flat-square&color=111111&label=ci" alt="CI"></a>
</p>

---

Most Windows privacy scripts are a few hundred registry tweaks copied from
other privacy scripts. Half of them are undocumented, some do nothing on Home,
and a couple quietly turn off Defender. You find out when something breaks
and there is no way back.

schizo is the boring version. It looks at what is installed, applies only the
rules that match, writes down the old value of everything it touches, and
exits. Every rule links to the vendor's own documentation. If there is no
documented switch, there is no rule.

No installer, no service, no scheduled task, no tray icon, no account. Nothing
is downloaded while it runs and nothing is sent anywhere.

## Quick start

Read the script first. It is going to run as Administrator.

```powershell
git clone https://github.com/quinnted/schizo
cd schizo
.\schizo.ps1 -Audit -ShowUnknown
```

That changes nothing and doesn't need Administrator. If you like what it says,
open an Administrator PowerShell in the same folder:

```powershell
.\schizo.ps1
```

Changed your mind?

```powershell
.\restore.ps1
```

If PowerShell says "running scripts is disabled on this system", see the
[FAQ](#faq).

## Modes

| Command | Changes anything | Needs admin |
|---|---|---|
| `.\schizo.ps1 -Audit` | no, and writes no backup | no |
| `.\schizo.ps1` | yes, the default rules | yes |
| `.\schizo.ps1 -Aggressive` | yes, default rules plus the ones that cost a feature | yes |
| `.\restore.ps1 -Audit` | no, shows what restore would put back | yes |
| `.\restore.ps1` | yes, puts things back | yes |

`-Audit` is the one to start with. A few settings can't be read without admin
rights, so an audit run without them can miss those.

`-Aggressive` adds 12 rules that switch off something people use on purpose:
online speech recognition, clipboard sync, Phone Link, address bar
suggestions in Chrome and Edge, Edge's shopping assistant, Office's cloud
analysis of your documents, the DiagTrack service and a few more. Each rule
says in its `Breaks` field what you lose. Try `-Audit -Aggressive` first.

`-ShowUnknown` lists installed applications no rule covers. Runtimes, drivers,
Store packages with nothing in the Start menu, parts of Windows and Steam games
are counted, not listed. `-ShowUnknownAll` lists those too, each with what
schizo took it for.

Running it again is fine. Rules that are already in place are skipped. If an
update flipped one back, the next run sets it again.

Exit codes: `0` fine, `1` at least one rule failed, `2` refused to run (no
admin, unsupported Windows, managed machine, unsafe backup folder).

## What it covers

There are 76 rules that change something, 12 of them only with `-Aggressive`.
Another 5 can't be done locally, so schizo prints where the setting is instead
(Adobe, Discord, Chrome's usage statistics, AMD and NVIDIA).

On the Windows side: diagnostic data, advertising ID, tailored experiences,
activity history, Recall snapshots, search and cloud suggestions, CEIP, typing
data, Delivery Optimization peering, and the Start menu's "recommended"
websites and account nags.

Apps with rules:

Edge, Chrome, Brave, Firefox, Thunderbird, Microsoft 365, OneDrive, VS Code,
Visual Studio, Zoom, 7-Zip, .NET, PowerShell 7, Azure CLI, Azure Functions
Core Tools and GitHub CLI.

A rule is one of three things: a registry value (mostly documented policies),
a service start type (only DiagTrack, only with `-Aggressive`), or an outbound
firewall rule for a program with no reason to be online (only 7-Zip so far).
Command-line tools get the environment variable they document as their
opt-out.

The rules live in `rules\*.psd1` as plain data. Each one has its source, what
it changes, what it breaks and what it was tested on. Things that were looked
at and left out, with the reason, are in
[`docs/not-shipped.md`](docs/not-shipped.md).

## What it won't touch

Defender, Windows Update, the Windows Firewall configuration, SmartScreen and
UAC. This isn't a promise in a README; the rule loader rejects any rule that
targets their policy keys or services.

It doesn't uninstall anything, edit the hosts file, block IP addresses or
touch software it doesn't recognise.

Browser extensions with broad access (all sites, history, proxy control and so
on) in Chrome, Edge, Brave and Firefox get listed with what they can do.
Extensions a school or employer pushed by policy are listed separately.
Nothing is removed or disabled. That's your call.

## Restore

schizo records the original state of everything before it first changes it,
under `C:\ProgramData\schizo\runs\`. That folder is only writable by SYSTEM
and Administrators, and schizo refuses to use it if someone else could write
there.

`.\restore.ps1` puts back what was there before, not what the Windows default
supposedly is. A value that didn't exist gets deleted again. A service that
was Manual goes back to Manual. A firewall rule schizo created gets removed.

If you changed one of those settings yourself after schizo ran, restore leaves
it alone and tells you. `.\restore.ps1 -Force` restores it anyway.

Restore doesn't need the `rules` folder or a network connection.

## Example

A real audit from a Windows 11 Home machine that schizo had already been run
on, so everything shows as already set. Trimmed in the middle.

```text
PS> .\schizo.ps1 -Audit -ShowUnknown
windows 11 home 25H2 (26200)
home edition: microsoft documents most of these windows policies for pro and up. schizo sets them; home may ignore some.
236 apps found

windows
  diagnostic data                     required only
  feedback prompts                    off
  advertising id                      off
  tailored experiences                off
  activity history                    off
  recall snapshots                    off
  error reporting follow-ups          declined
  customer experience program         off
  update sharing with other pcs       off
  ...
google chrome
  visited urls to google              off
  domain reliability reports          off
  cloud spellcheck                    off
  promotional content                 off
  ...
github cli
  telemetry                           off
microsoft 365 / office
  diagnostic data                     required only
visual studio code
  telemetry and crash reports         off
  feedback and surveys                off

needs a human
  discord: usage data
    Discord > User Settings > Data & Privacy > turn off "Use data to improve
    Discord". Discord says the app still sends the same signals; the switch
    only stops Discord using them for this. No local setting is known that
    stops the signals and leaves Discord working.
  ...

browser extensions with broad access (no rules; not touched)
  chrome   Tampermonkey [Default]
           disabled, all sites, intercepts requests
  chrome   uBlock [Profile 11]
           all sites
  ...

no rules
  Audacity 3.7.6
  Blender 5.1.2
  Git 2.52.0 (The Git Development Community)
  ...

0 would change
33 already set
0 failed
3 need a human
19 extensions with broad access
9 aggressive rules not applied (-Aggressive)
98 runtimes, drivers, support packages and games not counted (-ShowUnknownAll)

done.
```

On a fresh install most of those lines say `would be off` instead, and the
first number is the one that goes up.

## Home edition

Home is annoying. Microsoft documents a lot of these policies for Pro,
Enterprise and Education only. Some of them work on Home anyway and some are
silently ignored. schizo still sets them and says so when you're on Home.

So on Home, "already set" means the policy value is there. It doesn't prove
Windows is honouring it.

## Limits

This is not packet inspection, and nothing gets reverse engineered. schizo
can't tell you what an app sends inside HTTPS, and it can't turn off
telemetry nobody has found yet.

Portable apps sitting in random folders may not show up in the inventory.

It needs Windows 11 24H2 (build 26100) or later. Windows Server, domain-joined
and MDM-managed machines are audit-only.

Applying and restoring has been tested on 26H2 (build 26300) Home and Pro VMs
and on one real Windows 11 Home 25H2 (26200) machine. Enterprise and
Education haven't been tested at all.

And obviously none of this deletes data a company already has.

## FAQ

**PowerShell says running scripts is disabled.**
That's the Windows default (`Restricted`). Allow local scripts for the current
window only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

It goes away when you close the window. If you downloaded a zip instead of
cloning, Windows marks every file as downloaded and `RemoteSigned` still
refuses them. Read them, then run `Get-ChildItem -Recurse | Unblock-File` in
the folder.

**Why isn't X in here?**
Probably because it's undocumented, does nothing on current builds, or
breaks something restore can't fix. Check
[`docs/not-shipped.md`](docs/not-shipped.md). If it isn't there either, open an
issue with a link to the vendor's docs.

**Why not just block Microsoft in the hosts file?**
Hosts files don't do wildcards, IPs go stale, and some of those endpoints
carry updates, activation and certificate revocation. Turning collection off
at the source is the version that doesn't bite you later.

**Will a Windows update undo it?**
Sometimes. Run it again. It only touches what drifted.

**Is it safe to keep the folder in Downloads?**
On your own PC, in your own profile, yes. On a shared PC, put it somewhere
only administrators can write, because whoever can edit the folder can run
code as Administrator next time you run it. See [SECURITY.md](SECURITY.md).

## Tests

266 unit tests pass under Windows PowerShell 5.1 and PowerShell 7, on every
push, in CI.

```powershell
Invoke-Pester .\tests
```

Anything that changes the system runs in throwaway Windows 11 26H2 Home and Pro
VMs with the network unplugged: applying, re-running, restoring, user changes
made after schizo ran, pre-existing policy values, failed writes, concurrent
runs and backup folder permissions. Browser policies were also checked on the
browsers' own policy pages.

Not every app rule has been exercised on real hardware yet. The `Tested` field
in each rule says what has.

## Contributing

New rules are welcome if they come with evidence: the vendor's docs, what you
saw before and after, and proof that restore undoes it. "Some other script
does it" is a lead, not a source. Details in
[CONTRIBUTING.md](CONTRIBUTING.md).

Security problems go through GitHub's private vulnerability reporting, not
public issues. See [SECURITY.md](SECURITY.md).

## License

[GPL-3.0](LICENSE).
