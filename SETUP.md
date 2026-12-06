# Persistent SSH on NETGEAR Orbi Pro SXR80 (stock firmware)

A reference for how key-only SSH is added to a stock-firmware Orbi Pro SXR80, how to
verify it, reproduce it, and fully undo it. Written for another engineer (or AI) to follow.

> Scope: your own router, done with physical/admin access. **No remote exploit.**
> It rides a stock boot mechanism; it does **not** replace firmware (no OpenWrt/Voxel).
> It writes one non-critical flash partition, fails safe, and is fully reversible.
> Flashing router storage is at your own risk — don't do it to hardware you don't own.

**This repo ships no NETGEAR binaries, no keys, and no flash images.** You recover the stock
analytics binaries from your *own* partition dump, bring your *own* trusted Dropbear build,
generate your *own* host key, and use your *own* SSH public key. Placeholders below are marked.

---

## 1. Target

| | |
|---|---|
| Model | NETGEAR Orbi Pro WiFi 6 AX6000, **SXR80** (router/"Base") |
| Firmware | V4.3.3.200 |
| Kernel / arch | Linux 4.4.60, **aarch64** (Qualcomm ipq807x) |
| LAN IP | 10.0.0.1 (admin at http://10.0.0.1) |
| libc | glibc — but we ship a **static** Dropbear, so libc is irrelevant |

Root filesystem is a read-only squashfs (`/rom`) with a **tmpfs overlay** — so `/etc`,
`/usr`, `/root` are RAM and reset every boot. Persistent writable storage is a set of
UBI volumes + raw MTD partitions.

---

## 2. The persistence mechanism (why this works without touching firmware)

Stock `/etc/init.d/aws` (runs at boot as `S99zzaws`, i.e. **last**) implements NETGEAR's
"Remote Analytics Engine" auto-updater. Its `check()` + `boot()` do, on a Base unit:

```sh
rae_partion=$(part_dev rae)        # -> the "vol_rae" MTD partition (~2158592 bytes on this unit)
RAE_DIR=/tmp/router-analytics
# check():
dd if=$rae_partion of=/tmp/rae.tar.gz      # read the whole partition (gzip + 0xFF pad)
tar -zxf /tmp/rae.tar.gz -C $RAE_DIR/
if [ -s $RAE_DIR/rae_version -a -s $RAE_DIR/policy_version \
     -a -s $RAE_DIR/usr/sbin/aws-iot -a -s $RAE_DIR/usr/sbin/data_collector \
     -a -s $RAE_DIR/usr/sbin/subscribe_publish_sample -a -s $RAE_DIR/RAE_Policy.json ]; then
        mv $RAE_DIR/usr/sbin/* /usr/sbin/   # install binaries from flash into /usr/sbin
        echo 1 > $RAE_DIR/status
        rm $RAE_DIR/usr -rf
fi
# boot(), Base branch:
if [ "$(cat $RAE_DIR/status)" = "1" ]; then start; fi   # start() runs /usr/sbin/aws-iot
```

Key properties exploited:
- It **extracts a gzip tar from the `rae` partition and runs a binary from it at boot, as root,
  with no signature check** — only `-s` (file exists & non-empty) tests.
- Files left in `$RAE_DIR` (not under `usr/`) persist for the boot (not removed by `rm usr`).
- Fails safe: if the tar is malformed / files missing, `status` stays 0 and boot runs the stock
  `ra_check` path. The router boots & routes normally either way.

So: put a crafted tar on the `rae` partition whose `usr/sbin/aws-iot` is a wrapper that starts
SSH and then execs the real analytics agent. Nothing else on the device is modified on flash.

> Confirm the hook on **your** running firmware before building anything — `cat /etc/init.d/aws`
> and check it matches this trace. If it differs, stop and understand the difference first.

---

## 3. Two gotchas that must be handled (both cost a reboot cycle to discover)

1. **Execute bit.** Building the tar on a non-POSIX filesystem (e.g. Windows/NTFS) can drop
   the exec bit on the binaries (they extract `0644`), so Dropbear/analytics won't launch.
   Fix: build the tar with `--mode=0755`, **and** have the wrapper `chmod 755` the binaries
   itself at boot.
2. **World-writable home.** Firmware sets root's home to `/tmp` (`1777`). Dropbear (like
   OpenSSH StrictModes) refuses `~/.ssh/authorized_keys` when the home dir is group/other
   writable — log: `"/tmp must be owned by user or root, and not writable by group or others"`.
   Fix: wrapper rewrites root's home to `/root` (`755`) in `/etc/passwd` at boot.
   - **Caveat:** enabling telnet via `debug.htm` runs the telnet init's `update_account`, which
     regenerates `/etc/passwd` and reverts home to `/tmp` — breaking SSH key auth until the next
     reboot. After this setup, don't re-enable telnet (or reboot afterward if you do).

