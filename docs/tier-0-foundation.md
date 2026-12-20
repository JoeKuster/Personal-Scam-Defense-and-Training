# Tier 0: Foundation

**Cost:** $0. **Time:** about 1 hour per device. **Goal:** a supported, updated, locked, backed-up device with a working way to recover accounts.

Nothing in higher tiers can fix a device that no longer gets security updates. Do this tier first, for every device.

## Controls

| Control | Phone (Android or iPhone) | Computer (Windows or Mac) |
| --- | --- | --- |
| Device still supported | Check the maker's security update list (see [device health check](../playbooks/device-health-check.md)) | Check the OS version is still supported |
| Automatic updates | System updates and app updates set to automatic | Windows Update or macOS updates set to automatic |
| Screen lock | 6+ digit PIN or biometrics, lock after a few minutes | PIN, password or biometrics, lock on sleep |
| Built-in protection | Google Play Protect or Apple's built-in protections on | Microsoft Defender Antivirus and SmartScreen on (Windows), XProtect and Gatekeeper on (Mac) |
| Backups | Photos, contacts and messages backed up to the platform's cloud | Documents, Desktop and Pictures backed up to cloud storage or an external drive |
| Account recovery | Recovery phone and email current on the main account (Google or Apple) | Same for the Microsoft or Apple account |
| Find my device | On | On |

## Steps

1. Run the [device health check](../playbooks/device-health-check.md). Record results in [templates/device-inventory.csv](../templates/device-inventory.csv).
2. Turn on automatic updates and install anything pending. Reboot.
3. Set a screen lock the protected user can remember.
4. Turn on cloud backup and confirm a backup completed today.
5. Confirm the recovery phone and email on the main account. Write the recovery details down for the helper's records.
6. Turn on Find My Device (Android), Find My (Apple), or Find my device (Windows).

## Exit check

- [ ] Every device passes the health check, or has a replacement date.
- [ ] Updates are automatic and current.
- [ ] A backup from today exists and was spot-checked.
- [ ] Account recovery works.
