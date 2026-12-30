# Waypoint Manager

**NativeCaptures · Windows x64 · Free public beta**

Place a waypoint in Star Citizen and see its bearing as you turn your head. Waypoint Manager reads the visible game window on your PC, draws markers and offers a radar view. You stay in control of the ship.

> **Before you fly**

> This is an independent community project, neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Review of compliance with [RSI's rules](https://robertsspaceindustries.com/en/tos) is ongoing. The app is unsigned. For this beta, we recommend solo navigation with automatic SID lookup, fleet sharing and Pathfinder uploads off. Read the data notes below before running the app.

<!-- latest-build -->
## Download NativeCaptures

**[Download the Windows x64 ZIP · 130 MB](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261230-060716z-29de448799b8/Waypoint-Manager-x64.zip)**

[Release notes](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/tag/windows-20261230-060716z-29de448799b8) · [SHA-256 file](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261230-060716z-29de448799b8/Waypoint-Manager-x64.zip.sha256) · [Optional flight checklist](https://github.com/SpaceCutlet/Waypoint-Manager-Public/releases/download/windows-20261230-060716z-29de448799b8/FleetContacts-Flight-Check.txt)

Version **20261230.060528** · Build `windows-20261230-060716z-29de448799b8`

ZIP SHA-256 `29de448799b8415150bde64de99281142ad3406d0d8baf312210fabe43b838e3`

### What changed

**Manual navigation recordings and contact snapshots now keep the original HDR or SDR pixels before OCR resizing.** This helps us train OCR across different resolutions and font sizes. The live OCR model is unchanged and flight performance still needs verification.

- **Manual navigation** saves up to 21 samples of the upper-right DisplayInfo area. The separate playback video is SDR and can be scaled.
- **Contact snapshots** can include original images of names and distances. The 8-bit image you see in review is a separate preview.
- Both include game resolution and available saved Star Citizen HDR settings. Unsaved changes can differ. The settings file stays on your PC. Larger samples can increase storage and upload size.

**Volunteers must opt in again.** If the old version is sharing, choose **Turn off** there before switching. In the new version, open **Options → General → Pathfinder Program** and connect this PC if needed. Read the data notes below before enabling **GIGASHAREMAXXING**. Connecting alone starts no capture or upload.

- **Fleet positions.** Fleet/7 shows pilots on your shard by default. To include other and unknown shards, select **Receive across shards** for that fleet. Clients older than Fleet/7 can connect but cannot receive fleet positions.
- **Orgmates.** Open **Contacts → Org Control** to manage organization IDs. Automatic matching can highlight orgmates with pink diamonds. It requires the separate, optional RSI lookup described below.
- **Storage.** Manual recordings stay on your PC until you remove them. Use **Review & send → Clean up sent files** to review eligible copies and confirm removal. The app removes new automatic recordings locally after the server confirms receipt. Unconfirmed files can stay local.

### Included instructions

Read **START HERE.txt** in the ZIP for current controls, privacy and Pathfinder. Some bundled text still uses the **FlightLink** name. Earlier sharing choices cannot enable the new automatic format. The [Pilot Guide · PDF](https://raw.githubusercontent.com/SpaceCutlet/Waypoint-Manager-Public/83bb3d4df9b45815482ab6062abcaa847ca4a5e8/guides/windows-20261228-201143z-badf7812bc5c/Waypoint-Manager-Pilot-Guide.pdf) covers setup, navigation, contacts and radar. Some controls predate this update.

<!-- /latest-build -->

## First flight

1. Download **Waypoint-Manager-x64.zip** above. GitHub's automatic source archives contain the documentation. In PowerShell, run `Get-FileHash .\Waypoint-Manager-x64.zip` in your download folder and compare it with the SHA-256 above. Stop if it differs.
2. Close any earlier version. Extract the entire ZIP into a **new writable folder**. Keep the old folder for your saves and rollback. Check the sharing choice in any older copy before using it again. Read `START HERE.txt` and the data notes below.
3. Open **Waypoint Manager.exe**. In the cockpit, enable expanded DisplayInfo and return to normal zoom. If alignment stalls after loading, choose **Align** or **Realign** once and hold the view steady.
4. Try a nearby waypoint. Markers are estimates and can disappear when text is obscured. Check your instruments before acting on a marker.

## Capture mode

In **Options → General → Capture mode**, choose **Adaptive HDR** for an HDR game or **SDR** for an SDR game. Auto follows Windows HDR on the game display. General sets both readers. Advanced lets you check the active format and override each reader separately. Finish placement before switching.

If **Waiting for DisplayInfo** persists, clear the upper right and check CamDir, FOV and Root Pos against a darker background. For **Normal zoom required**, close the map or mobiGlas and restore the usual cockpit view before aligning.

## What stays local and what can leave your PC

- **Navigation and contacts.** The app reads the game window locally. Contact reading starts on. Waypoints and ordinary settings live in the extracted folder. Optional game telemetry uses your local connection. Keep passphrases private.
- **SID lookup.** Off by default. If enabled, recognized contact handles, including possible misreads, and your available live telemetry handle can go to RSI’s public site. RSI permission remains unconfirmed. Pathfinder never turns this lookup on.
- **UPLINK.** Joining stores membership on your PC and the fleet server and sends a fleet-specific shard comparison value even if you keep your position private. Circle managers can see members and callsigns offline. Outgoing position, game name, crew information and contact sharing start off for new fleets. Check **Custom Sharing Settings** before rejoining. Shared data can include destinations, estimated arrivals, ship matches, roles, names and locations. A saved startup fleet can reconnect on launch. **Leave fleet** disconnects and suspends startup. Turn sharing off to revoke saved choices.
- **Pathfinder access.** Optional enrollment creates a sender key protected by Windows for this account. No game login is required. Access lasts 30 days and can renew during use. **Manage pilot access…** lets you renew or revoke access. **Forget on this PC** removes the local key only. Access, receipts, the automatic sharing choice and default recordings live under this Windows account and can persist across upgrades.
- **Manual contributions.** You choose what to send to SpaceCutlet. A game-window clip can show chat, names and locations. Manual video is SDR and may be scaled even when original HUD crops are HDR. It includes timing, tracking failures, up to 21 original DisplayInfo samples, display and capture diagnostics, and any note you add. Uncheck name recognition to limit analysis to navigation. This does not blur the video. Contact snapshots can contain original name and distance images and readings. New clips and snapshots include available saved game HDR settings covering HDR on or off, reference white and peak brightness. Sanitized spelling matches are optional.
- **GIGASHAREMAXXING.** Off by default. Ticking the acknowledgment and choosing **SWARM IT!** enables automatic capture and uploads on each launch until you select **Turn off** in Pathfinder. Three seconds of failed readings before a first fix, or about a second of lost tracking after a fix, can trigger a report. Focus changes and known travel are excluded.
- **Automatic navigation data.** Up to ten seconds of sampled upper-right DisplayInfo crops can show names or chat. Samples retain their original pixels before OCR resizing. HDR stays HDR and SDR stays SDR. Reports include timing, resolution, Windows HDR status and saved Star Citizen HDR settings when available, including HDR on/off, reference white and peak brightness. Unsaved changes can differ. Capture can affect performance and high-resolution uploads can be larger.
- **Automatic contact data.** The same opt-in temporarily enables contact reading and local spelling checks to send original HDR or SDR label images, names, distances, sanitized matches and available saved game HDR settings. Automatic reports exclude full-window video, audio, raw game logs and manual notes.
- **After sending.** Confirmed automatic copies can be removed from your PC before review. Workbench keeps verified originals and accepted data for review. The receiver can reclaim matching payloads after verified owner retrieval and retains delivery receipts. Turning sharing off or revoking access does not recall contributions. Never post recordings, logs, access codes or your app folder publicly.

## Support and privacy

Contact **SpaceCutlet** through [GitHub Issues](https://github.com/SpaceCutlet/Waypoint-Manager-Public/issues). Issues are public. For privacy or removal requests, ask for a private follow-up without including personal data. For a bug, include the build name, what you tried and what happened.

Bookmark [this downloads page](https://github.com/SpaceCutlet/Waypoint-Manager-Public) for updates.
