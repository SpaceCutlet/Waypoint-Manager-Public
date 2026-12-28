# Waypoint Manager

**FleetIdentity · Windows x64 · Free public beta**

Place a waypoint in Star Citizen and see its bearing as you turn your head. Waypoint Manager reads the visible game window on your PC, draws markers and offers a radar view. You stay in control of the ship.

> **Before you fly**

> This is an independent community project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Review of compliance with [RSI's rules](https://robertsspaceindustries.com/en/tos) is ongoing. The app is unsigned. For this beta, we recommend solo navigation with automatic SID lookup, fleet sharing and research uploads off. Read the data notes below before running the app.

<!-- latest-build -->
## Download FleetIdentity

**[Download the Windows x64 ZIP · 127 MB](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-x64.zip)**

[Release notes](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/tag/windows-20261228-201143z-badf7812bc5c) · [SHA-256 file](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-x64.zip.sha256) · [Optional flight checklist](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261228-201143z-badf7812bc5c/FleetContacts-Flight-Check.txt)

Build `windows-20261228-201143z-badf7812bc5c`

ZIP SHA-256 `badf7812bc5cc41a2d14fbbeea92413d505019906207695cf01ce5ba738ad968`

### Guides included in the ZIP

- [Pilot Guide · 12 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/83bb3d4df9b45815482ab6062abcaa847ca4a5e8/guides/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-Pilot-Guide.pdf) covers first flight, contacts, UPLINK, navigation and privacy. See page 9 for HDR and page 10 for transparent HUD radar.
- [Contributor Guide · 2 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/83bb3d4df9b45815482ab6062abcaa847ca4a5e8/guides/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-Contributor-Guide.pdf) explains voluntary local sampling without drawings. Keep **Read contact labels** on. Turn off both General overlay switches and **Show radar this session** under Radar. **Pause HUD** stops reading. Uploading is optional.

### What changed

- **One marker per matching ship.** A fresh green fleet marker takes priority on Command Radar, HUD radar and the HUD. The green marker keeps the circle callsign. A matching ship label disappears from the overlay and HUD list. Contact detection and any enabled reports continue.
- **Update both pilots for game-name matching.** In UPLINK, **Position + name** shares the sender’s game name from telemetry when available. Matching uses the full name and ignores capitalization. After 30 seconds without a telemetry name, the receiver uses the callsign until a fresh name arrives. Older clients can still connect.
- **Check your version.** Look for **FleetIdentity · v20261228.200239** at the bottom right of the main Manager window.

A name match alone cannot confirm identity. A coincidental match can hide another ship, and a misread name can leave a duplicate. The multi-pilot checks used simulated pilots. Verification in a live flight is still open.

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
- **UPLINK.** Joining stores membership on your PC and the fleet server. Circle managers can see members and callsigns even when offline. Per-fleet sharing starts off. **Position + name** sends your position, callsign and available telemetry game name to the relay and your selected fleet. It can also share warp status, destination and ETA. Only updated clients receive the game name. Contact sharing can send detected names and positions to the server and selected fleet. Live tracks are temporary. Membership records persist separately.
- **Research.** Optional local snapshots and game-log reading start off. A manual contribution can send selected images and, if chosen, log data to SpaceCutlet. Those files may identify players. Leave collection and uploads off for ordinary use. Never post recordings, logs, access codes or your app folder publicly.

## Support and privacy

Contact **SpaceCutlet** through [GitHub Issues](https://github.com/SpaceCutlet/Waypoint-Manager-Public/issues). Issues are public. For privacy or removal requests, ask for a private follow-up without including personal data. For a bug, include the build name, what you tried and what happened.

Bookmark [this downloads page](https://github.com/SpaceCutlet/Waypoint-Manager-Public) for updates.
