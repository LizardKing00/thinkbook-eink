# thinkbook-eink

A Linux driver and CLI toolkit for the E-ink lid display on the **Lenovo ThinkBook Plus Gen 1 (20TG)**.

As far as I know, this is the first working open-source Linux driver for this hardware. Lenovo only ever released a Windows driver, and the display has no official Linux support.

---

## How it was discovered

Running `lsusb` revealed:

```
Bus 001 Device 005: ID 048d:8951 Integrated Technology Express, Inc. ITE T-CON
```

The **ITE IT8951** is a well-documented E-ink timing controller also used in Waveshare's Raspberry Pi E-ink displays. It communicates over USB using custom SCSI commands wrapped in standard USB Bulk Transfer (Command Block Wrapper / Command Status Wrapper protocol).

The vendor ID `048d` and product ID `8951` are hardcoded in the IT8951's USB descriptor. Once identified, it was possible to use an existing Rust library ([rust-it8951](https://github.com/faassen/rust-it8951)) to probe the device — and it responded immediately with the correct resolution (1920x1080) and firmware information. The protocol is fully compatible out of the box.

---

## Hardware compatibility

| Model | Status |
|-------|--------|
| ThinkBook Plus Gen 1 (20TG) | Confirmed working |
| ThinkBook Plus Gen 2 | Unknown — uses different hardware, may work |
| ThinkBook Plus Gen 4 | See [Tinta4Plus](https://github.com/nickcoutsos/thinkbook-eink) |

The display controller reports:
- Resolution: **1920x1080**
- Controller: **ITE IT8951**
- USB endpoints: `0x81` (IN), `0x02` (OUT)
- Standard commands: 12, Extended commands: 44

---

## Requirements

- Ubuntu/Debian-based Linux (tested on Ubuntu 25.10)
- Rust toolchain (`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`)
- Build tools (`sudo apt install build-essential`)
- Fonts for `eink-clock` and `eink-server` (`sudo apt install fonts-ubuntu` or `fonts-dejavu`)
- Optional: Docker CLI access for `eink-server`'s `docker` widget, Nextcloud update checks and backup box (the service user must be in the `docker` group)

---

## Installation

```bash
git clone https://github.com/LizardKing00/thinkbook-eink.git
cd thinkbook-eink
bash install.sh
```

Then **log out and back in** for the udev group change to take effect. After that all commands work without sudo.

`install.sh` doesn't create a config file. Everything works on defaults, but to change settings (see [Configuration](#configuration)), create one from the example. It's readable by the `plugdev` group, so the tools can load it without root:

```bash
sudo install -d /etc/thinkbook-eink
sudo install -m 640 -o root -g plugdev server.toml.example /etc/thinkbook-eink/server.toml
sudo nano /etc/thinkbook-eink/server.toml
```

To run `eink-server` automatically on boot, install it as a systemd service (run from the repo directory):

```bash
# Copy and edit the service file (replace REPLACE_ME_WITH_YOUR_USERNAME)
sudo cp systemd/eink-server.service /etc/systemd/system/
sudo nano /etc/systemd/system/eink-server.service

sudo systemctl daemon-reload
sudo systemctl enable --now eink-server
```

To update `eink-server` after pulling changes, rebuild and stop the service before copying. The OS refuses to overwrite a running executable. Run this from the repo directory, because the `target/` path is relative:

```bash
git pull
cargo build --release
sudo systemctl stop eink-server
sudo cp target/release/eink-server /usr/local/bin/eink-server
sudo systemctl start eink-server
```

---

## Usage

### Set a static image on the lid display

```bash
setbackside ~/Pictures/photo.jpg
setbackside ~/Pictures/wallpaper.png
```

Accepts any format supported by the `image` crate: JPEG, PNG, BMP, WebP, TIFF. The image is automatically resized, cropped, and converted to greyscale to fit the 1920x1080 display.

### Live clock

```bash
eink-clock
```

Displays a large HH:MM clock with the current date, updating every minute. Press Ctrl+C to stop (the last rendered clock face remains on screen — E-ink is non-volatile).

Rough layout (1920x1080 E-ink):

```
+----------------------------------------------------------+
|                                                          |
|                         23:41                            |
|                                                          |
|                       2026-03-04                         |
|                                                          |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

### Server dashboard (system stats)

```bash
eink-server
```

Shows a full-screen “server dashboard” with:

- **Header**: `SYS://NEXTCLOUD-NODE` label, current time and date
- **Status bar (row 1)**: Nextcloud online/offline state, NC version, latency, system uptime
- **Status bar (row 2)**: Active Nextcloud users (last 5 min / 1 hour / 24 hours), update alerts
- **Update alerts**: Warning when Nextcloud app updates or a core update are available (shown with ⚠ symbol)
- **Stats row**: RAM usage, root disk usage, CPU load, CPU temperature
- **Backup box**: optional fifth box in the stats row for a Nextcloud AIO BorgBackup drive. It shows the age of the newest backup, whether the drive is mounted and healthy, free space and the next scheduled run. Only shown when `backup_mount` is set (see [Backup status](#backup-status))
- **Graphs**: upload/download network history, on a shared scale
- **Nextcloud detail panel**: PHP/database version, registered user count, file count, share breakdown, free space — pulled from the same serverinfo call used for active users, so it's free once you've already set up `nextcloud_token`
- **Service widget panel**: optional, rotates every ~5 minutes through whichever services you enable in `enabled_widgets` (see [Configuration](#configuration)). If you enable none, the panel shows `NO WIDGETS ENABLED` and nothing runs
- **Footer**: Nextcloud URL, config file path, project link

The dashboard **updates once per minute**.

To minimise E‑ink ghosting while keeping updates reliable:

- On each refresh `eink-server` first draws a **GC16 clear frame** to scrub previous content (white in dark theme, black in light theme).
- It then renders the new dashboard frame in **DU mode**, which matches the behaviour of `eink-clock` for fast, low-flicker updates.

This means you may see a brief flash once per minute, but the resulting image is much clearer and does not accumulate previous images (for example, after using `setbackside` to show a photo).

Rough layout (simplified ASCII preview). The `// BACKUP` box only appears when `backup_mount` is set. Without it, RAM, DISK, CPU and TEMP share the row:

```
+----------------------------------------------------------------------------------------+
| SYS://NEXTCLOUD-NODE                                                             10:32 |
|                                                                             04.03.2026 |
|----------------------------------------------------------------------------------------|
| [ NEXTCLOUD: ONLINE ]   NC VER: 33.0.5   LATENCY: 42MS               UPTIME: 2D 4H 13M |
| USERS: 1/3/5 (5M/1H/24H)   ⚠ 3 APP UPDATES PENDING   ⚠ CORE UPDATE PENDING             |
|----------------------------------------------------------------------------------------|
| // RAM          | // DISK         | // CPU          | // TEMP         | // BACKUP      |
|      8.8GB      |      83.4GB     |        2%       |       55°C      |     5H AGO     |
|     / 14.8GB    |    / 230.7GB    |                 |     CPU TEMP    | DRIVE MOUNTED  |
|                 |                 |                 |                 |   1.7TB FREE   |
|     60% USED    |     36% USED    |       LOAD      |                 | NEXT RUN 03:00 |
|----------------------------------------------------------------------------------------|
| // UPLOAD                     TX: 1.2 MB/S | // DOWNLOAD                  RX: 3.4 MB/S |
|  [ upload graph, shared scale ]            |  [ download graph, shared scale ]         |
|                                    TIME -> |                                   TIME -> |
|           TX MB/S (LAST 60 MIN)            |           RX MB/S (LAST 60 MIN)           |
|----------------------------------------------------------------------------------------|
| // NEXTCLOUD                         | // SERVICES                 * DOCKER  o FIREFLY |
|  PHP 8.3.1 / PGSQL 18.4              |                                                 |
|  USERS: 3 REGISTERED                 |              24 CONTAINERS RUNNING              |
|  FILES: 14.7K                        |                                                 |
|  SHARES: 6 USR / 0 GRP / 0 LINK      | 0 STOPPED                                       |
|  FREE SPACE: 132.6GB                 |                                                 |
|--------------------------------------|                                                 |
| NEXTCLOUD URL: cloud.example.com     |        DOCKER (1/2) - NEXT: FIREFLY IN 5M       |
| CFG: /etc/thinkbook-eink/server.toml |                                                 |
|----------------------------------------------------------------------------------------|
| THINKBOOK-EINK // GITHUB.COM/LIZARDKING00/THINKBOOK-EINK                   SYS:NOMINAL |
+----------------------------------------------------------------------------------------+
```

### Display info

```bash
eink-info
```

Prints hardware and firmware information:

```
Vendor:    Generic
Product:   Storage RamDisc
Revision:  1.00
Resolution: 1920x1080
Firmware:  v65538
```

---

## Display modes

The main IT8951 refresh modes (`thinkbook_eink::Mode`, re-exported from rust-it8951, which also has `GL16`, `GLR16`, `GLD16` and `DU4`):

| Mode | Quality | Speed | Best for |
|------|---------|-------|----------|
| `GC16` | Full 16-level greyscale | Slow | Photos, detailed images |
| `DU` | Black and white only | Fast | Text, clock updates |
| `A2` | Black and white only | Fastest | Animations |
| `INIT` | Blank flash | — | Clearing between images |

`setbackside` uses `GC16` (best quality). `eink-clock` uses `DU` (fast, minimal flicker).  
`eink-server` combines both: a GC16 clear frame to scrub ghosts (colour depends on theme), followed by DU for the actual dashboard frame.

---

## Configuration

`eink-server`, `eink-clock` and `setbackside` read `/etc/thinkbook-eink/server.toml` at startup (`setbackside` only uses `flip`, `eink-clock` uses `flip` and `theme`; `eink-info` reads no config). All keys are optional — omitting them keeps the defaults. See [Installation](#installation) for creating the file.

Credentials (Nextcloud, CouchDB, Firefly and Gramps logins and tokens) can
also go in `/etc/thinkbook-eink/secrets.env` instead — see
[Secrets](#secrets) below. That's the recommended place for them;
server.toml is readable by the `plugdev` group, secrets.env is root-only.

```toml
# Rotate the display 180 degrees.
# Useful if the laptop is mounted upside down or the lid is physically inverted.
# Default: false
#flip = true

# Colour theme.
# "dark"  = dark background, bright text (default)
# "light" = light background, dark text
#theme = "light"

# Network interface to measure for the upload/download graphs — eink-server only
# Default: auto-exclude loopback and virtual interfaces (docker*, veth*, br-*,
# virbr*, tun*, tap*) and sum whatever real interfaces remain. Set this to pin
# exactly one physical uplink (useful if you run Docker, since bridge/veth
# traffic is symmetric and can otherwise still skew the graphs) or to override
# auto-detection. Run `ip -o link show` to list interface names.
#network_interface = "wlp0s20f3"

# Nextcloud URL (no trailing slash) — eink-server only
#nextcloud_url = "https://localhost"

# Nextcloud credentials for version/latency checks — eink-server only
# Leave empty to skip; online/offline detection still works via status.php.
#nextcloud_user = "admin"
#nextcloud_password = "your-password-here"

# Nextcloud app token (recommended over password) — eink-server only
# Generate one in Nextcloud: Settings -> Security -> Devices & sessions.
# When set, nextcloud_password is ignored for status.php checks.
# For serverinfo API (active users, app updates), this token is sent via
# the NC-Token header. Set it in Nextcloud with:
#   occ config:app:set serverinfo token --value YOUR_TOKEN
#nextcloud_token = "xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"

# Docker container running Nextcloud — eink-server only.
# When set, the app/core update alerts are driven by `occ update:check` run
# inside that container (checked roughly once an hour) instead of the
# serverinfo API, which doesn't expose update status on current Nextcloud
# versions. Requires the Docker CLI and permission to use it.
#nextcloud_container = "nextcloud-aio-nextcloud"

# Optional service widgets — eink-server only.
# Shown one at a time in the lower-right panel, rotating every ~5 minutes.
# A widget only runs (and only ever fires requests) if it's listed here;
# leave unset and the panel shows "NO WIDGETS ENABLED" and nothing runs.
#
# Available widgets:
#   "docker"   - running/stopped container counts via `docker ps`. Requires
#                the Docker CLI and permission to use it (the user running
#                eink-server must be in the `docker` group, or equivalent).
#   "obsidian" - combined disk size / document counts for your Obsidian
#                Self-hosted LiveSync vault database(s), queried directly
#                from CouchDB. Warns once the combined size passes 2GB.
#                Requires couchdb_url and couchdb_databases below.
#   "firefly"  - bills paid/unpaid this calendar month from Firefly III's
#                summary API. Requires firefly_url and a Personal Access
#                Token below.
#   "gramps"   - nearest upcoming birthday among living people in a Gramps
#                Web family tree. Requires gramps_url and a login below.
#                UNVERIFIED — see the note under Configuration below before
#                relying on it.
#enabled_widgets = ["docker", "obsidian", "firefly", "gramps"]

# CouchDB connection for the "obsidian" widget — eink-server only (no
# trailing slash on the URL).
#couchdb_url = "https://obsidian-sync.example.com"
#couchdb_user = "admin"
#couchdb_password = "your-couchdb-password"
# Database name(s) to report on — Self-hosted LiveSync names one database
# per synced vault, so list every vault you want included. Run
# `curl -u user:pass https://your-couchdb-url/_all_dbs` to see what exists
# (ignore "_users" and "_replicator", those are CouchDB's own).
#couchdb_databases = ["obsidian"]

# Firefly III connection for the "firefly" widget — eink-server only (no
# trailing slash on the URL). Generate a token in Firefly:
# Options -> Profile -> OAuth -> Personal Access Tokens.
#firefly_url = "https://firefly.example.com"
#firefly_token = "your-personal-access-token"

# Gramps Web connection for the "gramps" widget — eink-server only (no
# trailing slash on the URL).
#gramps_url = "https://gramps.example.com"
#gramps_user = "admin"
#gramps_password = "your-gramps-password"

# Backup status box — eink-server only. Setting backup_mount turns it on
# (a fifth box in the stats row); leave it unset and nothing runs.
# See "Backup status" below for what it reads.
#backup_mount = "/mnt/backup"
# Nextcloud AIO mastercontainer to read the last backup and the schedule from.
# Default: "nextcloud-aio-mastercontainer"
#backup_aio_container = "nextcloud-aio-mastercontainer"
# Warn once the newest backup is older than this. Default: 26
#backup_max_age_hours = 26
```

A commented-out example is included in `server.toml.example`.

**A note on the "gramps" widget**: it was implemented without a test Gramps
Web account available, so the API response parsing (birth event dates,
linking events to people) is a best-effort guess based on Gramps' core data
model rather than a field-by-field verified schema like the other three
widgets. It's written to fail safe — a wrong guess just means the panel
shows "GRAMPS: UNAVAILABLE", not bad data — but confirm it actually returns
a real birthday once you have Gramps Web credentials, and check the comment
above `get_gramps_status` in `src/bin/eink-server.rs` if it needs fixing.

### Secrets

Credentials are better kept out of `server.toml` (readable by everyone in
the `plugdev` group) and instead placed in `/etc/thinkbook-eink/secrets.env`
(root-only), which the systemd unit loads via `EnvironmentFile=` before
starting `eink-server`:

```bash
sudo install -m 600 -o root -g root secrets.env.example /etc/thinkbook-eink/secrets.env
sudo nano /etc/thinkbook-eink/secrets.env   # fill in real values
sudo systemctl restart eink-server
```

Supported variables — see `secrets.env.example` for the full annotated
list:

```
NEXTCLOUD_USER=admin
NEXTCLOUD_PASSWORD=...
NEXTCLOUD_TOKEN=...
COUCHDB_USER=admin
COUCHDB_PASSWORD=...
FIREFLY_TOKEN=...
GRAMPS_USER=admin
GRAMPS_PASSWORD=...
```

The matching `server.toml` keys (`nextcloud_user`, `nextcloud_password`,
`nextcloud_token`, `couchdb_user`, `couchdb_password`, `firefly_token`,
`gramps_user`, `gramps_password`) still work and take priority if both are
set — this is only additive, so an existing setup with credentials already
in `server.toml` isn't broken by upgrading.

The `secrets.env` file is entirely optional: if it doesn't exist, systemd
just starts the service without it (note the leading `-` on
`EnvironmentFile=-...` in `systemd/eink-server.service`), and everything
falls back to whatever's in `server.toml`.

### Backup status

With `backup_mount` set, the stats row gets a `// BACKUP` box for a
Nextcloud AIO setup that backs up to an external drive. It shows:

- **Age of the newest backup** (`5H AGO`), `RUNNING` while a backup runs,
  or `NONE YET` if no backup has finished
- **Drive state**: `DRIVE MOUNTED`, `NOT MOUNTED`, `DRIVE DISCONNECTED`
  (still mounted, but the USB device under it is gone), `DRIVE READ-ONLY`
  (ext4 remounted itself read-only after an error) or `FS ERRORS: N` (ext4
  has recorded errors since the last fsck)
- **Free space** on the drive, or `LAST RUN FAILED (EXIT N)` if AIO's backup
  container exited with an error
- **Next run** in local time, or `NO DAILY SCHEDULE` if no daily backup time
  has been set in AIO

A warning triangle appears when the drive isn't mounted and healthy, the
newest backup is older than `backup_max_age_hours`, the last run failed, no
backup exists yet, or no daily schedule is set. The same cases are logged
as `[backup] needs attention: ...` lines.

**What it reads.** It doesn't need root, the Borg password or the LUKS key:

- Mount and drive health come from `/proc/self/mountinfo` and sysfs, and
  free space from `statvfs`. Any user can read these.
- The last backup time and the schedule come from two files Nextcloud AIO
  keeps for its own web UI: `backup_archives.list` (archive names and
  timestamps) and `daily_backup_time` (an `HH:MM` value). They're read with
  `docker exec --user www-data <mastercontainer> cat ...`, every 5 minutes
  and right after a backup finishes. `docker ps` checks each minute
  whether the backup container is running or failed.
  AIO's `configuration.json`, `borg.config` and `backupsecret` are in the
  same directory and do contain secrets. The dashboard never reads them.

The Docker part needs the same access as the `docker` widget and
`nextcloud_container`: the service user must be in the `docker` group.
Membership in that group is equivalent to root. If Docker isn't
reachable, the box still shows the drive state but shows `?` for the last
backup and `AIO DATA UNAVAILABLE` for the schedule.

### Applying config changes

If `eink-server` is running as a systemd service, restart it after editing the config:

```bash
sudo systemctl restart eink-server
```

To follow the logs and confirm the new settings were picked up:

```bash
journalctl -u eink-server -f
```

The startup lines show the active theme and flip state, and the backup
monitor's settings if `backup_mount` is set, for example:

```
Config: theme=light, flip=true
Backup monitor: mount=/mnt/backup aio_container=nextcloud-aio-mastercontainer
```

If `server.toml` has a syntax error (including a duplicate key — TOML
doesn't allow setting the same key twice, e.g. from pasting a config
snippet in more than once) it logs a `WARNING: failed to parse ...` line
and falls back to all defaults, which means every setting is ignored, not
just the broken one. Check `journalctl -u eink-server -n 20` if the
dashboard suddenly looks like it reset to defaults after an edit.

---

## Without sudo (udev rule)

The install script sets this up automatically. To do it manually:

```bash
sudo cp udev/99-thinkbook-eink.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
sudo usermod -aG plugdev $USER
# log out and back in
```

---

## Using as a library

Add to your `Cargo.toml`:

```toml
[dependencies]
thinkbook-eink = { git = "https://github.com/LizardKing00/thinkbook-eink" }
```

```rust
use thinkbook_eink::{Display, Mode};

fn main() -> anyhow::Result<()> {
    let mut display = Display::connect()?;

    println!("{}", display.info());

    let img = image::open("photo.png")?;
    display.clear()?;
    display.show(&img, Mode::GC16)?;

    Ok(())
}
```

---

## How it works

The IT8951 exposes itself as a USB Mass Storage device (hence the `Generic Storage RamDisc` product string). It accepts custom SCSI commands over standard USB Bulk Transfer endpoints:

1. **CBW** (Command Block Wrapper) — initiates a command with direction and length
2. **Data phase** — image data is chunked into 60KB transfers (IT8951 USB limit)
3. **CSW** (Command Status Wrapper) — confirms completion

Key commands used:

| Command | Opcode | Purpose |
|---------|--------|---------|
| `INQUIRY` | `0x12` | Get vendor/product/revision strings |
| `GET_SYS` | `0xfe...0x80` | Get resolution, firmware, buffer addresses |
| `LD_IMAGE_AREA` | `0xfe...0xa2` | Load image data into framebuffer |
| `DPY_AREA` | `0xfe...0x94` | Trigger display refresh |
| `PMIC_CONTROL` | `0xfe...0xa3` | Power on/off |

---

## License

MIT — see [LICENSE](LICENSE)

---

## Credits

- Protocol reverse engineering based on [rust-it8951](https://github.com/faassen/rust-it8951) by Martijn Faassen
- ITE IT8951 USB Programming Guide (public documentation)
- Discovered and adapted for the ThinkBook Plus Gen 1 by [LizardKing00](https://github.com/LizardKing00)

## Additional advice

[This great 3D-printable wall mount works well with Thinkbooks and allows an unobstructed view of the e-ink display.](https://www.printables.com/model/1559980-laptop-wall-mount)