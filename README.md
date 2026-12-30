# BXW-6.5.5-Photon

A native iOS/Theos overlay prototype for Block City Wars **6.5.5** (bundle ID
`com.dollaz.dfxms`, ARM64, IL2CPP).

## Included

- Three-finger, one-tap gesture toggles the overlay.
- Reads the current Photon room's other-player list and displays player IDs/names.
- Refreshes the room list once per second.
- Enables the kick control only when Photon reports that the local client is
  the Master Client.
- Re-checks room membership, Master Client status, and target presence immediately
  before calling the game's existing `PhotonNetwork.CloseConnection` method.
- Uses a simultaneous, non-cancelling gesture recognizer so ordinary game touches
  are not deliberately cancelled.

## Build

The GitHub Actions workflow **Build BXW 6.5.5 Kick Menu** builds an ARM64 Theos
tweak and uploads a `KickMenu.dylib` artifact.

A successful dylib build is **not** a repackaged IPA. To install it, it still needs
to be injected into the target app and signed appropriately. This repository does
not contain the game's IPA or signing credentials, and the workflow does not
modify or redistribute the IPA.

## Important compatibility note

This project uses IL2CPP runtime reflection and assumptions about IL2CPP object
layout. Those assumptions must be validated on the exact 6.5.5 binary. A green
compiler result alone does not prove the menu works in-game. Check the Actions
artifact and test on a copy of the app. The kick call is intentionally limited to
Photon's normal Master Client permission path; there is no authority bypass.

## Target details

- App version: 6.5.5
- Bundle ID: `com.dollaz.dfxms`
- Executable architecture: ARM64
- Runtime: IL2CPP
