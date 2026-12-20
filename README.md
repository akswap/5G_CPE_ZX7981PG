# ZX7981PG 5G CPE firmware and recovery

**Recommended · 9.6.1 SFE-CM-Off** for the tested ZX7981PG dual-UBI hardware. This build addresses download stalls over 464XLAT and IPv6 return-path failures when a second router sits behind the PG.

[![Download ZX7981PG-9.6.1-464XLAT-IPv6-128-SFE-CM-Off-Signed-sysupgrade.bin](https://img.shields.io/badge/Download-9.6.1%20SFE%20CM%20Off-16803c?style=for-the-badge)](https://github.com/akswap/5G_CPE_ZX7981PG/releases/download/v9.6.1-ipv6-128-sfe-cm-off/ZX7981PG-9.6.1-464XLAT-IPv6-128-SFE-CM-Off-Signed-sysupgrade.bin)

[Release notes](https://github.com/akswap/5G_CPE_ZX7981PG/releases/tag/v9.6.1-ipv6-128-sfe-cm-off) · [All releases](https://github.com/akswap/5G_CPE_ZX7981PG/releases) · [Recovery guide](docs/UART-TFTP-Recovery.md)

> [!CAUTION]
> Community firmware for **ZX7981PG only**. Never install these images on ZX7981PM. Confirm your board revision and dual-UBI layout, back up settings and calibration data privately, and have a recovery method ready. Use wired LAN and stable power. Stop if WebUI validation fails.

## Choose a firmware

| Build | When to use it | Direct download |
|---|---|---|
| **9.6.1 SFE-CM-Off** | Recommended for daily use on the tested setup. Lightweight Home page, automatic cellular 464XLAT, IPv6 /128 fix and Shortcut-FE manager blocked. | [![Download ZX7981PG-9.6.1-464XLAT-IPv6-128-SFE-CM-Off-Signed-sysupgrade.bin](https://img.shields.io/badge/Download-9.6.1%20SFE%20CM%20Off-16803c?style=for-the-badge)](https://github.com/akswap/5G_CPE_ZX7981PG/releases/download/v9.6.1-ipv6-128-sfe-cm-off/ZX7981PG-9.6.1-464XLAT-IPv6-128-SFE-CM-Off-Signed-sysupgrade.bin) |
| [10.0.0 DualStack](docs/ZX7981PG-10.0.0-Firmware-Changelog.md) | Alternative for the 10.x WebUI and dual-stack features. The 9.6.1 fixes below apply to the recommended build. | [![Download ZX7981PG-10.0.0-Final-IPv6-IPV4-DualStack-sysupgrade.bin](https://img.shields.io/badge/Download-10.0.0%20DualStack-0969da?style=for-the-badge)](https://github.com/akswap/5G_CPE_ZX7981PG/releases/download/ZX7981PG-10.0.0-IPv4-DNS-Jio-LB/ZX7981PG-10.0.0-Final-IPv6-IPV4-DualStack-sysupgrade.bin) |
| [9.6.1 stock](https://github.com/akswap/5G_CPE_ZX7981PG/releases/tag/ZX7981PG) | Original image used in the documented UART/TFTP recovery. | [![Download ZX7981PG-9.6.1-260730-143345-sysupgrade.bin](https://img.shields.io/badge/Download-9.6.1%20Stock-59636e?style=for-the-badge)](https://github.com/akswap/5G_CPE_ZX7981PG/releases/download/ZX7981PG/ZX7981PG-9.6.1-260730-143345-sysupgrade.bin) |

<details>
<summary>SHA-256 checksums for the three downloads</summary>

```text
dd8944697c4b9860735bfa85326e9377ce13e8d6091c79d4932c60569a7ae838  ZX7981PG-9.6.1-464XLAT-IPv6-128-SFE-CM-Off-Signed-sysupgrade.bin
6c8775d4e3cdf68ec2962a5b2df33c3b70f62e53ef1fe7d989b4e79df48fbf95  ZX7981PG-10.0.0-Final-IPv6-IPV4-DualStack-sysupgrade.bin
f81ffcf83610b20e733f186d7d3971f82bed8e3ed13a35d916d16b1f132c4eed  ZX7981PG-9.6.1-260730-143345-sysupgrade.bin
```

</details>

## What changed in 9.6.1 SFE-CM-Off

| Area | Included fixes |
|---|---|
| Download stalls | Blocks automatic loading of `shortcut_fe_cm` at boot and on service restarts. Preserves firewall restart behavior. The two engine modules may still appear in `lsmod`. |
| IPv6 forwarding | Exempts only the uplink's own /128 addresses from MASQUERADE. Forwarded clients sharing its /64 now get translated. Rules refresh as WAN6 and cellular IPv6 change. |
| Cellular startup | Starts the QMI driver early and applies `force_link` on `lte0` and `lte06`. Includes Airtel dual-stack recovery. Wired DHCPv6 runs with wired CLAT off. |
| Jio and 464XLAT | When enabled, CLAT starts on IPv6-only cellular service with NAT64. A usable native cellular IPv4 address and default route suppress CLAT or remove it if the lease arrives late. Wired IPv4 does not suppress cellular CLAT. Includes prefix fallback, return packet marking and recovery without the delayed IPv6 restart. |
| Load balancing | Applies WAN priority, cellular priority or weighted balancing to HTTPS and default traffic. Disables HTTPS stickiness so parallel connections can use different links. Includes separate IPv4/IPv6 tracking, saved targets, CLAT weight sync, failover membership and a balance-mode boot check. |
| Home dashboard | Shows Internet status, active uplinks, separate WAN and cellular speeds every two seconds, cellular IPv4, DNS and uptime. Displays SA PCC and NSA PSCell, filters stale LTE rows in SA mode and avoids extra MIMO polling. |

### Installation and checks

Use **Keep Settings** on a compatible 9.6.1 upgrade to preserve your configuration. The fixes are built in. No extra patch archive is required. A fresh install defaults to `jionet`, Auto radio mode and 40% WAN / 60% cellular weights for balanced mode. For Airtel, select `airtelgprs.com` and IPv4/IPv6. First-boot defaults enable cellular CLAT for jionet and disable it for airtelgprs.com.

After reboot, run `lsmod | grep shortcut_fe` and confirm that `shortcut_fe_cm` is absent. Check IPv4 and IPv6 using the commands below. The displayed base version remains 9.6.1.

### Observed results

On the tested PG, the installed kernel and root filesystem matched the signed image. The manager stayed off after reboot. IPv4 over CLAT and native IPv6 each returned 16/16 pings.

With **PG LAN connected to PM WAN** and load balancing enabled on PM, the PM dashboard showed 236.69 Mbps from PG plus 287.92 Mbps from PM cellular, **524.61 Mbps combined** during a multi-connection download. This is a two-router snapshot. Speeds vary with signal, network load and server.

## Tested hardware and modem identification

These are the values returned by the actual recovered/tested unit, not values inferred from the product name:

| Item | Device-reported value | AT command |
|---|---|---|
| CPE product | `ZX7981PG` | Router product/UI identification |
| Modem manufacturer | `Quectel` | `AT+CGMI` |
| Modem model | `RG502Q-EU` | `ATI` / `AT+CGMM` |
| Firmware revision | `RG501QEUAAR12A01M4G_OCPU_ZM` | `AT+CGMR` |
| Full firmware build | `RG501QEUAAR12A01M4G_OCPU_ZM_04.001.04.001` | `AT+QGMR` |
| Modem hardware revision | Not reported (`ERROR`) | `AT+QHWVER` is unsupported on the tested firmware |

The `RG502Q-EU` model string and `RG501Q...` firmware identifier are both reported by the same tested modem. Do not rename or “correct” either value in documentation. `AT+QHWVER` returning `ERROR` only means that command is unsupported; it does not indicate faulty hardware. Other ZX7981PG production batches may contain a different module or firmware; verify every unit with AT commands.

```sh
ubus -t 10 call lteat send '{"cmd":"ATI"}'
ubus -t 10 call lteat send '{"cmd":"AT+CGMM"}'
ubus -t 10 call lteat send '{"cmd":"AT+CGMR"}'
ubus -t 10 call lteat send '{"cmd":"AT+QGMR"}'
ubus -t 10 call lteat send '{"cmd":"AT+QHWVER"}'
```

## Guides

| Guide | Purpose |
|---|---|
| [UART/TFTP recovery](docs/UART-TFTP-Recovery.md) | Recover the router through MediaTek U-Boot using a verified firmware image |
| [Jio 5G SA setup](docs/Jio-5G-SA-Setup.md) | Historical manual recovery and setup for `jionet`, IPv6-only PDP, n78 and 464XLAT |
| [Airtel 5G NSA setup](docs/Airtel-5G-NSA-Setup.md) | Configure dual stack and distinguish LTE carrier aggregation from active NSA |

## SIM switching and modem profiles

**ZX7981PG users should check the modem profiles before switching SIMs.** With `AutoSel=1`, the modem can select a compatible MBN when the SIM changes. This depends on the profiles installed in the modem and how its firmware matches them to the SIM. The router firmware does not install a missing carrier profile.

| SIM | Expected active profile on the tested setup |
|---|---|
| Jio | `Commercial-Reliance` |
| Airtel | `ROW_Commercial` |
| Other operators | Check the active profile. Some use `ROW_Commercial`, others may have their own carrier profile. |

Check these values in the AT console after the SIM registers.

```text
AT+QMBNCFG="AutoSel"
AT+QMBNCFG="List"
```

Check the **active** flag as well as the selected flag. If Jio is missing its compatible profile, review the [PG MBN guide](docs/Jio-MBN-Update-ZX7981PG.md) before importing anything. Manual selection with `AutoSel=0` in the older guides was a recovery procedure. It disables automatic switching. Leave a working automatic setup alone.

The tested **ZX7981PM** already switched between Jio and Airtel with its default profiles. No manual MBN change was needed on that unit.

## Tested operator profiles

| Operator | APN | `lte.main.ipv6` | Expected dial command |
|---|---|---:|---|
| Jio | `jionet` | `2` | `quectel-CM -6 -s jionet` |
| Airtel | `airtelgprs.com` | `1` | `quectel-CM -4 -6 -s airtelgprs.com` |
| Vi | `www` | `1` | `quectel-CM -4 -6 -s www` |

Jio was tested on **NR5G-SA TDD n78** with a native IPv6 session and OpenWrt-created 464XLAT interface for IPv4 compatibility. Airtel NSA requires an LTE anchor and an attached n78 secondary carrier.


> [!IMPORTANT]
> Validate operator settings on your exact firmware and keep SSH/UART recovery access available.

After a SIM change, confirm the APN, PDP type and active radio bands on your unit.

## Quick Jio status check

```sh
uci -q get lte.main.apn
uci -q get lte.main.ipv6
ps w | grep -E '[l]teat|[q]uectel-CM|[4]64xlat'
ubus -t 10 call lteat send '{"cmd":"AT+QENG=\"servingcell\""}'
ubus -t 8 call lteat send '{"cmd":"AT+CGPADDR=1"}'
ip -6 addr show dev wwan0_1 scope global
ip -6 route show default
ping6 -c 4 2405:200:800::11
ping -c 4 1.1.1.1
```

## Jio India MBN update

[Step-by-step ZX7981PG modem profile guide](docs/Jio-MBN-Update-ZX7981PG.md)

## Recovery firmware

The successful UART/TFTP recovery used:

```text
ZX7981PG-9.6.1-260730-143345-sysupgrade.bin
Size: 19,857,408 bytes (0x12f0000)
SHA-256: f81ffcf83610b20e733f186d7d3971f82bed8e3ed13a35d916d16b1f132c4eed
```

See the [GitHub release](https://github.com/akswap/5G_CPE_ZX7981PG/releases/tag/ZX7981PG) and verify the checksum before flashing. Use only `mtkupgrade fw` for the documented recovery path; do not flash BL2/FIP or run raw erase commands.

## UART reference

![ZX7981PG UART connection points](images/5fcb0645-1030-45e0-8796-3f92b7337452.png)

Only connect router `TX -> adapter RX`, router `RX -> adapter TX` and `GND -> GND`. Do not connect `3V3` or `VCC`.

## Privacy and contributions

Before posting logs or screenshots, remove IMEI, IMSI, ICCID, SIM phone number, MAC addresses and public IP addresses.

When reporting a result, include the router firmware version, modem model/firmware, operator, RAT, band, relevant AT output and whether the test was performed while data traffic was active.
