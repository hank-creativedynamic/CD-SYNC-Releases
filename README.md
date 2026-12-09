# CD SYNC downloads

CD SYNC **0.3.0** is a native Mac file explorer for SMB shares with selective file and folder syncing into **CD FILES**.

[Download the latest release](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/latest)

Requires **macOS 14 or later on Apple Silicon**.

## Get started

1. Unzip the download and move **CD SYNC.app** to Applications.
2. Open CD SYNC. The file browser opens directly; no CD SYNC account is required.
3. Existing saved shares carry over. Add or edit an SMB share and enter its SMB credentials when needed.
4. Choose your local **CD FILES** location in Settings.
5. Browse a share, then choose **Sync file** or **Sync folder**. Use Command-click or Shift-click and **Sync selected** for multiple items.

New selections preserve the share name and full relative path:

```text
SMB:    IN STEP / Show / Media / clip.mov
Local:  CD FILES / IN STEP / Show / Media / clip.mov
```

Selecting one file does not download its neighbors. **Add selected** saves choices without starting a transfer; **Sync selected** transfers only those items. **Sync all** runs every enabled saved choice. The Syncing tab lets you pause or stop individual choices without deleting either copy.

## Background workflow

Shares can mount when CD SYNC opens and reconnect after wake or network changes. Enable **Open CD SYNC at login** in Settings for startup after signing into macOS. Closing the window keeps CD SYNC in the menu bar.

Remote SMB access still requires the studio network or a connected VPN such as WiFiman. Each share’s SMB credentials and permissions control access. App accounts and the studio account service are no longer required by the browser.

## Sync behavior

Selections save on this Mac immediately and restore after restart. The first full download completes before two-way syncing starts. Matching files are checked instead of copied again; later local changes upload and remote changes download. Conflicts are preserved for review, replaced versions are archived, and deletions are not propagated.

Project files can sync alongside media. Active project locks and sync-tool bookkeeping remain excluded. Keep live shared Premiere Productions and their locks on SMB for simultaneous editing.

## Updating from 0.2.x

Saved shares, SMB Keychain credentials, the CD FILES location, and the selected editor’s previous folder choices carry over. Existing local paths stay in place. New choices use the share-name layout.

Automatic transfers pause on the first migrated launch so you can review Syncing. The original settings and legacy account-service data are retained separately.

For later updates, open **CD SYNC → Check for updates… → Install and restart**. Updates verify a signed publisher feed and archive checksum. Settings and local files remain outside the application bundle.

This development build uses an ad hoc signature and is not Apple-notarized. macOS may require Finder’s Open action or approval in Privacy & Security for a trusted download.

Source is maintained in the private [CD-SYNC repository](https://github.com/hank-creativedynamic/CD-SYNC). This public repository contains downloads, release notes, and signed update metadata.
