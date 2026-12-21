# Playbook: dry run on the helper's own devices

![Practice every step on your own devices first.](../assets/headers/playbooks-dry-run.svg)

Checked December 2026.

Run the whole Tier 2 setup against test devices about a week before the protected user's enrollment day. It needs no extra licenses: test devices enroll under the protected user's account and count toward their device limit (Defender for Endpoint covers "up to five client or mobile devices assigned to the licensed user", per [Microsoft](https://learn.microsoft.com/defender-endpoint/microsoft-defender-endpoint-mac-prerequisites)).

1. Finish phases 1 to 3 of the [managed enrollment playbook](managed-enrollment.md): account, licenses, filtering DNS, policies and the [app allow-list](app-allowlist.md).
2. **Android:** factory-reset a spare phone and enroll it fully managed with the QR code under the protected user's account.
3. **Windows:** build a fresh Windows 11 Pro virtual machine (Pro, because the real laptop must be Pro too: Home cannot onboard to Defender) with a local account, make it a standard user, and do the MDM-only enrollment.
4. Run every verification test from Phase 5 and the laptop checks from Phase 6.
5. **Remote assist:** from a device off your network, open sessions to both test devices and confirm full control of the phone, not just view.
6. **App request flow:** request an unapproved app, approve it, sync, and confirm it appears.
7. **Remote wipe:** wipe the test phone from Intune to prove factory reset is not blocked.
8. **Clean up:** retire and delete both test devices in Intune, offboard them in Defender, delete the virtual machine, revoke the enrollment token used for the dry run, and create a fresh one for the real day.

Budget about half a day.

## Pass or reschedule

| Check | Pass | If it fails |
| --- | --- | --- |
| Phone enrolls and required apps install | All required apps present within an hour | Fix the policy or app assignment, then repeat the dry run |
| Defender onboarded on phone and PC | Both show as onboarded in the Defender portal | Check the connector and the Windows edition (Pro or higher) |
| Filtering DNS | A test block page appears | Fix before the real day |
| Remote assist from outside your network | Full control of the phone, not just view | Change tool or plan |
| Unapproved app request | Approved app appears after sync | Fix Managed Google Play connection |
| Remote wipe | Test phone resets | Make sure factory reset is not blocked on Samsung |

Reschedule the protected user's session if any check fails.

New to virtual machines? See [virtual machines in plain words](../docs/learning-labs.md#virtual-machines-in-plain-words).

Back to the [README](../README.md).
