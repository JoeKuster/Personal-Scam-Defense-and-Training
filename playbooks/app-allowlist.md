# Playbook: app inventory and allow-list

![List the apps in use, then allow only those.](../assets/headers/playbooks-app-allowlist.svg)

Checked December 2026.

On a fully managed phone, only approved apps come back after the reset. Inventory first, then sort every app into Sanctioned, Unsanctioned or Review.

This playbook covers Android phones. For Windows PCs, the equivalent is to list installed programs (`winget list` shows most of them), keep daily users as standard users so they cannot install software, and consider Microsoft's App Control for Business in audit mode first, then enforced. [Microsoft](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/appcontrol).

## Inventory

1. With the user's OK, turn on Developer options and USB debugging for a few minutes.
2. From a computer with Android platform tools, list user-installed apps and the installer that put each one there:

   ```
   adb shell pm list packages -3 -i
   ```

   Any app whose installer is not `com.android.vending` (the Play Store) was sideloaded or came from another store. Treat it as a red flag.
3. Screenshot Settings > Apps for the friendly names.
4. Turn USB debugging and Developer options back off.
5. Record everything in [templates/app-allowlist.csv](../templates/app-allowlist.csv) as Review, then decide with the user.

No computer handy? Screenshots of Settings > Apps are enough.

## Baseline decisions

These are starting suggestions. It is the user's device, and they decide.

| App or category | Decision | Notes |
| --- | --- | --- |
| Microsoft Defender | Sanctioned | Required |
| Microsoft Intune, Authenticator, Company Portal | Sanctioned | Installed automatically at enrollment |
| One safe browser | Sanctioned | The only browser |
| Password manager | Sanctioned | |
| The approved remote-assist app | Sanctioned | Opened only when the helper asks |
| Photo and backup apps | Sanctioned | Ongoing backup |
| Messaging app with scam protection | Sanctioned | Turn on spam and scam protection |
| The user's email app | Sanctioned | |
| Message backup app | Sanctioned | One-time restore, remove afterward |
| Phone, contacts, camera, clock, calculator | Sanctioned | System apps |
| Other browsers | Unsanctioned | Disable as system apps where possible (the system WebView stays) |
| Second app stores and APK download sites | Unsanctioned | They bypass the allow-list |
| Remote tools other than the approved one | Unsanctioned | The tools scammers ask for |
| Cleaner, booster, battery saver and optimizer apps | Unsanctioned | Common adware carriers |
| Free VPN and proxy apps | Unsanctioned | They bypass filtering DNS and web protection |
| Third-party antivirus apps | Unsanctioned | Defender covers it |
| Flashlight, wallpaper, keyboard, QR scanner and weather apps from unknown developers | Unsanctioned | Heavy ad code; keyboards can read everything typed |
| Sweepstakes, cash-reward and earn-money apps | Unsanctioned | Scam magnets |
| Crypto, trading and loan apps | Unsanctioned | Scam magnets |
| Banking apps | Review | Decide: phone, or a patched computer only |
| Social media, shopping, streaming | Review | Case by case |
| Games | Review | Well-known publishers only |

## Handling requests later

See [interaction diagram 2](../docs/interaction-diagrams.md#2-the-user-wants-a-new-app). Aim to answer the same day. Check the publisher, recent reviews, requested permissions and whether the app is ad-supported before approving.

Back to the [README](../README.md).
