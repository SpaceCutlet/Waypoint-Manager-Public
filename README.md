# Waypoint Manager

**NavInk · Windows x64 · Free public beta**

Place a waypoint in Star Citizen and see its bearing as you turn your head. Waypoint Manager reads the visible game window on your PC, draws markers and offers a radar view. You stay in control of the ship.

> **Before you fly**

> This is an independent community project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Review of compliance with [RSI's rules](https://robertsspaceindustries.com/en/tos) is ongoing. The app is unsigned. For this beta, we recommend solo navigation with automatic SID lookup, fleet sharing and research uploads off. Read the data notes below before running the app.

<!-- latest-build -->
## Download NavInk

**[Download the Windows x64 ZIP · 130 MB](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261229-025909z-628e6bac4884/Waypoint-Manager-x64.zip)**

[Release notes](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/tag/windows-20261229-025909z-628e6bac4884) · [SHA-256 file](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261229-025909z-628e6bac4884/Waypoint-Manager-x64.zip.sha256) · [Optional flight checklist](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261229-025909z-628e6bac4884/FleetContacts-Flight-Check.txt)

Build `windows-20261229-025909z-628e6bac4884`

ZIP SHA-256 `628e6bac4884ddaed889242975ea05cb8650ebcff65292cb9723e371efda48c6`

### Guides included in the ZIP

The PDFs cover FleetIdentity. Use **START HERE.txt** in the ZIP for the new controls and current sharing options.

- [Pilot Guide · 12 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/83bb3d4df9b45815482ab6062abcaa847ca4a5e8/guides/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-Pilot-Guide.pdf) covers first flight, contacts, UPLINK, navigation and privacy. See page 9 for HDR and page 10 for transparent HUD radar.
- [Contributor Guide · 2 pages · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/83bb3d4df9b45815482ab6062abcaa847ca4a5e8/guides/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-Contributor-Guide.pdf) explains voluntary local sampling without drawings. Keep **Read contact labels** on. Turn off both General overlay switches and **Show radar this session** under Radar. **Pause HUD** stops reading. Uploading is optional.

### What changed

**NavInk · v20261229.025047** fixes a case where navigation stayed on **Estimating camera** at 5120 × 2160. It adjusts how the reader samples enlarged text. Keep expanded DisplayInfo fully visible in the upper right at normal zoom. No new setting is needed.

Both readers recovered Root position, camera direction and field of view on three intact SDR screenshots in offline testing. Planetary position remained unavailable in those images. Live tracking and HDR at this resolution still need flight testing.

### Also included from FleetCrew

- **One ship, one marker.** In Options → Advanced → CnC crew, enable grouping for this session. With expanded DisplayInfo, a pilot and three fleetmates appear as **Nova +3**. Board their ship to see individual teammates on your HUD. Radar stays grouped. Unknown ship classes or unclear readings can leave separate markers. Keep local crew debug off stream.
- **Remember a fleet.** UPLINK can rejoin one open fleet on startup. Choose automatic position, game name and contact sharing separately. All start off. Quit keeps saved choices. Leave fleet clears them.
- **Follow a contact.** Right-click a marker in Command Radar and choose **Center on contact**. Zoom or orbit while following. Peripheral stardust helps show movement. Press **Home** to return.
- **Read the HUD.** Unresolved labels get gray brackets. Brief recognition gaps are less likely to flash a duplicate contact. A hollow marker after a same-system quantum exit shows a last-known or approximate position for up to 30 seconds.

Crew grouping adds fleet-specific ship matches and roles to shared positions. The raw ship and seat IDs stay on your PC.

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
- **UPLINK.** Joining stores membership on your PC and the fleet server. Circle managers can see members and callsigns even when offline. Per-fleet sharing starts off. **Share position** sends your position and callsign to the relay and selected fleet. **Game name** adds your available telemetry handle. If you opt into auto-sharing, your choices can resume with UPLINK closed on restart. Review them before collecting samples. **Leave fleet** clears the saved choices for that fleet. Position sharing can also include warp status, destination, ETA and provisional arrival fixes. If crew grouping is enabled this session, it includes fleet-specific ship matches, role and seat association. Only updated clients receive the game name. Contact sharing can send detected names and positions to the server and selected fleet. Live tracks are temporary. Membership records persist separately.
- **Research.** Optional local snapshots and game-log reading start off. A manual contribution can send selected images and, if chosen, log data to SpaceCutlet. Those files may identify players. Leave collection and uploads off for ordinary use. Never post recordings, logs, access codes or your app folder publicly.

## Support and privacy

Contact **SpaceCutlet** through [GitHub Issues](https://github.com/SpaceCutlet/Waypoint-Manager-Public/issues). Issues are public. For privacy or removal requests, ask for a private follow-up without including personal data. For a bug, include the build name, what you tried and what happened.

Bookmark [this downloads page](https://github.com/SpaceCutlet/Waypoint-Manager-Public) for updates.
