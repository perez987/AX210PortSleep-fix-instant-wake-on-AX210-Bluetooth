# AX210PortSleep

> Tested on a single computer so far (Z390, AX210, macOS 26.7.5). Use at your own risk.

Stops a hackintosh with an Intel AX210 from waking up right after going to sleep,
without the GPRW patch, so that waking with a USB keyboard or mouse still works.
Before sleep it turns off Bluetooth and then the ports of its USB hub; after wake
it turns the ports back on and then Bluetooth, if it was on before.

**The order matters.** Cutting the port while Bluetooth is on can hang the card
until you shut the computer down and unplug it from power for several seconds. If
Bluetooth can't be turned off, the program doesn't cut anything.

Based on [BTPortSleep](https://github.com/laguillo/IntelBTUnified/issues/5), by *jzrodriguez98*.

## Requirements

- Bluetooth must be connected through a USB hub that `uhubctl` can control.
- Developer tools: `xcode-select --install`
- MacPorts and uhubctl: `sudo port install uhubctl` (this also installs `libusb` automatically; macOS 26 needs libusb 1.0.30 or later, so run `sudo port selfupdate && sudo port upgrade libusb` if yours is older)
- No GPRW patch in OpenCore
- Bluetooth must already work
- Kexts, NVRAM and boot-args: see [EFI-for-Bluetooth.md](EFI-for-Bluetooth.md).

Note: Why install `uhubctl` using MacPorts instead of Homebrew? Homebrew has stopped providing support for Intel-based Macs; while it can still be used, installation requires compiling the source code from scratch, which is a slow process.

## 1. Find the hub

`sudo /opt/local/sbin/uhubctl -f`

Look for the hub that has `[8087:0032]` on one of its ports and note its number,
for example `20-11`. It will be different on each computer. If it isn't listed,
this tool won't work for you.

**All ports of that hub are turned off.** Nothing else should be connected to it,
least of all your keyboard or mouse.

## 2. Test by hand before installing

**Turn Bluetooth off first** in Control Center and wait 5 seconds.
Replace `20-11` with your number:

`sudo /opt/local/sbin/uhubctl -e -f -l 20-11 -a off`

Put the Mac to sleep, wait two minutes and wake it with the USB keyboard or mouse.
Then:

`sudo /opt/local/sbin/uhubctl -e -f -l 20-11 -a on`

Wait 5 seconds, turn Bluetooth on and check that your devices connect.

If the Mac woke up by itself, don't install this: the cause is something else on
your computer.

## 3. Install

From this folder, with Bluetooth on and **without sudo**:

`sh install.sh 20-11`

macOS will ask for Bluetooth permission for AX210PortSleep: click Allow. The
installer then turns Bluetooth off and on once, and should report
`self-test passed`. Keep a USB keyboard or mouse at hand.

**Note**: The installer creates `~/Applications/AX210PortSleep.app`. It runs in the background: don't open or move it yourself.

If your Bluetooth device isn't `8087:0032`, add its ID:<br>`sh install.sh 20-11 8087:0033`

Log: `~/Library/Logs/AX210PortSleep.log`

## Uninstall

`sh uninstall.sh`

## Limitations

- The Mac can't be woken over Bluetooth, only over USB or with the power button.
- It only works while a user is logged in, not at the login screen.
- After wake, Bluetooth takes a few seconds to come back.
- If you install it again, macOS may ask for the permission again.

## License

- GPL-3.0, see [LICENSE](LICENSE). Based on `BTPortSleep`, by *jzrodriguez98*
- `uhubctl` is a separate tool, under its own license: [LICENSE-uhubctl](LICENSE-uhubctl.txt)
