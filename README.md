# CD SYNC downloads

CD SYNC is a macOS utility for automatic SMB mounting, centrally assigned editor folders, and two-way media syncing in a local **CD FILES** workspace.

[Download the latest release](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/latest)

Requires **macOS 14 or later on Apple Silicon**. Move **CD SYNC.app** into Applications before configuring login launch.

## Editor setup

CD SYNC 0.2.8 includes the studio connection and verifies the studio certificate inside the app. No separate certificate installer or macOS certificate-trust change is needed. Version 0.2.8 fixes the secure-connection error on Macs without previous studio certificate trust; replace earlier versions before signing in for the first time.

1. Download and open CD SYNC.
2. Connect WiFiman Desktop to the studio.
3. Sign in with the username and password supplied by **hank**.
4. Enter your own SMB credentials for the assigned shares, choose a local CD FILES location, and start syncing.

The studio address is already configured. Advanced connection settings remain available for the administrator. No email address is required. Short passwords are accepted without uppercase, number, or symbol requirements. Only the owner creates editor accounts and manages assignments. No account password or private certificate key is included in the app.

The studio account host and media storage must be online and reachable through WiFiman. The account service is managed separately from the editor app.

## In-app updates

Open **CD SYNC → Check for updates…**, then choose **Install and restart** when a newer release is available. Updates use a signed publisher feed and a verified application download. Keep the app in a location your macOS account can update.

If you use a version without in-app updates, install the latest version manually once. Local media and account-service data are separate from the application bundle.

## Assignment backups

Assignment changes save automatically to the studio and the selected SMB backup. Changes made while disconnected are kept on the owner’s Mac and retried after reconnection. The Assignments page shows when both saves are complete.

## Editing workflow

Keep the Premiere Production and its project locks live on SMB. CD SYNC syncs assigned media locally. The initial download completes before two-way syncing starts; conflicting edits are preserved for review. Deletions are not propagated.

This development build has an ad hoc signature and is not Apple-notarized. For a trusted download, macOS may require Finder’s Open action or approval in Privacy & Security. Live NAS and Premiere performance should be validated on the studio’s machines and storage.

Application and account-service source are kept in the private [CD-SYNC repository](https://github.com/hank-creativedynamic/CD-SYNC). This public repository contains downloads, release notes, and signed update metadata. It contains no account database, password, session token, or private signing key.
