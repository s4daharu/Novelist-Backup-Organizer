# Novelist Backup Organizer

Novelist Backup Organizer inspects ZIP archives of Novelist backups in your
browser. It groups recognized `.nov` and `.nov.txt` files by series title and
lets you download individual backups or make a new ZIP from selected files.

[Open Novelist Backup Organizer](https://novelist-backup-organizer.vercel.app/)

## Find and extract a backup

1. Open a ZIP containing your backups. Recognized Novelist files are grouped
   into series; other supported archive entries appear separately.
2. Search by name or description, filter by folder, and sort files by date.
   **Select Newest** or **Select Oldest** picks one backup per series.
3. Download a single file or use **Download Selected**. Turn on
   **Preserve folder structure** if you want the new ZIP to keep the source
   paths.

The archive is processed in your browser; the original ZIP is unchanged.
Open only archives from sources you trust, and keep your original backup.

## Run locally

This is a single-file web app. Open [`index.html`](index.html) in a modern
browser. There is no build step; the page needs an internet connection to load
JSZip from its CDN.

No license file is included in this repository.
