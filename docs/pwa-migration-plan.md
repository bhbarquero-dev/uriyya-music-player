# Plan: Migrate Uriyya Music Player from Tauri to a PWA

Status: design approved; Phase 0 prototype ready in [`prototype/`](../prototype/README.md), pending results.

## Context

- **Motivation:** testing and shipping updates is hard with Tauri; on the web it is simpler.
- **Primary user:** MacBook Pro Mid 2014 (MacBookPro11,1) on macOS 11.7.10. The current Tauri app works on that Mac.
- **Browsers on that Mac (researched):**
  - **Firefox** is the only one still receiving updates.
  - Chrome, Edge, Brave, Opera, and Vivaldi are frozen at Chromium 138.
  - **Chrome 138** has the full directory access API but no longer receives security patches.
- **Consequence:** Phase 0 evaluates **two paths** for that Mac:
  1. Firefox in reduced mode.
  2. Chrome 138 used only for this app.

  Feasibility is decided in **Phase 0**.
- **Fixed requirements:**
  - Offline is essential.
  - No cloud.
  - Current playback and keyboard shortcut behavior is preserved (`docs/domain/playback.md`).
  - The library is the reference: whatever the machine or domain, the user selects the folder and everything is rebuilt.
- **Out of scope:**
  - Parallels path support (removed).
  - Metadata: the file name is still used, as today.
  - Mobile.
  - Howler (adds nothing over `AudioManager`/`Channel`).

## Decisions

| Topic | Decision |
|---|---|
| Stack | Current React + TypeScript + Vite. Not the plain JS of the original plan. |
| Browsers | Chromium with full support. Firefox and Safari in reduced mode, validated in Phase 0. |
| Song identity | `relativePath` from the library root. No persisted UUIDs. |
| Playlists | List of playlists in IndexedDB (create, rename, duplicate, delete). **Only one loaded at a time.** JSON format. |
| Saving | Automatic to IndexedDB. The "Save" button and the unsaved-changes dialog are removed. |
| Backup | `_uriyya/backup.json` inside the library, with no leading dot so Firefox can see it. |
| Backup in Chromium | Automatic write, debounced by 2 s. |
| Backup in Firefox/Safari | `storage.persist()`, an "unbacked changes" indicator, a download button, and automatic download if the browser allows it. |
| Restore on startup | IndexedDB empty and a backup exists → restore automatically. If both exist, IndexedDB wins and the app warns when the backup is newer. |
| Formats | MP3, WAV, FLAC, OGG, M4A/AAC, filtered with `canPlayType()`. Unplayable files are reported. |
| Hosting | GitHub Pages for MVP testing. |
| Legacy import | `.txt`/`.alb` with absolute paths, through cascading resolution. |

## Song Resolution (Cascade)

Applied when loading a playlist, restoring a backup, importing a `.txt`, and changing the library.

1. Exact relative path.
2. Longest path suffix match. Covers legacy `.txt` files with `C:\...` or `/Users/...` paths.
3. File name + size, only when the match is unique.
4. With no match, or an ambiguous one, the song is marked **missing**: it stays in the playlist but cannot play, like invalid songs today.

The backup stores `{ relativePath, fileName, size }` per entry to support steps 3 and 4.

## Architecture

The current layers stay. All platform access goes behind `src/abstractions`, so the PWA vs. PWA + Tauri decision stays open after Phase 0.

**New or replaced interfaces** in `src/abstractions`:
- `LibrarySource`
  - Select the folder.
  - Restore access: in Chromium with the handle stored in IndexedDB; in Firefox it reports "selection required".
  - List entries `{relativePath, size, lastModified}`.
  - `getFile(relativePath)`.
  - Read and write `_uriyya/backup.json`.
  - Implementations: `FsAccessLibrarySource` (Chromium) and `InputDirectoryLibrarySource` (`<input webkitdirectory>`, Firefox and Safari).
