# Waypoint Manager

**Nav2 HDR · Windows x64 · Free public beta**

Place a waypoint in Star Citizen and see its bearing as you turn your head. Waypoint Manager reads the visible game window on your PC, draws markers and offers a radar view. You stay in control of the ship.

> **Before you fly**

> This is an independent community project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Review of compliance with [RSI's rules](https://robertsspaceindustries.com/en/tos) is ongoing. The app is unsigned. For this beta, we recommend solo navigation with automatic SID lookup, fleet sharing and research uploads off. Read the data notes below before running the app.

<!-- latest-build -->
## Download Nav2 HDR

**[Download the Windows x64 ZIP · 130 MB](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-185804z-333396820de5/Waypoint-Manager-x64.zip)**

[Release notes](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/tag/windows-20261228-185804z-333396820de5) · [SHA-256 file](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-185804z-333396820de5/Waypoint-Manager-x64.zip.sha256) · [Optional flight checklist](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-185804z-333396820de5/FleetContacts-Flight-Check.txt)

Build `windows-20261228-185804z-333396820de5`

ZIP SHA-256 `333396820de571ae38d87cdc3c5351f7de77611feef1a3a683fb06ce31515777`

### Guides included in the ZIP

- [Pilot Guide · 12 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/51b37c8278a479fdb8cd57f8c4e38a79bc6c029b/guides/windows-20261228-185804z-333396820de5/Waypoint-Manager-Pilot-Guide.pdf) covers first flight, contacts, UPLINK, navigation and privacy. See page 9 for HDR and page 10 for transparent HUD radar.
- [Contributor Guide · 2 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/51b37c8278a479fdb8cd57f8c4e38a79bc6c029b/guides/windows-20261228-185804z-333396820de5/Waypoint-Manager-Contributor-Guide.pdf) explains voluntary local sampling without drawings. Keep **Read contact labels** on. Turn off both General overlay switches and **Show radar this session** under Radar. **Pause HUD** stops reading. Uploading is optional.

### What changed

- **Transparent HUD radar.** Open **Options → Radar → HUD radar**. Set size, backdrop, transparency and position. Bind an unused key to toggle with the game in front. The shortcut starts unbound and works through short capture gaps. Radar starts hidden each launch.
- **Last-known positions.** HUD and Radar keep contacts and quiet fleetmates bright for two seconds, fade to 50% over two seconds, then hold for another 30 by default. Change **Last-known contact time** under Radar timing. Dim points are old measurements. A fresh fix replaces them. Withdrawal or disconnect clears affected fleet markers.
- **Adaptive HDR.** Bright DisplayInfo text, wider integer headings and low-contrast labels have new reading checks. A replay of one HDR recording produced 241 matching deep-space readings in 267 normal-view frames and withheld 26. Live HDR and planetary performance still need verification. Check names, signs and ranges in game.

<!-- /latest-build -->

## First flight

1. Download **Waypoint-Manager-x64.zip** above. GitHub's automatic source archives contain the documentation. In PowerShell, run `Get-FileHash .\Waypoint-Manager-x64.zip` in your download folder and compare it with the SHA-256 above. Stop if it differs.
2. Close any earlier version. Extract the entire ZIP into a **new writable folder**. Keep the old folder for your saves and rollback. Read `START HERE.txt` and the data notes below.
3. Open **Waypoint Manager.exe**. In the cockpit, enable expanded DisplayInfo and return to normal zoom. If alignment stalls after loading, choose **Align** or **Realign** once and hold the view steady.
4. Try a nearby waypoint. Markers are estimates and can disappear when text is obscured. Check your instruments before acting on a marker.

## Capture mode

In **Options → General → Capture mode**, choose **Adaptive HDR** for an HDR game or **SDR** for an SDR game. Auto follows Windows HDR on the game display. Manager does not read the game's settings. General sets both readers. Advanced lets you check the active format and override each reader separately. Finish placement before switching.

If **Waiting for DisplayInfo** persists, clear the upper right and check CamDir, FOV and Root Pos against a darker background. For **Normal zoom required**, close the map or mobiGlas and restore the usual cockpit view before aligning.

## What stays local and what can leave your PC

- **Navigation and contacts.** The app reads the game window locally. Contact reading starts on and can be turned off in Options. Waypoints and settings live in the extracted folder. Optional game telemetry uses your local connection. Keep passphrases private.
- **SID lookup.** Off by default. Enabling this sends recognized handles to RSI's website. Leave it off while review is pending.
- **UPLINK.** Joining stores membership on your PC and the fleet server. Circle managers can see members and callsigns even when offline. Per-fleet sharing starts off. Position sharing can send your position, callsign, warp status, destination and ETA. Contact sharing can send detected names and positions to the server and selected fleet. Live tracks are temporary. Membership records persist separately.
- **Research.** Optional local snapshots and game-log reading start off. A manual contribution can send selected images and, if chosen, log data to SpaceCutlet. Those files may identify players. Leave collection and uploads off for ordinary use. Never post recordings, logs, access codes or your app folder publicly.

## Support and privacy

Contact **SpaceCutlet** through [GitHub Issues](https://github.com/SpaceCutlet/Waypoint-Manager-Public/issues). Issues are public. For privacy or removal requests, ask for a private follow-up without including personal data. For a bug, include the build name, what you tried and what happened.

Bookmark [this downloads page](https://github.com/SpaceCutlet/Waypoint-Manager-Public) for updates.
