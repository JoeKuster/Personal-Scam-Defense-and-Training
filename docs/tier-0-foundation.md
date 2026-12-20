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

## Official how-to guides

| Task | Android | iPhone and iPad | Windows | Mac |
| --- | --- | --- | --- | --- |
| Update the system | [Google](https://support.google.com/android/answer/7680439) | [Apple](https://support.apple.com/en-us/118575) | [Microsoft](https://support.microsoft.com/en-us/windows/install-windows-updates-3c5ae7fc-9fb6-9af1-1984-b5e0412c556a) | [Apple](https://support.apple.com/en-us/108382) |
| Find, lock, or erase a lost device | [Find Hub](https://support.google.com/accounts/answer/6160491) | [Find My](https://support.apple.com/find-my) | [Find my device](https://support.microsoft.com/en-us/account-billing/find-and-lock-a-lost-windows-device-890bf25e-b8ba-d3fe-8253-e98a12f26316) | [Find My](https://support.apple.com/find-my) |
| Review account security and recovery details | [Google Security Checkup](https://myaccount.google.com/security-checkup) | [Apple Account security](https://support.apple.com/en-us/102614) | [Microsoft account security](https://account.microsoft.com/security) | Same as iPhone |
| Check built-in protection | [Play Protect](https://support.google.com/googleplay/answer/2812853) | Built in | [Windows Security](https://support.microsoft.com/en-us/windows/stay-protected-with-the-windows-security-app-2ae0363d-0ada-c064-8b56-6a39afb6a963) | Built in |

Check support dates for any device at [endoflife.date](https://endoflife.date/).

## Next

- More free options for each job: [free tools](free-tools.md).
- Unfamiliar word? See the [glossary](glossary.md).
- Ready for more: [Tier 1: Family basics](tier-1-family-basics.md).

**Ask your AI assistant:** "Walk me through checking whether my [phone model] still gets security updates, one step at a time, and tell me where the maker publishes its update list." More in the [prompts folder](../prompts/README.md).
