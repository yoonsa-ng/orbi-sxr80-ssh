# Persistent SSH on the NETGEAR Orbi Pro SXR80 — stock firmware, no reflash

Add **key-only SSH** to a NETGEAR Orbi Pro WiFi 6 (SXR80) that **survives reboots**,
**without replacing the firmware** (no OpenWrt, no Voxel) and **without any remote exploit**.
It rides a boot mechanism that already ships in the stock firmware.

My router is mine, but the stock firmware didn't get the memo: no SSH, no shell, no way in. So I found a door Netgear shipped themselves — not a bug, a feature — and put my own lock on it. The router still thinks everything is normal.

> ⚠️ **Read this first.**
> This is for **your own router**, done with the physical/admin access you already have.
> It writes to one non-critical flash partition and **fails safe** — a bad image means
> "no SSH," not a brick, and telnet recovery stays available. It is fully reversible
> (byte-exact backup, or a factory reset). Flashing router storage is always at your own
> risk. Don't do this to hardware you don't own.

---

## TL;DR

The stock firmware has a "Remote Analytics Engine" boot hook (`/etc/init.d/aws`) that, at
every boot, reads a gzip tar from a flash partition and **runs a binary out of it as root —
with no signature check**. We put a crafted tar there whose payload is a small wrapper that:

1. starts a static **Dropbear** in key-only mode (`-s`, passwords disabled) with a persistent host key, then
2. `exec`s the real analytics agent, so NETGEAR Insight/analytics keeps working unchanged.

Nothing else on the device is modified. Root filesystem, bootloader, kernel, and config are untouched.

```
you ──ssh root@10.0.0.1──> Dropbear (key-only)        started by the wrapper at boot
                               │
          stock /etc/init.d/aws (S99, no sig check) ──> wrapper ──exec──> real analytics agent
```

Full mechanism, gotchas, build/flash steps, and recovery: **[SETUP.md](SETUP.md)**.
The boot wrapper itself: **[wrapper/aws-iot](wrapper/aws-iot)**.

---

## What's here (and what's deliberately *not*)

| Included | Not included — and why |
|---|---|
| The boot wrapper script (original work) | **NETGEAR's analytics binaries** (`aws-iot`, `data_collector`, …) — proprietary; recover them from *your own* partition dump |
| The full method, flash procedure, and undo | **Dropbear binaries** — bring your own trusted static aarch64 build and verify its hash |
| A worked reproduction guide | **Any private key or device host key** — you generate your own on-device |
| | **Any real `authorized_keys`** — placeholders only; drop in your own public key |

This repo is **method + analysis + wrapper**. No copyrighted binaries, no keys, no flash images.

---

## Quick start

1. Enable telnet via `http://10.0.0.1/debug.htm`, log in as root.
2. **Back up first:** `dd` the `rae` MTD partition off the router and record its SHA-256.
   *No verified backup, no flashing.*
3. Recover the stock analytics bits from that backup, get a static aarch64 Dropbear you trust,
   generate a host key on-device, drop your SSH public key into `authorized_keys`.
4. Build the tar (see SETUP.md §5) with the [wrapper](wrapper/aws-iot).
5. Flash the `rae` partition, reboot, `ssh root@10.0.0.1`.

Every step, including the two non-obvious gotchas (exec bit, world-writable home) that each
cost a reboot to discover, is in **[SETUP.md](SETUP.md)**.

---

## Undo

- **Restore:** reflash your byte-exact backup → SSH gone, stock analytics restored exactly.
- **Nuclear:** 30-second factory reset wipes the partition (and everything else).
- The boot hook fails safe, so even a corrupt image only costs you SSH, not the router.

---

## Tested on

NETGEAR Orbi Pro WiFi 6 AX6000 **SXR80**, firmware **V4.3.3.200**, Linux 4.4.60 aarch64
(Qualcomm ipq807x). Other Orbi models / firmware may differ — verify the hook on *your* unit
before building anything.

## License

MIT — see [LICENSE](LICENSE). Applies to the original scripts and documentation in this repo only.
