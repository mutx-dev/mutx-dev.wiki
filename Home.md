# MUTX for Mac

MUTX shows what’s filling your Mac and helps you clear it. It runs locally on macOS 14 and later, on Apple silicon and Intel. No account is required.

[Download the Mac app](https://mutx.dev/download/macos) · [Try the interactive demo](https://mutx.dev/) · [Read the full guide](https://mutx.dev/docs)

## Your first cleanup

Review the suggested developer folders and choose **Scan my Mac**. Scanning leaves your files in place. Open **Storage** for a breakdown by source, or choose a level in **Cleanup**.

| Level | What it covers | What happens next |
| --- | --- | --- |
| **Sweep** | Disposable caches, logs and temporary files | **Nuke** moves eligible items to Trash immediately. **Review items…** lets you narrow the list first. |
| **Deep** | Adds idle builds, dependencies, finished worktrees and caches from closed browsers | Check the items you want to move and confirm. Browser profiles and history stay in place. |
| **MOAB** | Adds developer folders, more caches and idle worktrees | Review each choice. Whole projects need a separate GitHub check and individual selection. |

**Whole projects** are optional. Only the projects you select are checked against GitHub. Local changes, private configuration such as `.env` files, work in use and incomplete checks can prevent removal. Place a `.mutx-keep` file in a folder you want to protect.

## Apps, copies and cloud storage

In **MOAB**, choose **Apps, files & iCloud…**. This review is separate from developer cleanup. Nothing starts selected.

- **Files & iCloud** offers storage suggestions and lets you select eligible local media. Check uploads in Finder before using Remove Download. MUTX never uploads your files.
- **Copies** suggests pairs by name and size. **Compare** reads the two local files you choose. If they match, you can select the extra copy. The other file stays in place.
- **Apps** lets you review eligible idle apps and verified caches separately. Check what depends on an app before moving it.
- **AI & tools** points out shared model weights, agent data and virtual disks. Manage them in the tool that created them.

## Undo and free space

Open **Activity** to see what moved, what stayed and why. Use **Undo** to restore available items while they’re still in Trash. MUTX won’t overwrite a replacement. Emptying Trash ends Undo for those items. Files can share storage, so the change in free space can differ from the size shown.

## Pair with Bollard

MUTX shows what’s using storage. [Bollard](https://getbollard.pages.dev/) shows what’s running. Install the signed Bollard app in Applications and enable **Protect active folders with Bollard** in MUTX settings to share activity locally. MUTX also works on its own.

[Cleanup rules](https://github.com/mutx-dev/mutx-dev/blob/main/docs/tidy.md) · [Release notes](https://github.com/mutx-dev/mutx-dev/releases/latest) · [Report a problem](https://github.com/mutx-dev/mutx-dev/issues/new)
