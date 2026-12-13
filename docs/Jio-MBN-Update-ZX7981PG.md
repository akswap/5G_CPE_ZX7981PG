# Add the Jio India MBN on ZX7981PG

This guide uses a PC connected to the PG's LAN and runs QMI commands **on the router**. The tested modem reported `RG502Q-EU` with firmware `RG501QEUAAR12A01M4G_OCPU_ZM_04.001.04.001`. The tested Jio profile was `Commercial-Reliance` revision `202210211`. Other modem builds need their own compatibility check.

## 1. Connect and check the modem

Connect the PC to the PG by LAN or Wi-Fi. Open the router's WebUI AT console and run these one at a time. Wait for the final `OK` before sending the next command.

```text
AT+CGMM
AT+QGMR
AT+QMBNCFG="AutoSel"
AT+QMBNCFG="List"
```

Save the output locally. In a `List` row, the two flags after the index are selected and active. Record the active profile and its revision. Repeat the list if the console cuts off the response before `OK`. If the exact target revision is present, skip the upload. If a different modem model or build is reported, stop before importing. Keep a laptop or PC connected to the PG even if cellular internet drops.

From PowerShell, check SSH and the modem's QMI endpoint. Substitute your PG LAN IP if different.

```powershell
$pg = '192.168.88.1'
ssh "root@$pg" 'test -c /dev/cdc-wdm0 && ls -l /dev/cdc-wdm0'
```

Stop if the modem node is missing or SSH gives a host key warning. The tested setup used the PG's internal USB modem in QMI mode. A USB cable from the PC to the router was unnecessary.

## 2. Prepare the MBN and a rollback

