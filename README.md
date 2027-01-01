# Canon LBP2900 on Linux, shared with Windows, Android and iPhone

Use a Canon LBP2900 (USB, CAPT) on a Linux host through CUPS and share it on the home network.

Replace these placeholders with your own values:
- `printserver`: hostname of the Linux host
- `192.0.2.10` and `192.0.2.0/24`: its IP address and your LAN range
- `YOUR_SERIAL`: the serial shown by `lpinfo -v`

## Overview
- Printer: Canon LBP2900, on USB. Host used: Ubuntu 26.04 with CUPS 2.4.16.
- CUPS queue: `Canon_LBP2900`, A4, shared with 192.0.2.0/24 only.
- Address: `http://192.0.2.10:631/printers/Canon_LBP2900`
- Driver: open-source captdriver plus the patch in this repo. Canon's own Linux driver did not work on this host.
- **The printer this was made for fails on back-to-back pages.** The patch ends the printer job after every page
  and waits 5 s. Keep this in any rebuild.

## Files next to this note
- `captdriver-lbp2900.patch`: driver changes
- `Canon_LBP2900.ppd`: printer description file used by the queue

On the host: source `/usr/local/src/captdriver-lbp2900`, filter `/usr/lib/cups/filter/rastertocapt`.

## Reinstall
Copy the patch and PPD to `/root/` on the Linux host, then as root:

```sh
apt-get install -y --no-install-recommends git make gcc automake autoconf \
  cups cups-filters avahi-daemon libcups2-dev libcupsimage2-dev

git clone https://github.com/mounaiban/captdriver.git /usr/local/src/captdriver-lbp2900
cd /usr/local/src/captdriver-lbp2900
git checkout 62719249ac34633338be54bc74beddd0e7003d38
git apply /root/captdriver-lbp2900.patch
aclocal && autoconf && automake --add-missing && ./configure && make
install -o root -g root -m 755 src/rastertocapt /usr/lib/cups/filter/rastertocapt

lpinfo -v | grep -i canon      # shows the usb:// address
lpadmin -p Canon_LBP2900 -E -v 'usb://Canon/LBP2900?serial=YOUR_SERIAL' \
  -P /root/Canon_LBP2900.ppd -D 'Canon LBP2900 (captdriver)' \
  -o PageSize=A4 -o printer-error-policy=abort-job -o printer-is-shared=true
```

### /etc/cups/cupsd.conf
Replace `Listen localhost:631` and `Browsing No` with:

```
Port 631
ServerAlias printserver.local
Browsing Yes
ReadyPaperSizes A4
```

Add at the end:

```
<Location /printers/Canon_LBP2900>
  Order allow,deny
  Allow from 127.0.0.1
  Allow from 192.0.2.0/24
  Allow from [fe80::]/10
</Location>
```

`ReadyPaperSizes A4` stops iPhones being told that only US paper is loaded.

### /etc/cups/cups-files.conf
Add `TempDir /tmp`, if `/tmp` is in memory (`findmnt -no FSTYPE /tmp` prints `tmpfs`).
Converting a page needs temporary space. By default that is on the disk under `/var/spool/cups/tmp`, so a full disk
gives an empty job that still shows as completed.

### /etc/avahi/avahi-daemon.conf
Under `[publish]` add `publish-a-on-ipv6=yes`. Keep `use-ipv6=yes`.
The Android phone only received printserver's IPv6 announcements and needs the IPv4 address in them.
With `use-ipv6=no` it found nothing.

Apply: `cupsd -t && systemctl restart avahi-daemon cups`

If the host's name or IP changes, update `ServerAlias`, the `Allow` range and the Windows printer address.

## Devices
- **Windows**, in an administrator PowerShell:
  `Add-Printer -Name Canon_LBP2900 -DriverName "Microsoft IPP Class Driver" -PortName "http://192.0.2.10:631/printers/Canon_LBP2900"`
  If the port does not exist, use Settings > Add printer > "Select a shared printer by name" with that address.
  Set the paper to A4.
- **Android**: nothing to add. Print > All printers > "Canon LBP2900 (captdriver) @ printserver" > A4.
- **iPhone/iPad**: Share > Print > same printer. Tested and working.

## Troubleshooting
| Problem | Do this |
|---|---|
| Status | `lpstat -p Canon_LBP2900; lpstat -o; lsusb \| grep -i canon` |
| Queue paused after unplugging | Normally resumes itself; else `cupsenable Canon_LBP2900` |
| Job stuck, or stalls after a cancel | `cancel -a Canon_LBP2900`, power-cycle the printer, print one page |
| Missing on Android | Check Wi-Fi, reopen the print screen, check the avahi setting. With adb: `dumpsys servicediscovery` must show `ip4: [192.0.2.10]` |
| iPhone job finishes, no paper | Check whether its URF file header says 0 pages; that converted to an empty page in a test |
| Job completes but nothing prints, log says `CAPT: no pages in job` | Run `df -h /`. If the disk is full, free space and check `TempDir` above. Incoming jobs are still saved to the disk, so `TempDir` alone does not replace free space. Reprint with `lp -i JOB_NUMBER -H restart` |
| Errors | `/var/log/cups/error_log`; use `cupsctl --debug-logging`, then `cupsctl --no-debug-logging` |

A CUPS upgrade may eventually drop PPD drivers (CUPS already warns about this). If printing breaks
after an upgrade, check that first.

## Undo
Back up `/etc/cups/cupsd.conf`, `/etc/cups/cups-files.conf` and `/etc/avahi/avahi-daemon.conf` before editing, and restore them to undo.

## Tested
- Prints completed from Windows, two Android phones and an iPhone.
- Patch and build commands: clean rebuild on the host worked. The package install, `lpadmin` and
  Windows commands were not re-run from this note on a fresh machine.
- `TempDir /tmp`: a page that had failed on a full disk printed after this change, with the disk still full.
- Not tested: automatic resume after running out of paper.

## Credits and licence
The patch modifies [captdriver](https://github.com/mounaiban/captdriver) (Alexey Galakhov, Moses Chong and
contributors), and the PPD is generated from it. Licensed under GPL-3.0, see `LICENSE`.
Not affiliated with Canon.
