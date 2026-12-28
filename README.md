# Waypoint Manager

**RustVector · Windows x64 · Free public beta**

Place a waypoint in Star Citizen and see its bearing as you turn your head. Waypoint Manager reads the visible game window on your PC, draws markers and offers a radar view. You stay in control of the ship.

> **Before you fly**

> This is an independent community project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Review of compliance with [RSI's rules](https://robertsspaceindustries.com/en/tos) is ongoing. The app is unsigned. For this beta, we recommend solo navigation with automatic SID lookup, fleet sharing and research uploads off. Read the data notes below before running the app.

<!-- latest-build -->
## Download RustVector

**[Download the Windows x64 ZIP · 130 MB](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-122826z-577afaca9db4/Waypoint-Manager-x64.zip)**

[Release notes](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/tag/windows-20261228-122826z-577afaca9db4) · [SHA-256 file](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-122826z-577afaca9db4/Waypoint-Manager-x64.zip.sha256) · [Optional flight checklist](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-122826z-577afaca9db4/FleetContacts-Flight-Check.txt)

Build `windows-20261228-122826z-577afaca9db4`

ZIP SHA-256 `577afaca9db4200f7e60dae57c9589ae6750c78e17265873e0415d0e3ff5eda6`

Some bundled instructions still say **Quantum Travel**. The download above is RustVector. The optional checklist describes group tests that involve sharing data. You can skip it for solo navigation.
<!-- /latest-build -->

## First flight

1. Download **Waypoint-Manager-x64.zip** above. GitHub's automatic source archives contain only this page. In PowerShell, run `Get-FileHash .\Waypoint-Manager-x64.zip` in your download folder and compare it with the SHA-256 above. Stop if it differs.
2. Close any earlier version. Extract the entire ZIP into a **new writable folder**. Keep the old folder for your saves and rollback. Read `START HERE.txt` and the data notes below.
3. Open **Waypoint Manager.exe**. In the cockpit, enable expanded DisplayInfo and return to normal zoom. If alignment stalls after loading, choose **Align** or **Realign** once and hold the view steady.
4. Try a nearby waypoint. Markers are estimates and can disappear when text is obscured. Check your instruments before acting on a marker.

## What stays local and what can leave your PC

- **Navigation and contacts.** The app reads the game window locally. Contact reading starts on and can be turned off in Options. Waypoints and settings live in the extracted folder. Optional game telemetry uses your local connection. Keep passphrases private.
- **SID lookup.** Off by default. Enabling this sends recognized handles to RSI's website. Leave it off while review is pending.
- **UPLINK.** Joining stores membership on your PC and the fleet server. Circle managers can see members and callsigns even when offline. Per-fleet sharing starts off. Position sharing can send your position, callsign, warp status, destination and ETA. Contact sharing can send detected names and positions to the server and selected fleet. Live tracks are temporary. Membership records persist separately.
- **Research.** Optional local snapshots and game-log reading start off. A manual contribution can send selected images and, if chosen, log data to SpaceCutlet. Those files may identify players. Leave collection and uploads off for ordinary use. Never post recordings, logs, access codes or your app folder publicly.

## Support and privacy

Contact **SpaceCutlet** through [GitHub Issues](https://github.com/SpaceCutlet/Waypoint-Manager-Public/issues). Issues are public. For privacy or removal requests, ask for a private follow-up without including personal data. For a bug, include the build name, what you tried and what happened.

Bookmark [this downloads page](https://github.com/SpaceCutlet/Waypoint-Manager-Public) for updates.
