# Android

Android lets you install apps from outside the official store and lets apps ask for very powerful permissions. Scammers lean on both. Most Android harm comes from an app the user was talked into installing, or a permission the user was talked into granting.

Menu names differ between phone makers. If a path here does not match, search Settings for the setting's name.

First, confirm the phone still gets security updates: see the [device health check](../../playbooks/device-health-check.md).

## Do these first

| # | Setting | Where | Why |
| --- | --- | --- | --- |
| 1 | System update installed, and Google Play system update current | Settings > System > Software update, and Settings > Security and privacy > Updates | Closes known holes |
| 2 | Screen lock: PIN of 6 digits or more, plus fingerprint or face | Settings > Security and privacy > Device unlock | A lost phone should not be an open wallet |
| 3 | Play Protect on | Play Store > profile picture > Play Protect | Scans apps, including ones from outside the store |
| 4 | Find Hub on | Settings > Security and privacy > Device finders | Locate, lock, or erase a lost phone |
| 5 | Theft protection on (Theft Detection Lock, Offline Device Lock, Remote Lock) | Settings > Security and privacy > Device unlock > Theft protection | Locks the phone if it is snatched |
| 6 | Backup on | Settings > Google > Backup | Photos, contacts, and messages survive a loss |
| 7 | Google account security checkup done, with recovery details current | [Security Checkup](https://myaccount.google.com/security-checkup) | The Google account controls the phone |
| 8 | SIM PIN set (optional) | Settings > Security and privacy > More security > SIM lock | A stolen SIM cannot receive your codes in another phone. Know your carrier's unlock code first |

## Close the scam routes

| Setting | Where | Why |
| --- | --- | --- |
| "Install unknown apps" not allowed for every app | Settings > Apps > Special app access > Install unknown apps | Stops apps arriving from links, chat messages, and browsers |
| Review **Accessibility** access. Remove anything you do not recognize | Settings > Accessibility > Downloaded apps | This permission lets an app read the screen and tap for you. It is how remote-control and banking malware works |
| Review device admin apps | Settings > Security and privacy > More security > Device admin apps | Malware uses this to resist removal |
| Review "Display over other apps" and notification access | Settings > Apps > Special app access | Used to draw fake screens and read codes |
| Remove remote access apps you did not choose | Settings > Apps | A leftover remote tool is an open door |
| Spam and scam protection on in Phone and Messages | Phone app > Settings > Caller ID and spam. Messages app > Settings > Spam protection | Flags scam calls and texts |
| Chrome: Enhanced protection on, and notifications blocked | Chrome > Settings > Privacy and security > Safe Browsing, and Site settings > Notifications | Fake virus warnings arrive as notifications |
| Private DNS set to a filtering service | Settings > Network and internet > Private DNS | Blocks known scam sites in every app. See [Tier 1](../tier-1-family-basics.md#filtering-dns-the-simplest-way) |
| Hide sensitive content on the lock screen | Settings > Notifications > Notifications on lock screen | Sign-in codes should not show on a locked phone |

## Advanced Protection

Google's [Advanced Protection](https://landing.google.com/intl/en/advancedprotection/) is free. On recent Android versions it can be switched on for the whole device, and it blocks installing apps from outside the store along with several other risky behaviors. It is a strong, no-reset option for someone who keeps installing junk, if they agree to it. See the [simple device pack](../scenarios.md#simple-device-pack).

## What scammers ask Android users to do

- **Install an app from a link** ("your bank's new security app," a delivery tracker, a "refund" tool). Banks distribute apps through the Play Store only.
- **Turn on Accessibility for an app,** or allow screen sharing "so I can help you." This hands over the phone.
- **Share your screen in a chat or video call** while you open your bank app. Screen sharing is remote access.
- **Install a remote support app** such as AnyDesk or TeamViewer QuickSupport. Only your trusted helper asks for this, after you contacted them.
- **Read out a code** that just arrived by text.
- **Tap your card on the phone** or hold it to the back "to verify." This is used to relay your card to a criminal's device.

The answer to each is to hang up.

## Habits

- Before installing, check the developer name and the number of downloads. A copy of a popular app has few of either.
- Avoid "cleaner," "booster," and "antivirus" apps from unknown developers. The phone does not need them.
- A web page cannot scan your phone. A warning that says it has is an advert.
- Restart the phone weekly. It is free and clears some temporary threats.

## For helpers: going further

Approved apps only, locked DNS, and managed protection: [Tier 2](../tier-2-managed-family.md). Google's own guides: [Play Protect](https://support.google.com/googleplay/answer/2812853), [theft protection](https://support.google.com/android/answer/15146908), [find, lock, or erase a device](https://support.google.com/accounts/answer/6160491), [update Android](https://support.google.com/android/answer/7680439).

Back to the [platform guides](README.md).