Download `Commercial-Reliance-RG501Q-EU-PM.mbn` from the [PM India release assets](https://github.com/akswap/5G_CPE_ZX7981PM/releases/tag/ZX7981PM-9.9.3-SSH-IndiaZX7981PM-9.9.3-SSH-India). Only the MBN asset applies to this test. The PM router firmware is for the PM board.

```powershell
Get-FileHash .\Commercial-Reliance-RG501Q-EU-PM.mbn -Algorithm SHA256
```

Expected SHA-256 is `5b55440c23fde52ddd4ba23f7db25b65288dc8790c01dfec718fe6aed4f0d7e7`.

Keep your working profile installed throughout this procedure. The tested PG kept `ROW_Commercial` active during import. Save a copy of the original MBN from a matching modem firmware bundle or a verified modem export if available. `AT+QMBNCFG="List"` and `qmicli --pdc-list-configs=software` save inventories. Neither exports an MBN file. If you lack a verified binary backup, leave existing profiles installed and skip duplicate cleanup.

## 3. Prepare the exact QMI tool

The successful import used Debian 12 **libqmi-utils 1.32.2-1 for ARM64**, with its Debian ARM64 loader and shared libraries staged under `/tmp` on the PG. The commands below assemble that runtime with Docker and use it without installing packages on the router. Run them from PowerShell in the directory with the downloaded MBN. Docker needs ARM64 container support.

```powershell
docker run --rm --platform linux/arm64 --mount "type=bind,source=$($PWD.Path),target=/out" debian:bookworm-slim sh -ec 'apt-get update; mkdir /tmp/debs /tmp/qmi; cd /tmp/debs; apt-get download libqmi-utils=1.32.2-1 libqmi-glib5=1.32.2-1 libmbim-glib4 libqrtr-glib0 libglib2.0-0 libgudev-1.0-0 libudev1 libmount1 libblkid1 libpcre2-8 libselinux1 libffi8 libc6 zlib1g; for p in *.deb; do dpkg-deb -x "$p" /tmp/qmi; done; tar -czf /out/debian-qmi-tools.tar.gz -C /tmp/qmi lib usr'
ssh "root@$pg" 'mkdir -p /tmp/pg-mbn/qmi'
scp -O .\debian-qmi-tools.tar.gz .\Commercial-Reliance-RG501Q-EU-PM.mbn "root@${pg}:/tmp/pg-mbn/"
ssh "root@$pg"
```

If the package version or the ARM64 container is unavailable, stop and obtain the exact Debian ARM64 packages. The [qmicli 1.32 manual](https://freedesktop.org/software/libqmi/man/1.32.0/qmicli.1.html) documents the PDC options.

## 4. Save the inventory and load

Run the following in the PG SSH session. It briefly stops cellular service so the dialer releases QMI, then starts it again on normal completion or failure. LAN access stays up. Run this during a maintenance window. This command only stages the profile in the modem. It does not select it.

```sh
(
    set -e
    cd /tmp/pg-mbn
    tar -xzf debian-qmi-tools.tar.gz -C qmi
    q="$PWD/qmi"
    qm() {
        LC_ALL=C "$q/lib/aarch64-linux-gnu/ld-linux-aarch64.so.1" \
            --library-path "$q/lib/aarch64-linux-gnu:$q/usr/lib/aarch64-linux-gnu" \
            "$q/usr/bin/qmicli" "$@"
    }
    qm --version
    qm --help-pdc | grep -F -- '--pdc-load-config'
    echo '5b55440c23fde52ddd4ba23f7db25b65288dc8790c01dfec718fe6aed4f0d7e7  Commercial-Reliance-RG501Q-EU-PM.mbn' | sha256sum -c -
    /etc/init.d/lte status | grep -qx running
    trap '/etc/init.d/lte start' EXIT
    trap 'exit 1' HUP INT TERM
    /etc/init.d/lte stop
    sleep 2
    qm -d /dev/cdc-wdm0 --device-open-qmi --pdc-list-configs=software > before-pdc.txt
    cat before-pdc.txt
    qm -d /dev/cdc-wdm0 --device-open-qmi \
        "--pdc-load-config=$PWD/Commercial-Reliance-RG501Q-EU-PM.mbn"
    qm -d /dev/cdc-wdm0 --device-open-qmi --pdc-list-configs=software > after-pdc.txt
    cat after-pdc.txt
)
```

Copy the inventories to the PC before a reboot clears `/tmp`. Back in PowerShell:

```powershell
scp -O "root@${pg}:/tmp/pg-mbn/before-pdc.txt" .
scp -O "root@${pg}:/tmp/pg-mbn/after-pdc.txt" .
```

## 5. Verify, select and test

Wait for the modem console to answer again. Run `AT+QMBNCFG="List"` and look for `Commercial-Reliance` with revision `202210211`. The selected and active flags on your old working profile should still be unchanged. If both Reliance revisions show under the same name, stop before selecting by name. That AT command cannot distinguish the revisions. Keep both profiles and the working data path until someone can verify the exact PDC IDs against your binary backups.

If exactly one Reliance entry is present and it is revision `202210211`, record the original AutoSel setting and run:

```text
AT+QMBNCFG="AutoSel",0
AT+QMBNCFG="Select","Commercial-Reliance"
AT+CFUN=1,1
```

Wait for `OK` after each command. If selection fails, stop and do not reset. After restart, verify with:

```text
AT+QMBNCFG="List"
AT+QENG="servingcell"
AT+CGCONTRDP
```

Check the selected and active flags, Jio `NR5G-SA`, and a live data session. For a data check, disconnect wired WAN temporarily and load a site from a PG LAN client.

## 6. Roll back

If `ROW_Commercial` was your original active profile, select it again:

```text
AT+QMBNCFG="AutoSel",0
AT+QMBNCFG="Select","ROW_Commercial"
AT+CFUN=1,1
AT+QMBNCFG="List"
```

Send the last command after the modem has restarted. Substitute your recorded profile name only if it appears exactly once. After the original profile is active and data works, restore `AutoSel` to `1` if that was your starting value. A router settings restore or firmware flash alone does not roll back the modem's MBN store.
