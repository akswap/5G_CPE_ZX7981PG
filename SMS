## Fix: Incoming SMS Not Showing in Web UI (Outgoing SMS Works)

Tested & verified on:
- **ZX7981PG** (`Quectel RG501Q-EU`, `RG501QEUAAR12A01M4G_OCPU_ZM_04.001.04.001`, Airtel)
- **ZX7981PM** (Jio True5G NR5G-SA)

### Root Cause
- Modem's internal storage **`"ME"`** (`0/127`) silently drops / fails to store incoming MT-SMS.
- SIM storage **`"SM"`** (`0/25`) receives and stores all incoming SMS properly.
- Router daemon **`lteat`** contains hardcoded `AT+CPMS="ME","ME","ME"`, so after a reboot or reset it can revert back to `"ME"` and show an empty Inbox even when the carrier is delivering SMS normally.
- (Confirmed using `AT+CNMI=2,2,0,0,0` which streamed `+CMT:` live immediately, and `AT+CPMS="SM","SM","SM"` which populated the router Web UI `INCOMING` list.)

### Quick Diagnostic (Read-Only)
```sh
DEV=/dev/ttyUSB3
for c in 'AT+CPMS?' 'AT+CNMI?' 'AT+CMGF?' 'AT+CGSMS?' 'AT+QURCCFG="urcport"' 'AT+QINDCFG="smsincoming"'; do
  echo "=== $c ==="
  (printf '%s\r\n' "$c"; sleep 1) | microcom -t 2000 "$DEV"
done
```

### One-Time Fix (Switch Storage to SIM `"SM"` & Save to NV)
```sh
DEV=/dev/ttyUSB3
(printf 'AT+CPMS="SM","SM","SM"\r\n'; sleep 1) | microcom -t 2000 "$DEV"
(printf 'AT+CNMI=2,1,0,0,0\r\n'; sleep 1) | microcom -t 2000 "$DEV"
(printf 'AT+CSAS=0\r\n'; sleep 1) | microcom -t 2000 "$DEV"
```

### Reboot-Persistent Fix (`/etc/rc.local`)
Add this before `exit 0` in `/etc/rc.local` so `lteat` cannot leave storage stuck on `"ME"` after a reboot:
```sh
(sleep 45; printf 'AT+CPMS="SM","SM","SM"\r\n' | microcom -t 2000 /dev/ttyUSB3 >/dev/null; printf 'AT+CNMI=2,1,0,0,0\r\n' | microcom -t 2000 /dev/ttyUSB3 >/dev/null) &
```

### Check / Read Stored SMS via SSH
```sh
(printf 'AT+CPMS="SM","SM","SM"\r\n'; sleep 1) | microcom -t 2000 /dev/ttyUSB3 >/dev/null
(printf 'AT+CMGL=4\r\n'; sleep 2) | microcom -t 3000 /dev/ttyUSB3
```

### Rollback (Revert to Modem `"ME"`)
```sh
DEV=/dev/ttyUSB3
(printf 'AT+CPMS="ME","ME","ME"\r\n'; sleep 1) | microcom -t 2000 "$DEV"
(printf 'AT+CNMI=2,1,0,0,0\r\n'; sleep 1) | microcom -t 2000 "$DEV"
(printf 'AT+CSAS=0\r\n'; sleep 1) | microcom -t 2000 "$DEV"
sed -i '/CPMS="SM"/d' /etc/rc.local
```

### Limitation & Optional Archive Note
- SIM (`"SM"`) capacity is hardware-limited (typically **25 SMS**). Delete old OTPs/messages periodically from the Web UI, or run a cron job with `while IFS= read -r LINE` to archive `AT+CMGL=4` PDUs to `/root/sms_archive.log` and prune oldest entries when `COUNT >= 20`.
