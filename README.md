# ReoLink Camera → YouTube Live Stream

Self-hosted pipeline that pulls a ReoLink camera's RTSP main stream and pushes it to YouTube Live as a 24/7 weather cam. Runs on a small fanless mini-PC; video is stream-copied (no re-encoding), so CPU load is minimal.

## Hardware

| Component | Detail |
|---|---|
| Host | MeLe Quieter 4C (Intel N100, 4 cores, 16 GB RAM, 512 GB SSD) |
| OS | Debian 13 "Trixe", headless (no desktop) |
| Camera | ReoLink, main stream `2560x1920 @ 20 fps`, H.264 High, AAC 16 kHz mono |
| Network | LAN, camera at `192.168.10.30` (DHCP reservation or static IP recommended) |

## Why this design

- **`-c:v copy`** — the camera's H.264 is passed through untouched. Zero transcode, minimal CPU, camera-native quality.
- **`-rtsp_transport tcp`** — reliable delivery over the LAN; UDP drops cause artifacts.
- **No `-re`** — that flag is for file input; it adds pointless buffering on a live RTSP source.
- **systemd `Restart=always`** — camera blips, RTMP drops, and reboots all self-heal.

## 1. OS setup (Debian 13 headless)

Install from the **netinst** ISO. During setup check only **SSH server** and **standard system utilities** — no desktop.

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y ffmpeg unattended-upgrades curl htop

# A headless appliance must never suspend
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### Static IP (pick one)

**Option A (recommended): DHCP reservation in the router.** Reserve the box's MAC to a fixed address (e.g. `192.168.10.50`). No on-box config, no lockout risk.

**Option B: static on Debian.** Find the interface (`ip a`) and gateway (`ip r`), then edit `/etc/network/interfaces`:

```
auto enp1s0
iface enp1s0 inet static
    address 192.168.10.50
    netmask 255.255.255.0
    gateway 192.168.10.1
    dns-nameservers 192.168.10.1
```

```bash
sudo systemctl restart networking   # drops SSH briefly if IP changes
```

Use an address outside the router's DHCP pool. Verify no collision with the camera (`.30`).

## 2. Get the stream key

YouTube Studio → Create → Go live → Stream key. Use the **primary RTMP URL** (`rtmp://a.rtmp.youtube.com/live2/`) plus the key. Keep the key secret — it lives in the env file below.

## 3. Secrets file

`/etc/ffmpeg-stream.env` (chmod 600, owned by root):

```
CAM_URL=rtsp://<camera_user>:<camera_pass>@192.168.10.30/Preview_01_main
RTMP_URL=rtmp://a.rtmp.youtube.com/live2/<STREAM_KEY>
```

> ReoLink main-stream path is usually `/Preview_01_main`; newer firmware also exposes
> `/bcs/channel0_main.bcs?channel=0&stream=0`. The RTSP user is typically the camera's
> `admin` account name or a dedicated user created in the ReoLink app.

## 4. systemd service

`/etc/systemd/system/yt-stream.service`:

```ini
[Unit]
Description=ReoLink to YouTube live stream
After=network-online.target
Wants=network-online.target

[Service]
EnvironmentFile=/etc/ffmpeg-stream.env
ExecStart=/usr/bin/ffmpeg -fflags +genpts -rtsp_transport tcp -thread_queue_size 1024 -i "$CAM_URL" -c:v copy -c:a aac -b:a 128k -ar 44100 -ac 2 -f flv "$RTMP_URL"
Restart=always
RestartSec=5
Nice=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now yt-stream
journalctl -u yt-stream -f      # follow logs
```

`journalctl` handles log rotation/caps automatically.

## 5. Inspecting the stream

```bash
# What the camera actually sends:
ffprobe -rtsp_transport tcp "$CAM_URL" 2>&1 | grep -E "Stream|Duration"
```

Observed on this setup:

```
Stream #0:0: Video: h264 (High), yuv420p(progressive), 2560x1920, 20 fps, 30 tbr, 90k tbn
Stream #0:1: Audio: aac (LC), 16000 Hz, mono, fltp
```

## 6. Automatic updates

`unattended-upgrades` handles daily security and regular updates. Config file `/etc/apt/apt.conf.d/20auto-upgrades`:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

Scope (in `/etc/apt/apt.conf.d/50unattended-upgrades`) — **security + regular updates** enabled on this box:

```
"${distro_id}:${distro_codename}-security";
"${distro_id}:${distro_codename}-updates";
```

