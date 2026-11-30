# CD SYNC downloads

CD SYNC is a macOS utility for automatic SMB mounting, centrally assigned editor folders, and two-way media syncing in a local **CD FILES** workspace.

[Download the latest release](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/latest)

Requires **macOS 14 or later on Apple Silicon**. Move **CD SYNC.app** into Applications before configuring login launch.

## Studio accounts

Sign in using the studio server address, username, and password supplied by **hank**, the owner. No email address is required. Only the owner creates editor accounts and manages assignments. The studio account service must be set up separately on its chosen host; no default password is included in the app.

## In-app updates

Open **CD SYNC → Check for updates…**, then choose **Install updates** when a newer release is available. Updates use a signed publisher feed and a verified application download. Keep the app in a location your macOS account can update.

If you use a version without in-app updates, install this version manually once. Your local media and account-service data are separate from the application bundle.

## Editing workflow

Keep the Premiere Production and its project locks live on SMB. CD SYNC syncs assigned media locally. The initial download completes before two-way syncing starts; conflicting edits are preserved for review. Deletions are not propagated.

This development build has an ad hoc signature and is not Apple-notarized. For a trusted download, macOS may require Finder’s Open action or approval in Privacy & Security. Live NAS and Premiere performance should be validated on your studio’s machines and storage.

Application and account-service source are kept in the private [CD-SYNC repository](https://github.com/hank-creativedynamic/CD-SYNC). This public repository contains downloads, release notes, and signed update metadata. It contains no account database, password, session token, or private signing key.