---

## 4. The wrapper (`usr/sbin/aws-iot` in the tar)

See [`wrapper/aws-iot`](wrapper/aws-iot) in this repo. For reference:

```sh
#!/bin/sh
RAE=/tmp/router-analytics
BIN=/usr/sbin

# extracted binaries can arrive without the execute bit — force it
chmod 755 "$BIN/dropbear" "$BIN/aws-iot.real" "$BIN/data_collector" "$BIN/subscribe_publish_sample" 2>/dev/null

# Dropbear refuses keys when home is world-writable; firmware defaults root to /tmp (1777)
if grep -q '^root:x:0:0:root:/tmp:' /etc/passwd 2>/dev/null; then
    sed -i 's#^root:x:0:0:root:/tmp:#root:x:0:0:root:/root:#' /etc/passwd
fi

# install authorized_keys from the persistent (rae-backed) copy
mkdir -p /root/.ssh; chmod 700 /root/.ssh 2>/dev/null
[ -f "$RAE/authorized_keys" ] && cp "$RAE/authorized_keys" /root/.ssh/authorized_keys && chmod 600 /root/.ssh/authorized_keys 2>/dev/null

# start dropbear (key-only; -s disables ALL password logins) with persistent host key
HK="$RAE/dropbear_ed25519_host_key"
pidof dropbear >/dev/null 2>&1 || "$BIN/dropbear" -s -p 22 -r "$HK" >/dev/null 2>&1

# hand off to the real analytics agent so Insight/analytics still works
exec "$BIN/aws-iot.real" "$@"
```

---

## 5. Tar layout (all paths relative; extracts into `$RAE_DIR`)

```
policy_version              # reuse stock (non-empty)      -> stays in RAE_DIR
rae_version                 # reuse stock (non-empty)      -> stays in RAE_DIR
RAE_Policy.json             # reuse stock (non-empty)      -> stays in RAE_DIR
authorized_keys             # YOUR SSH public key          -> stays in RAE_DIR (wrapper installs it)
dropbear_ed25519_host_key   # Dropbear-format host key     -> stays in RAE_DIR (persistent identity)
usr/sbin/aws-iot            # the wrapper above            -> moved to /usr/sbin
usr/sbin/aws-iot.real       # the stock analytics binary   -> moved to /usr/sbin
usr/sbin/data_collector     # stock                        -> moved to /usr/sbin
usr/sbin/subscribe_publish_sample  # stock                 -> moved to /usr/sbin
usr/sbin/dropbear           # static aarch64 Dropbear      -> moved to /usr/sbin
```

The stock `policy_version` / `rae_version` / `RAE_Policy.json` and the real analytics binaries
(`aws-iot.real`, `data_collector`, `subscribe_publish_sample`) are **recovered from your own
original partition image** (it is itself a gzip tar; `gzip -dc rae.backup.bin | tar -x`).
They are NETGEAR's property and are **not** distributed here.