Auto-reboot policy — **enabled**, so kernel/systemd updates actually take effect. Reboots happen at **02:00** and only when a reboot is required; the stream drops briefly and `yt-stream` recovers on boot:

```
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "02:00";
```

Verify anytime with `sudo unattended-upgrade --dry-run --debug`; results log to `/var/log/unattended-upgrades/`.

> Note: `dpkg-reconfigure` may be absent on minimal installs — it's only an interactive
> wrapper for writing the same config files above; writing them directly is equivalent.

## 7. Hardware watchdog

Last-resort recovery: if the kernel or systemd itself hangs (something `Restart=always` can't catch), the firmware watchdog force-reboots the box. This board exposes `/dev/watchdog`; systemd pings it via a drop-in:

`/etc/systemd/system.conf.d/watchdog.conf`:

```
[Manager]
RuntimeWatchdogSec=30s
RuntimeWatchdogAction=reboot
```

```bash
sudo systemctl daemon-reexec
```

Verify it's armed:

```bash
systemctl show | grep -i watchdog      # expect RuntimeWatchdogUSec=30s
cat /sys/class/watchdog/watchdog0/state  # expect "active" (device may be /dev/watchdog, no suffix)
```

Recovery chain, worst to best case:

1. Camera blip / RTMP drop → ffmpeg restarts in ~5 s (`Restart=always`)
2. Kernel hang → watchdog reboots the machine in ≤30 s
3. Any reboot (watchdog, updates, power) → `yt-stream` starts automatically on boot

> Don't test a true watchdog hang remotely — it costs downtime until the box comes back.

## Known issues & decisions

### `Timestamps are unset in a packet for stream 0` warning

- The ReoLink RTSP server sends H.264 packets without PTS; the FLV muxer warns about it.
- `-fflags +genpts` is the documented fix but **does not work with RTSP input on ffmpeg 7.x** — this is a known, still-open upstream bug ([FFmpeg ticket #9668](https://trac.ffmpeg.org/ticket/9668)).
- `-use_wallclock_as_timestamps 1` is the fallback, but has its own regression reports ([#11268](https://trac.ffmpeg.org/ticket/11268)).
- **Decision: left as-is.** The warning is deprecation-only and does not affect the stream. ReoLink firmware updates may fix it at the source — worth checking periodically.

### YouTube "bitrate lower than recommended" notice

- YouTube recommends ~13.5 Mbps for this resolution; the camera emits ~3.4 Mbps.
- With `-c:v copy` the bitrate is whatever the camera produces — ffmpeg cannot raise it.
- **Fix (camera side):** raise the main-stream bitrate/quality in the ReoLink app toward 6–8 Mbps. Restart the stream service afterward so the session renegotiates.
- Do **not** re-encode to chase YouTube's number — a higher-bitrate encode of a low-bitrate source adds size, not quality.

### 4:3 aspect ratio

The 2560×1920 main stream is 4:3, so YouTube pillarboxes it in 16:9 players. Cosmetic; fixing it would require re-encoding to crop to 16:9 — not worth the CPU here.

### Audio

Camera mic is 16 kHz mono. ffmpeg upsamples to 44.1 kHz stereo (128 kbps AAC) to satisfy YouTube's ingest; no quality can be recovered beyond the source.

## Maintenance notes

- **Reboot recovery:** the unit is enabled in systemd, so the stream resumes on boot automatically.
- **Camera replacement:** update `CAM_URL` in the env file, `sudo systemctl restart yt-stream`.
- **Watchdog + auto-updates are already configured** (sections 6–7); no extra action needed for kernel-freeze recovery or patching.
- **Optional hardening:** `fail2ban` if SSH is ever exposed beyond the LAN.
- **Verification after any change:** YouTube Studio → Control Room → stream health should show "Healthy" and the correct bitrate.

## Full recreate checklist

1. Flash Debian 13 netinst, no desktop, SSH server only.
2. Reserve a static IP (router-side preferred).
3. `apt install ffmpeg`; mask sleep targets.
4. Write `/etc/ffmpeg-stream.env` (600) with camera RTSP URL + YouTube stream key.
5. Install `yt-stream.service`, `daemon-reload`, `enable --now`.
6. Configure `unattended-upgrades`: security + `-updates` scope, auto-reboot at 02:00 (section 6).
7. Arm the hardware watchdog drop-in (section 7); verify `state = active`.
8. Confirm in YouTube Studio; reboot the box once to prove auto-recovery.