- `PlaylistRepository` (IndexedDB): playlist CRUD. Replaces saving in `FileService`.
- `SettingsStore` (existing): IndexedDB adapter instead of `TauriSettingsStore`.
- `BackupTarget`: writes to the folder (Chromium) or downloads (Firefox and Safari).

**Changes to existing logic:**
- `src/logic/Song.ts`:
  - `path` becomes `relativePath`.
  - `toMediaUrl()` stops using `convertFileSrc`. The URL is created at play time with `URL.createObjectURL(await source.getFile(...))` and revoked when the song changes.
  - `isValid()` and `getDisplayName()` stay.
- `src/logic/LibraryScanner.ts`: walks `LibrarySource` instead of `readDir`/`join`. **Reuses** `fileNameCollator` and the current sort order.
- `src/logic/Library.ts`: reuses `filterSongs` and its documented behavior; only the data source changes.
- `src/logic/audioFormats.ts`: extended list plus a `canPlayType` filter.
- `src/logic/AudioManager.ts` and `src/logic/Channel.ts`: **reused with no behavior change** (6 s fade, 2 channels). Only the `src` origin changes.
- `src/logic/FileService.ts`: reduced to `.txt`/`.alb` import.
- `src/logic/ParallelsPathResolver.ts` and the Tauri adapters are removed, unless Phase 0 decides to keep Tauri.
- `src/App.tsx` and `src/components/sidebar/library/LibrarySongItem.tsx`:
  - Remove `getCurrentWindow`, `revealItemInDir`, and `message`.
  - Replace the native dialog with the existing `ConfirmDialog` or an in-app notice.
  - Remove "Show in file explorer", which does not exist on the web.
- Hooks: `usePlaylistState` drops unsaved-change tracking. Add a hook for the playlist list and one for backup status (`useBackupStatus`).

**PWA:** `manifest.webmanifest`, a cache-first service worker for versioned assets, and an "update available" notice. Music is never cached. `vite-plugin-pwa` will be evaluated; as a new dependency it must be justified in Phase 1.

## Phases

### Phase 0: Minimal Test on the Primary User's Mac

- **What:** a single static HTML page (no React, no build) with a small service worker, in [`prototype/`](../prototype/README.md).
- **Estimated effort:** under 1 hour of testing.
- **Goal:** answer only what can rule out a path.

**No HTTPS hosting needed.** The page is served on the same Mac at `http://localhost`, which browsers treat as a secure context, so the service worker and the directory access API work.
- Server, from `prototype/`: `ruby -run -e httpd . -p 8000`. Ruby ships with Big Sur.
- Opening it from another machine by IP (`http://192.168...`) does **not** work.

**Firefox:**
1. Select the real library with `webkitdirectory`. Measure listing time, note any prompt, and check whether `_uriyya/backup.json` is visible.
2. Play a file from the list through an object URL.
3. Download the backup 3 times in a row without clicking. Note whether the browser blocks, asks, or names the files `(1)`.
4. Stop the server and reload. The page must open from the service worker.

**Chrome 138**, with the same page:
1. Select the folder with `showDirectoryPicker`.
2. Write `_uriyya/backup.json`.
3. Quit Chrome, reopen it, and check whether access is restored without selecting the folder again.

**Moved to Phase 1, since they cannot rule out a path:** crossfade (already proven with `HTMLAudioElement`), `canPlayType` per format, and `storage.persist()`.

**Partial results (Windows dry run, 2026-12-01):**

| Test | Firefox | Chrome (current, not 138) |
|---|---|---|
| Select folder | ✅ Fast, but **shows a confirmation prompt** (to accept every session) | ✅ |
| See `_uriyya/backup.json` | ✅ Automatic restore is viable | ✅ Writes it |
| Play | ✅ | ✅ |
| Automatic downloads | ✅ **All without prompting**, but `uriyya-backup(1).json`, `(2)`... pile up in Downloads | n/a |
| Offline | ✅ Opens with the server stopped | Not tested |
| Restore access | n/a | ✅ `granted` without prompting; 190 songs scanned in 67 ms |