### Build (on a PC)
```sh
# stage/ contains the layout above
( cd stage && tar --format=ustar --owner=root --group=root --numeric-owner --mode=0755 \
    -cf - policy_version rae_version RAE_Policy.json usr dropbear_ed25519_host_key authorized_keys ) \
  | gzip -9 > rae.final.tar.gz
# pad to the full partition (match YOUR /proc/mtd rae size, e.g. 2158592 B) with 0xFF, overlay gzip at offset 0:
tr '\000' '\377' < /dev/zero | head -c 2158592 > rae.flash.bin
dd if=rae.final.tar.gz of=rae.flash.bin conv=notrunc
```
`rae.final.tar.gz` must be `<=` the partition size. gzip must sit at offset 0; trailing 0xFF is
ignored by the boot-time `tar -zxf`.

### Host key
Generate on the device (aarch64) once and keep it in the tar so the fingerprint is stable:
`/tmp/dropbearkey -t ed25519 -f /tmp/db_ed25519` → that file is `dropbear_ed25519_host_key`.
Each device gets its own host key; **never** publish or reuse it.

### authorized_keys
One public key per line. Placeholder — replace with your own:
```
ssh-ed25519 AAAA...your-public-key-here... you@yourmachine
```

---

## 6. Flash procedure (on the router, as root, over telnet)

Transfer `rae.flash.bin` to the router (HTTP from the PC is reliable; busybox `nc` receive is
truncation-prone on this build — use `curl`). Then:

```sh
curl -fsS -o /tmp/rae.flash.bin http://<PC>:8000/rae.flash.bin && sha256sum /tmp/rae.flash.bin
flash_erase /dev/mtdN 0 0 && cat /tmp/rae.flash.bin > /dev/mtdN   # the one irreversible step; mtdN = YOUR rae device
dd if=/dev/mtdN 2>/dev/null | sha256sum                           # must equal the written hash
reboot
```
`flash_erase`/`cat` to the MTD char device is the firmware's own write method (see stock `update()`).
Only the `rae` partition is touched — never bootloader, kernel, rootfs, config, boarddata, or ART.
**Find your rae device** with `cat /proc/mtd` / `part_dev rae` — do not assume a number from this doc.

Verify after reboot (from the PC): `ssh root@10.0.0.1` → logs in, no password.
On the box: `pidof dropbear` and `pidof aws-iot.real` both non-empty; `grep '^root:' /etc/passwd`
shows home `/root`.

---

## 7. Dropbear build

Bring your own static aarch64 Dropbear (server) + dropbearkey. Build from source or use a build
you trust, and **verify its SHA-256 before packing** the tar. This repo does not ship binaries;
record the hashes of whatever you use so the next person can verify the same bytes.

The host fingerprint `ssh root@10.0.0.1` shows is unique to the key *you* generate in §5 — there
is no shared/expected fingerprint, and you should pin your own on first connect.

---

## 8. Undo / recovery

- **Full restore of the partition:** reflash your backup —
  `flash_erase /dev/mtdN 0 0 && cat rae.backup.bin > /dev/mtdN` (verify `dd … | sha256sum`
  equals the recorded backup hash), then reboot. SSH is gone; stock analytics restored exactly.
- **Nuclear option:** 30-second factory reset wipes the `rae` partition (and everything else).
- Because the boot hook fails safe, even a corrupt partition only means "no SSH," not a brick;
  telnet via `http://10.0.0.1/debug.htm` remains available to recover.

---

## 9. Reproducing on another SXR80

1. Enable telnet (`debug.htm` → Enable Telnet), `telnet 10.0.0.1`, log in as root.
2. `dd if=$(part_dev rae) of=/tmp/rae.backup.bin` and copy it off-device; verify size =
   `/proc/mtd` rae size and record its hash **before any write**.
3. Get a static aarch64 Dropbear + dropbearkey you trust; verify hashes.
4. On the device, generate the host key with `dropbearkey`.
5. Recover stock `policy_version`/`rae_version`/`RAE_Policy.json` + real analytics binaries from
   the backup image; build the tar (§5) with the wrapper (§4) and your `authorized_keys`.
6. Flash (§6), reboot, verify.

Test non-destructively first: run `dropbear` from `/tmp` and confirm login **before** flashing.
