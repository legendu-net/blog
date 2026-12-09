---
title: Use Google Drive on Linux with Rclone
created: '2026-12-09T02:05:31.007856-08:00'
date: '2026-12-09T02:05:31.007864-08:00'
authors:
  - bendu
label: use-google-drive-on-linux-with-rclone
license: CC-BY-4.0
tags:
  - software
  - Linux
  - Google Drive
  - Rclone
  - cloud storage
  - synchronization
  - FUSE
  - systemd
  - reposcan
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

Google Drive does not provide an official desktop sync client for Linux,
and [Rclone](https://rclone.org/) + Google Drive works well as a replacement for services like Baidu Netdisk.
With `rclone mount`, you can access Google Drive directly as a local FUSE filesystem,
and optionally pair it with `rclone bisync` for active working folders.

## Useful Rclone Remote Commands

List configured remotes:

```bash
rclone listremotes
```

Rename an existing remote (for example, from `remote` to `gdrive`):

```bash
rclone config rename remote gdrive
```

## Running rclone mount in the Background

Running `rclone mount` in the foreground is only useful briefly when testing flags or watching live debug logs (`-v`).
If you close that terminal window or log out, the process dies immediately,
which can interrupt active uploads and leave a broken mountpoint.
For daily use on Linux, run it in the background using a `systemd --user` service (recommended) or the built-in `--daemon` flag.

### Option 1: `systemd --user` Service (Recommended)

A `systemd --user` service (no `sudo` required) starts the mount automatically at login,
restarts it if it crashes, and unmounts `~/gdrive` cleanly on logout or shutdown.

1. Create the user service file at `~/.config/systemd/user/rclone-gdrive.service`:

```bash
mkdir -p ~/.config/systemd/user
cat << 'EOF' > ~/.config/systemd/user/rclone-gdrive.service
[Unit]
Description=Google Drive (rclone mount)

[Service]
Type=notify
ExecStartPre=/usr/bin/mkdir -p %h/gdrive
ExecStart=/usr/bin/rclone mount gdrive: %h/gdrive \
  --vfs-cache-mode full \
  --vfs-cache-max-size 20G \
  --vfs-cache-max-age 72h \
  --dir-cache-time 24h \
  --poll-interval 30s
ExecStop=/usr/bin/fusermount3 -u %h/gdrive
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=default.target
EOF
```

2. Enable and start the service:

```bash
systemctl --user daemon-reload
systemctl --user enable --now rclone-gdrive.service
```

3. Verify that the service shows `active (running)` and that your Google Drive files appear under `~/gdrive`:

```bash
systemctl --user status rclone-gdrive.service
ls ~/gdrive
```

### Option 2: Built-In `--daemon` Flag (Quick One-Off)

If you just want to background the mount for your current session without setting up a service,
append `--daemon` instead of using a shell `&`:

```bash
rclone mount gdrive: ~/gdrive \
    --vfs-cache-mode full \
    --vfs-cache-max-size 20G \
    --vfs-cache-max-age 72h \
    --dir-cache-time 24h \
    --poll-interval 30s \
    --daemon
```

- **Why `--daemon` beats `&`:** Rclone validates the remote and waits until the FUSE filesystem is actually mounted before returning your shell prompt, whereas `&` detaches immediately and hides startup errors.
- **To unmount later:** Run `fusermount3 -u ~/gdrive` (or `fusermount -u ~/gdrive` on older distributions).

## Combining rclone mount and rclone bisync

You can run `rclone mount` and `rclone bisync` simultaneously:
pair a full-drive mount for cold/bulk storage with bidirectional sync for a small "hot" working folder.
This gives you instant local disk speed and offline access for active projects without downloading your entire cloud archive.
To avoid data conflicts or Google Drive API throttling, follow these four rules:

1. **Keep local paths completely separate:** Never run `rclone bisync` directly into the folder managed by `rclone mount` (`~/gdrive`).
   Both processes maintain their own internal state (VFS cache vs. bisync listing files), and overlapping them causes file locks, duplicate conflict files, and infinite sync loops.
   - Mount path (cold/bulk storage): `~/gdrive` -> `gdrive:`
   - Bisync path (hot/active folder): `~/Projects/hot-folder` \<-> `gdrive:Projects/hot-folder`
1. **Avoid simultaneous edits across both paths:** Because `rclone mount` caches directory listings (`--dir-cache-time`), if `bisync` pushes a new file to `gdrive:Projects/hot-folder`, your mounted folder won't see the change immediately until its directory cache expires or a poll interval elapses.
   Exclude the hot folder from your mount view using `--exclude "/Projects/hot-folder/**"` so you never edit the same file in two places at once.
1. **Use VFS caching on the mount and locking + resilient flags on bisync:**
   - For `rclone mount`, use `--vfs-cache-mode writes` (or `full` if you open large media or databases directly from the mount) so applications do not crash on non-sequential file writes.
   - For `rclone bisync`, run it via a `systemd` user timer or cron job every few minutes rather than continuously to avoid Google Drive API rate limits (`403 rateLimitExceeded`).
     Pass `--resilient` and `--recover` (and `--conflict-resolve newer` if editing from multiple machines) so an interrupted network connection does not force a manual `--resync`.
     `rclone bisync` creates a `.lck` lock file automatically (or you can wrap it with `flock`) to prevent overlapping runs.
1. **Exclude the mount from local indexers and scanners:** Configure desktop search indexers and repo-scanning tools (such as `reposcan`) to ignore `~/gdrive`, while letting them index your local `~/Projects/hot-folder`.

Example commands combining both:

```bash
# Mount (excluding the hot folder)
rclone mount gdrive: ~/gdrive \
    --vfs-cache-mode full \
    --exclude "/Projects/hot-folder/**"

# Bisync (first run only: establish the baseline)
rclone bisync ~/Projects/hot-folder gdrive:Projects/hot-folder --resync

# Bisync (subsequent runs on a timer or cron job)
rclone bisync ~/Projects/hot-folder gdrive:Projects/hot-folder \
    --resilient \
    --recover \
    --conflict-resolve newer
```

## Excluding Network and FUSE Mounts in reposcan

`reposcan` traverses any directory mounted into the local filesystem hierarchy under your configured `roots`
(such as NFS, SMB/CIFS, SSHFS, or FUSE mounts like `rclone mount`) unless explicitly excluded.
Because `reposcan` walks the directory tree using standard Go filesystem APIs rather than checking mount boundaries or device IDs,
it treats network and FUSE mounts inside `roots` like ordinary subdirectories.

### Caveats with Network and FUSE Mounts

- **Performance and I/O latency:** `reposcan` scans directories concurrently and inspects `.git` / `.jj` folders for working tree status and upstream divergence. Over a network or FUSE mount, recursive directory walks and `git status` calls can stall or dramatically slow down scans.
- **Symlinks:** If a network share is accessed via a symlink under a root directory rather than mounted directly inside `roots`, standard directory walkers generally do not follow directory symlinks into external trees.
- **Git ownership errors (`safe.directory`):** If a network share has different UID/GID ownership mappings, Git may fail with a `dubious ownership` error unless the path is added to `safe.directory` in your Git config.

### Ignoring Mount Paths via `dirIgnore`

To prevent `reposcan` from traversing a network or FUSE mount inside your `roots`,
add its path or folder pattern to `dirIgnore` in `~/.config/reposcan/config.toml`:

```toml
version = 1
roots = ["~"]
dirIgnore = [
  "**/gdrive/**",
  "**/mnt/**",
  "**/network-share/**",
]
```

## References

- [Rclone](https://rclone.org/)
- [Synchronization and Backup Solutions](#synchronization-and-backup-solutions)
- [Tools for Checking for Dirty Git Repositories](#tools-for-checking-for-dirty-git-repositories)
