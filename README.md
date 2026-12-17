# CD SYNC downloads

CD SYNC **0.5.2** browses SMB shares and syncs the files or folders you choose into **CD FILES**. No CD SYNC account is required. The interface uses the CD collection logo’s midnight-blue, cyan, green, violet and pink palette.

[Latest downloads](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/latest)

| Computer | Download |
| --- | --- |
| Apple Silicon Mac, macOS 14+ | [Native Mac app](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/download/v0.5.2/CD-SYNC-0.5.2-mac.zip) |
| Intel Mac, macOS 14+ | [Portable Intel Mac app](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/download/v0.5.2/CD-SYNC-0.5.2-mac-portable-x64.zip) |
| Windows 10/11, x64 | [Windows app](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/download/v0.5.2/CD-SYNC-0.5.2-windows-x64.zip) |
| Linux desktop, x64, glibc 2.34+ | [Linux app](https://github.com/hank-creativedynamic/CD-SYNC-Releases/releases/download/v0.5.2/CD-SYNC-0.5.2-linux-x64.tar.gz) |

Extract the entire archive before opening the application. Keep the extracted contents together. Python is bundled in the portable apps. Windows, Linux and the portable Intel Mac version are previews: each package has automated filesystem checks and a packaged GUI startup check on its operating system; live studio SMB and WiFiman field testing on Windows/Linux is still needed.

## Browse, mount and sync

1. On Mac, move the app to Applications. On Windows/Linux, move the extracted folder to a permanent location.
2. Open **Network computers** to find computers advertising SMB or workstation services. Use **Add by address** for a computer hidden by discovery, a firewall or another subnet.
3. Add the desired shared folder and supply its SMB credentials. Enable mounting when CD SYNC starts. In Settings, enable login launch to connect shares after signing into the computer.
4. Choose the local **CD FILES** location, browse a share, and choose **Sync file**, **Sync folder** or **Sync selected**. Use Command-click on Mac, Control-click on Windows/Linux, or Shift-click for several items.
5. Review saved choices in **Syncing**. Automatic syncing is optional.

New choices mirror the share name and full path:

```text
SMB:    IN STEP / Show / Media / clip.mov
Local:  CD FILES / IN STEP / Show / Media / clip.mov
```

One file does not select its siblings. Choices save immediately and return after restarting. Older Mac choices retain their original paths until you choose **Use existing share folders** in **Syncing**. This validates eligible existing share folders, backs up settings and history, and switches those choices to their share-prefixed paths. It does not move or delete media or old root folders.

**Priority sync** safely interrupts the current scan or copy, runs the latest chosen file or folder first, then resumes displaced work. A priority file inside a selected folder gets an exact-file job. An incomplete file may restart; priority uses the available network and storage speed. Priority works for both uploads and downloads in **Two-way sync**, subject to the same conflict checks. **Pause sync** clears queued work.

**Priority upload…** beside **CD FILES** accepts a local file or folder inside your configured CD FILES workspace, including items not yet on SMB. Review the source, share and full matching destination path, then choose **Upload first**. Native Mac also offers **Sync → Priority upload local item…** and **Command-Shift-U**. The action creates missing SMB files, verifies and skips matching copies, and preserves different existing SMB copies as conflicts. It never downloads or deletes files or adds a permanent selection. It can explicitly send new local media beneath an adopted project while keeping that project’s ordinary protection in place. Other queued work resumes after the upload. Items outside CD FILES, whole share roots, links and excluded bookkeeping are rejected.

Remote studio access still needs the studio network or a connected VPN such as WiFiman. Discovery lists advertised, reachable computers rather than every device across every network. SMB permissions control access.

## Indexed filename search

Press **Command-F** on Mac or **Ctrl-F** on Windows/Linux and type part of a filename. Search nested folders in **This Share**, **This Folder**, or **All Shares**. Use `trailer *.mov`, a `"quoted phrase"`, or `ext:mov;mp4`; file-type filters and full-path matching help narrow results. Every result shows its complete share and path, with actions to open its location, sync the exact file or folder, or request priority sync.

The first background crawl must discover the names before they can all be found. After that, searches use a persistent local filename index instead of scanning SMB for every keystroke. Cached names remain searchable offline; reconnect the share before opening or syncing a result. Index refresh/pause controls are beside search, and priority sync pauses indexing automatically. Interrupted passes save folder checkpoints and resume unfinished folders after reopening or reconnecting. Completed shares retain their refresh schedule; periodic metadata checks discover changes. Inaccessible user folders retry separately while healthy folders continue refreshing. Cached names from 0.5.0 are kept, but its unsaved traversal position requires one new checkpointed pass. Newly changed names may need a refresh to appear.

## File protection

For a new empty destination, the first download finishes before two-way syncing begins. When adopting existing share folders, matching files are freshly verified without recopying; differing copies and local-only files remain protected for review. Missing files may download. This first verification reads file contents and can take time on large libraries. Later verified changes can travel both ways. Conflicts are preserved for review, previous destination versions are archived in `.cdsync-history`, and deletions are not propagated.

Project files can sync alongside media. Active project locks and sync bookkeeping stay excluded. Keep a live Premiere Production and its locks on SMB for simultaneous editing; local file syncing does not provide shared project locking.

## Platform notes and updates

Linux needs a graphical desktop, Qt/XCB runtime libraries, GVFS SMB support (often `gvfs-backends` and `gvfs-fuse`) and an unlocked Secret Service desktop keyring. Alternatively, `cifs-utils` and polkit support an explicitly approved mount. Background reconnect does not open administrator prompts. A share already mounted in the desktop file manager can also be used. See the included README for details.

The native Mac app retains its signed **Check for updates → Install and restart** workflow. Portable packages use **Help → Check for updates** to open the download page; quit the app before replacing its installation. The Intel Mac portable app has separate settings and sync history, and starts automatic syncing paused when importing native selections. Run one app against a workspace at a time.

The Mac development builds use ad hoc signatures and are not Apple-notarized. Settings, credentials and local files are stored outside the app bundle. Credentials, runtime account databases and private keys are excluded from downloads.

Source is maintained in the private [CD-SYNC repository](https://github.com/hank-creativedynamic/CD-SYNC). This public repository contains downloads, release notes and signed native Mac update metadata.
