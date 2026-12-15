# MUTX for Mac

MUTX shows what’s taking up space on your Mac and helps you clear files you no longer need. It runs locally, with no account or subscription.

[Download for Mac](https://mutx.dev/download/macos) · [Cleanup rules](https://github.com/mutx-dev/mutx-dev/blob/main/docs/tidy.md) · [Release notes](https://github.com/mutx-dev/mutx-dev/releases/latest)

## Start with storage

1. Open **Storage** to see which folders use the most space. Look at growth over time to find the ones that keep filling up.
2. Review the files MUTX found. Old builds, caches, logs, temporary files and idle worktrees can take up space long after a project is done.
3. Choose what to move. MUTX checks for active work and file changes again before cleanup.
4. Open **Activity** to see what moved and restore available items. Files in Trash still occupy space. Emptying Trash ends Undo for those items.

## Keep a folder

Place a `.mutx-keep` file inside a folder to exclude it from cleanup. Use this for project files, original work or anything you want to keep locally.

## Pair with Bollard

**MUTX shows what’s taking up space. [Bollard](https://getbollard.pages.dev/) shows what’s running.** If a development server is still using a project, Bollard can flag its folders so MUTX skips them.

Install Bollard in Applications and enable the Bollard connection in MUTX settings. The two apps share active folder information locally. MUTX also works on its own.

## Get help

MUTX requires macOS 14 or later. Worktree cleanup requires Git 2.43 or later. To [report an issue](https://github.com/mutx-dev/mutx-dev/issues/new), include the MUTX and macOS versions and remove private paths from screenshots.
