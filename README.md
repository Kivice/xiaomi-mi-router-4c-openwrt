# Xiaomi Mi Router 4C (`R4CM`) — XMiR-Patcher Jailbreak & OpenWrt 25.12.2 Guide

Technical documentation and exploit breakdown for unlocking stock MiWiFi firmware on the **Xiaomi Mi Router 4C** (`R4CM`) using **XMiR-Patcher**, taking verified flash/EEPROM backups, and flashing **OpenWrt 25.12.2**.

> For a concise 300-word blog summary of the exploit and full workflow, see [`xiaomi_4c_openwrt_blog_report.txt`](./xiaomi_4c_openwrt_blog_report.txt).

---

## Hardware & Firmware Profile

| Attribute | Value |
| --- | --- |
| Device | Xiaomi Mi Router 4C (`R4CM`) |
| SoC / Target | MediaTek MT7628AN (`ramips/mt76x8`, `mipsel_24kc`) |
| RAM | 64 MiB |
| Flash | 16 MiB SPI NOR |
| Stock Firmware | `MiWiFi-R4CM-3.0.23` (`release`, Linux `3.10.14`) |
| Target Firmware | OpenWrt `25.12.2` (`r32802-f505120278`, Linux `6.12.74`) |

---

## Firmware Selection

Use the **SquashFS sysupgrade** image for a persistent installation on the router's SPI NOR flash:

- **Use:** `openwrt-25.12.2-ramips-mt76x8-xiaomi_mi-router-4c-squashfs-sysupgrade.bin` (`6,029,591` bytes)
- **Do not use for permanent install:** `*-initramfs-kernel.bin` (RAM-only boot image)

---

## How the XMiR-Patcher Exploit Works

XMiR-Patcher routes `R4CM` (`model_id = 18`) to `connect1.py`, chaining two authenticated Xiaomi LuCI API endpoints together:

1. **Web Authentication:** Logs into the Xiaomi web UI (`/cgi-bin/luci/api/xqsystem/login`) to obtain an authenticated session token (`stok`).
2. **Payload Staging (`/api/misystem/c_upload`):** Splits `dropbearmulti_mips` into gzipped chunks (`< 100 KiB` each) and uploads tarballs containing the chunks, `exp10it.sh`, `dropbear.uci.cfg`, `dropbear.init.d.sh`, and a crafted `speedtest_urls.xml`. The upload endpoint extracts these files directly into `/tmp`.
3. **Command Injection (`/api/xqnetdetect/netspeed`):** Triggers the router's speed-test endpoint, which reads `/tmp/speedtest_urls.xml`. The `<class type="2">` `<item url="...">` value embeds a shell injection payload:
   ```text
   http://192.168.31.1 -q -O /dev/null; sh /tmp/exp10it.sh; exit; wget http://192.168.31.1 
   ```
4. **Privilege & Persistence (`exp10it.sh`):** Executes as `root` on the router, sets NVRAM recovery variables (`boot_wait=on`, `bootdelay=3`, `uart_en=1`), resets the `root` password to `root`, reassembles `/tmp/dropbearmulti`, generates Ed25519/ECDSA host keys in `/etc/dropbear`, and installs/enables persistent Dropbear SSH on port `22`.

---

## Why XMiR-Patcher Auto-Flash Fails on Xiaomi 4C

XMiR-Patcher's built-in firmware flasher (`install_fw.py`) detects the `OS1`/`OS2` partition naming convention (`install_method = 50`) and intentionally aborts with:

```text
ERROR: Unsupported install method 50
```

Once SSH is unlocked by XMiR-Patcher, take backups and flash OpenWrt directly over SSH using `mtd`.

---

## MTD Partition Table Verification

Before flashing, verify that the OpenWrt device tree (`xiaomi,mi-router-4c`) matches the stock `/proc/mtd` layout:

