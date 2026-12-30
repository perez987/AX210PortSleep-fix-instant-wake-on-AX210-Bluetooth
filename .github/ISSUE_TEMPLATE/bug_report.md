---
name: Problem report
about: Something doesn't work with sleep, wake or Bluetooth
---

<!-- Please fill in every section: without this it is hard to find the cause.
     Remove any serial numbers before posting, and don't attach your config.plist. -->

## What happens

<!-- For example: the Mac wakes up by itself, or Bluetooth doesn't come back after wake. -->

## When it happened

<!-- Date and time you put the Mac to sleep and time it woke up. They are needed to find
     that sleep in the log. Say too if it was from the Apple menu, the power button or idle. -->

- Sleep:
- Wake:
- How it went to sleep:

## Your computer

- Motherboard and CPU:
- macOS version:
- Bluetooth card and USB ID (for example, AX210, 8087:0032):
- Does the manual test in step 2 of the README work? (yes / no / not tried)

## USB hubs

<!-- Shows whether Bluetooth is connected through a hub that uhubctl can control.
     Paste the output of: sudo /opt/local/sbin/uhubctl -f -->

```text

```

## Log

<!-- Shows what the service did at each sleep and wake. Copy it before installing again:
     the installer clears it. Paste the output of: cat ~/Library/Logs/AX210PortSleep.log -->

```text

```
