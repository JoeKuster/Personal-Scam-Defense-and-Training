# Playbook: managed enrollment (Tier 2)

![Bring a device under management, step by step.](../assets/headers/playbooks-managed-enrollment.svg)

Checked December 2026.

Step-by-step setup for one protected user with an Android phone and a Windows laptop, using Microsoft Intune Plan 1 and Defender for Endpoint Plan 1. Plan about one day of setup, a half-day [dry run](dry-run.md), and about 2 hours in person for enrollment.

## Phase 1: Tenant preparation

1. **Background account.** Create the protected user as a member (not a guest) in the helper's Microsoft Entra tenant. Use a short user name on a custom domain that looks nothing like their personal email. Set a long random password and keep it in the helper's vault, not the user's. Set usage location (license assignment needs it). Assign no admin roles.
2. **Check tenant-wide policies.** Look for Conditional Access or other policies built for the helper's own use (required VPN clients, compliant or hybrid-joined devices, location rules). Exclude the protected user wherever they would block enrollment. Cover their MFA with security defaults or per-user MFA.
3. **Groups.** Create one user group and one device group per platform for protected users. Target every policy at these groups only.
4. **Windows edition.** Confirm each laptop runs Windows 10 or 11 Pro, Enterprise, or Education. Defender for Endpoint does not support Home ([Microsoft](https://learn.microsoft.com/defender-endpoint/minimum-requirements)). Upgrade Home to Pro before enrollment day.
5. **Licenses.** Buy and assign Intune Plan 1 and Defender for Endpoint Plan 1, after the [device health check](device-health-check.md) passes.
6. **Defender licensing.** In the Defender portal, open Settings > Endpoints > Licenses. If the tenant also has Plan 2, use mixed mode and tag the protected user's devices as Plan 1.
7. **Managed Google Play.** Connect it in Intune (Tenant administration > Connectors and tokens) with a dedicated Google account.
8. **Intune and Defender connection.** Turn on the Intune connection in Defender, then the Defender connector in Intune for Android and Windows.
9. **Enrollment.** Turn on Android Enterprise corporate-owned, fully managed user devices and print the QR code. Treat it like a password. For Windows, set MDM user scope to the protected user group and allow personally owned Windows enrollment.

## Phase 2: Filtering DNS

1. Create a configuration in the filtering DNS service for the protected user.
2. Turn on every security protection, one ad and tracker list, and the option that blocks VPN and proxy bypass methods.
3. Note the per-device hostnames for Android Private DNS and the DNS-over-HTTPS address for Windows.

## Phase 3: Policies

**Android fully managed device restrictions**

- Factory reset: Not configured (never Block on Samsung, or Intune wipes cannot complete).
- Developer settings: Block. Unknown sources: blocked by default, confirm it stays blocked.
- Allow access to all apps in Google Play store: Not configured (approved apps only).
- Add and remove accounts: allow Google accounts for photos, contacts and backup. Test that this does not open the public store.
- Private DNS: specified host, the filtering DNS hostname.
- Screen capture: Allow (remote assist needs it).
- Password: 6+ digit PIN or biometrics. System updates: automatic.
- Disable the second app store as a system app (for example the Galaxy Store on Samsung).

**Android apps:** approve and assign from the [app allow-list](app-allowlist.md). Required: Microsoft Defender, the chosen browser, the password manager, the remote-assist app, backup apps, the user's email app.

**Defender on Android:** an app configuration policy that auto-grants location and notifications and turns on web protection, plus an always-on VPN profile using Defender.

**Compliance (Android):** minimum OS Android 10, PIN required, Defender machine risk score Low or below, notify the helper after 1 day.

**Windows:** Defender onboarding through the connector, antivirus with cloud protection high and potentially unwanted apps blocked, tamper protection, attack surface reduction rules in Block mode, SmartScreen on with no override, the browser's policies imported through ADMX (forced ad blocking, extension allow-list, DNS-over-HTTPS), an update ring with short deadlines, BitLocker required, and common scammer remote tools blocked.

## Phase 4: Backup before the reset

A reset erases the phone, so this phase needs a real second copy, not only a sync. Background: [backups](../docs/backups.md).

1. Turn on and run the phone's cloud backup (device data, messages, call history, contacts). Confirm today's date on the backup.
2. Turn on photo backup and wait until it finishes.
3. Export text messages separately with a backup app and keep a copy off the phone. Fully managed QR setup skips the platform's restore step.
4. Make sure contacts are saved to the cloud account, not the SIM or phone.
5. Move saved passwords into the password manager. List every authenticator app and account that texts codes to this phone, and move or record recovery codes.
6. **Prove you can get back in before you erase.** On a second device, sign in to the user's Google account using a method that does not need this phone: printed backup codes, a security key, or another signed-in device. Do not reset until this works.
7. Back up chat apps from inside each app (for example WhatsApp and Signal). Note which bank apps will need to be registered again. Empty any secure or private folder. Check for passkeys stored only on this phone.
8. If the phone uses an eSIM, check the reset screen for an option to keep it, and do not erase it. Have the carrier account PIN ready in case the number must be re-issued. Test how a remote wipe treats the eSIM during the [dry run](dry-run.md).
9. Right before the reset, remove the Google and maker accounts so factory reset protection does not lock the phone. Confirm the user knows their Google password.

## Phase 5: Enrollment day (phone)

1. **Consent.** Go through [what the helper can and cannot see](../docs/microsoft-tenant-example.md#what-the-helper-can-and-cannot-see), explain that the phone will show a notice saying it is managed by an organization, and that they can end the arrangement at any time. Say plainly: the "organization" on that notice is me and nobody else. There is no IT department, and nobody will ever call from it. Name the tenant so that is obvious, for example with the helper's own name. Get a clear yes.
2. **Reset.** Factory data reset.
3. **Enroll.** At the welcome screen, tap the same spot repeatedly (usually 5 or 6 times; [Microsoft](https://learn.microsoft.com/intune/device-enrollment/android/ref-corporate-methods)), scan the QR code, join Wi-Fi, sign in with the background account (the helper types it), and set the PIN together. Register the background account's sign-in method on a device the helper holds (a security key or the helper's own authenticator), not on the protected user's phone, where your enrollment flow allows it. Tell the user that this phone should never ask them to approve a sign-in they did not start.
4. **Apps.** Wait for required apps, then open Defender, finish onboarding and grant permissions.
5. **Restore.** Add the user's Google account, let photos and contacts sync, restore messages, set the default messaging app.
6. **Setup.** Password manager with autofill, browser set as default, remote-assist app (see the [remote assist playbook](remote-assist.md)) with permissions granted and a test session.

**Verify before handing the phone back**

| Test | Expected result |
| --- | --- |
| Private DNS setting | Shows the filtering hostname and cannot be changed |
| The DNS provider's test page | Filtering active, correct device name |
| An ad-heavy site | Ads blocked, queries in the DNS log |
| Microsoft's Android web protection test URL | Blocked by Defender |
| Download and open an APK | Install blocked |
| Open the store | Only approved apps |
| Intune and Defender portals | Device compliant and onboarded |

Afterward, revoke or replace the enrollment token and shred the printed QR code.

## Phase 6: Laptop (Windows, MDM-only)

Prerequisite: Windows Pro or higher (Phase 1). On Windows Home, Defender onboarding fails.

1. Create a separate local admin for the helper and store its password in the helper's vault.
2. Change the protected user's account to Standard.
3. Signed in as the user: Settings > Accounts > Access work or school > Enroll only in device management, then sign in with the background account. Microsoft does not recommend this MDM-only option for personal devices in an organization ([Microsoft](https://learn.microsoft.com/intune/device-enrollment/windows/guide#byod-user-enrollment)). This guide uses it because the laptop belongs to the protected person, who agreed to management, and it keeps their own account and files in place. If you can reinstall Windows, joining it to Entra ID during setup is the cleaner option.
4. Confirm the device in Intune (it shows as personal; switch to corporate if needed) and onboarding in Defender.
5. Confirm the filtering DNS, browser policies, and remote-assist app.
6. Remove Quick Assist unless it is your chosen remote tool. Scammers ask victims to open it.
7. Try to install a scammer remote tool as the user. It should fail. A block list of known tools is weaker than an allow-list. Use application control on Windows where your license allows it.

## Phase 7: Hand-off

1. Do training month 1 together and leave the printed [one-page guide](../training/one-page-guide.md).
2. Start [ongoing operations](ongoing-operations.md).

## Ending management

The protected user can stop at any time. When they do:

1. Back up the phone the same way as in Phase 4.
2. Retire and delete the devices in Intune, and offboard them in Defender.
3. Factory reset the phone, set it up with the user's own account, and restore their data.
4. On the laptop, disconnect the work account, make the user's account an administrator again if they want that, and remove the helper's local admin account.
5. Remove the licenses and delete the background account.
6. Hand back anything the helper held: recovery details, device PINs, and vault entries.

Back to the [README](../README.md).