| Stock `/proc/mtd` | Size | OpenWrt DTB Partition | DTB Offset | DTB Size | Purpose |
| --- | --- | --- | --- | --- | --- |
| `mtd0: ALL` | `0x01000000` (16 MiB) | — | `0x00000000` | `0x01000000` | Full SPI NOR dump |
| `mtd1: Bootloader` | `0x00020000` (128 KiB) | `bootloader` | `0x00000000` | `0x00020000` | U-Boot |
| `mtd2: Config` | `0x00010000` (64 KiB) | `config` | `0x00020000` | `0x00010000` | NVRAM / config |
| `mtd3: Factory` | `0x00010000` (64 KiB) | `factory` | `0x00030000` | `0x00010000` | Wi-Fi EEPROM calibration |
| `mtd4: crash` | `0x00010000` (64 KiB) | `crash` | `0x00040000` | `0x00010000` | Crash log |
| `mtd5: cfg_bak` | `0x00010000` (64 KiB) | `cfg_bak` | `0x00050000` | `0x00010000` | Config backup |
| `mtd6: overlay` | `0x00100000` (1 MiB) | `overlay` | `0x00060000` | `0x00100000` | Stock overlay |
| `mtd7: OS1` | `0x00c60000` (~12.4 MiB) | `firmware` | `0x00160000` | `0x00ea0000` | Kernel + SquashFS rootfs |
| `mtd8: rootfs` | `0x00b00000` (11 MiB) | *(inside `firmware`)* | — | — | Stock rootfs inside `OS1` |
| `mtd9: disk` | `0x00200000` (2 MiB) | *(merged into `firmware`)* | — | — | Stock data partition |

The `6,029,591`-byte OpenWrt image aligns cleanly at `0x00160000` and fits well within `OS1` (`12,976,128` bytes).

---

## Step-by-Step Guide

### 1. Unlock SSH with XMiR-Patcher
1. Connect a PC directly to a LAN port on the Xiaomi Mi Router 4C via Ethernet (`192.168.31.1`).
2. Run XMiR-Patcher (`run.bat` on Windows or `run.sh` on Linux/macOS) and select option `2 - Connect to device (install exploit)`.
3. Verify SSH access on port `22` (`root` / `root`).

### 2. Back Up Full Flash (`mtd0`) and Factory EEPROM (`mtd3`)
> **Never skip backups.** `mtd3` contains unique wireless calibration data (`Factory`), and `mtd0` is your full recovery image.

On the router over SSH:
```sh
dd if=/dev/mtd0 of=/tmp/mtd0_all.bin bs=65536
dd if=/dev/mtd3 of=/tmp/mtd3_factory.bin bs=65536
md5sum /tmp/mtd0_all.bin /tmp/mtd3_factory.bin
```
Download both files to your PC (for example into `backups/`), verify their exact sizes (`16777216` and `65536` bytes) and MD5 hashes match, then remove the temporary dumps from `/tmp`:
```sh
rm -f /tmp/mtd0_all.bin /tmp/mtd3_factory.bin
```

### 3. Upload OpenWrt 25.12.2 and Verify Checksum
Upload `openwrt-25.12.2-ramips-mt76x8-xiaomi_mi-router-4c-squashfs-sysupgrade.bin` to `/tmp/openwrt.bin` on the router, then verify its byte count (`6029591`) and MD5 hash on both sides:
```sh
ls -l /tmp/openwrt.bin
md5sum /tmp/openwrt.bin
```

### 4. Flash `OS1` with `mtd -r`
> **Critical warning:** Always include `-r` in a single `mtd` command. Because `rootfs` (`mtd8`) lives inside `OS1` (`mtd7`), running `mtd write` without `-r` and attempting to run `verify` or `reboot` afterward can fail once the running root filesystem is overwritten.

```sh
mtd -r write /tmp/openwrt.bin OS1
```

### 5. Post-Flash Verification
1. Wait **60–90 seconds** for the write and automatic reboot (and JFFS2 overlay formatting) to complete.
2. Renew DHCP on the Ethernet interface (`ipconfig /renew` on Windows) so your PC receives a `192.168.1.x` address.
3. Open the LuCI web portal at `http://192.168.1.1/cgi-bin/luci/` or connect via SSH (`ssh root@192.168.1.1`, no password initially):
   ```sh
   cat /etc/openwrt_release
   uname -a
   ```
   Expected output confirms `DISTRIB_RELEASE='25.12.2'` (`ramips/mt76x8`) on `Linux OpenWrt 6.12.74`.
4. Set a root password immediately in LuCI (`System -> Administration`) and enable Wi-Fi (`radio0`) under `Network -> Wireless`.