**Design implications:**
- **Firefox backup:** automatic download works, but files must not pile up.
  - Download only when there are unbacked changes, with a long debounce or when editing pauses, not on every change.
  - Timestamped file name (`uriyya-backup-YYYYMMDD-HHMM.json`).
  - On restore, let the user pick the most recent backup.
- **Known limitation:** in Firefox the backup lands in Downloads, not in the library. Moving it to another machine requires copying it into `_uriyya/` by hand; the app can explain this.
- **To confirm on the Mac:** whether Chrome 138 restores access after **fully quitting Chrome** (Cmd+Q). It is unclear whether Chrome was fully closed in the Windows run.

**Pending:** repeat everything on the 2014 Mac with Firefox and Chrome 138.

**Outcome:** the user picks one of these for that Mac:
- Firefox in reduced mode.
- Chrome 138 used only for the app.
- Keep Tauri there (PWA + Tauri sharing the same adapters).

### Phase 1: Abstractions and Library

Implement `LibrarySource`, relative-path `Song`, the catalog cached in IndexedDB, the extended formats, and playback through object URLs. The app keeps working end to end.

### Phase 2: Playlists

- `PlaylistRepository`, the playlist panel (one loaded at a time), and automatic saving.
- `.txt`/`.alb` import through the cascade.
- Missing-song reporting.

### Phase 3: Backup and Restore

- `BackupTarget` per browser and a status indicator (up to date / pending / permission required / error).
- Restore rule on startup.
- Manual export and import.

### Phase 4: PWA and Deployment

Manifest, service worker, update notice, and GitHub Pages deployment from `cd.yml`.

### Phase 5: Cleanup

- Remove `src-tauri`, the `@tauri-apps/*` dependencies, `cargo audit`, and the Tauri jobs in `ci.yml`, `cd.yml`, and `release.yml`, unless Tauri is kept.
- Update `README.md`, `docs/constitution.md`, `docs/architecture.md`, `docs/domain/*.md`, and `CLAUDE.md`.

## Risks

- **Existing tests:** removing Parallels support, manual saving, and the Tauri mocks requires changing or deleting existing tests (`test/logic/ParallelsPathResolver.test.ts`, `test/logic/FileService.test.ts`, `test/hooks/useMusicPlayer.persistence.test.ts`, among others). Per `CLAUDE.md`, each change needs approval first.
- **Firefox on that Mac:** the folder must be selected every session, and the backup is not written to the library automatically. If Phase 0 shows this is too cumbersome, the solid alternative is keeping Tauri.
- **Domain change:** IndexedDB and permissions are lost, then recovered from the folder and `_uriyya/backup.json`. GitHub Pages is fine for the MVP, but the final domain should be fixed before real use.
- **Chrome 138 on macOS 11:** receives no security patches. Use it only for Uriyya, never for browsing. macOS 11 itself has received no patches since 2023.
- **Firefox may drop Big Sur** in the future. No date has been announced.

## Verification

- Every phase: `pnpm lint`, `pnpm exec tsc --noEmit`, and `pnpm test`.
- New tests, written test-first:
  - Resolution cascade, including the ambiguous case.
  - Restore rule.
  - Backup debounce.
  - `canPlayType` filter.
  - Both `LibrarySource` implementations with test doubles.
- `pnpm test:e2e` with Playwright in Chromium and Firefox, with a simulated `LibrarySource`:
  - Select a library, create and edit a playlist, play with the `P`/`Space`/`S`/arrow shortcuts, reload, and verify persistence.
- Manual, on the primary user's Mac with Firefox:
  - Open with no network after the first visit.
  - Restore from `_uriyya/backup.json` in a clean profile.
  - Import a real `.txt`.
