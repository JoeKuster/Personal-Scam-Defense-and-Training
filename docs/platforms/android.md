# Android

![The Android settings that matter most, in order.](../../assets/headers/docs-platforms-android.svg)

Checked December 2026.

Android lets you install apps from outside the official store and lets apps ask for very powerful permissions. Scammers lean on both. Most Android harm comes from an app the user was talked into installing, or a permission the user was talked into granting.

Menu names differ between phone makers. Paths here are for Google Pixel phones, with Samsung noted where it differs. If a path does not match, search Settings for the setting's name.

First, confirm the phone still gets security updates: see the [device health check](../../playbooks/device-health-check.md).

## Do these first

| # | Setting | Where | Why |
| --- | --- | --- | --- |
| 1 | System update and Google Play system update both current | Settings > System > Software updates. Samsung: Settings > Software update | Closes known holes |
| 2 | Screen lock: PIN of 6 digits or more, plus fingerprint or face | Settings > Security and privacy > Device unlock > Screen lock. Samsung: Settings > Lock screen and AOD > Screen lock type | A lost phone should not be an open wallet |
| 3 | Play Protect on | Play Store > profile picture > Play Protect > Settings (gear) > Scan apps with Play Protect | Scans apps, including ones from outside the store |
| 4 | Find Hub on, with "Allow device to be located" | Settings > Security and privacy > Lost device protection > Find Hub | Locate, lock, or erase a lost phone |
| 5 | Theft protection on: Theft Detection Lock, Offline Device Lock, Failed Authentication Lock, Remote Lock, and Identity Check if your phone has it | Settings > Google > All services > Theft protection. Samsung: Settings > Security and privacy > Lost device protection > Theft protection | Locks the phone if it is snatched. Identity Check means a thief who saw your PIN still needs your fingerprint or face to change the screen lock or your Google password away from your usual places |
| 6 | Backup on, and Google Photos backup on | Settings > Google > All services > Backup. For photos: Google Photos > profile picture > Backup | Contacts, texts, and app data survive a loss. Photos survive only if Google Photos backup is on |
| 7 | Google account security checkup done, with recovery details current | [Security Checkup](https://myaccount.google.com/security-checkup) | The Google account controls the phone |

**SIM PIN (optional, helpers only).** Settings > Security and privacy > More security and privacy > SIM lock. A SIM pulled from a stolen phone will not work in another phone. Before you start, get the current SIM PIN and the PUK unlock code from your carrier. Never guess: 3 wrong PINs lock the SIM, and 10 wrong PUK codes destroy it. The PIN is needed every time the phone restarts. This does not stop a SIM swap done at the carrier. For that, see the [phone number pack](../scenarios.md#phone-number-pack). Skip this step if unsure.

## Close the scam routes

| Setting | Where | Why |
| --- | --- | --- |
| Install unknown apps: set to "Not allowed" for each app in the list | Settings > Apps > Special app access > Install unknown apps | Stops apps arriving from links, chat messages, and browsers |
| Samsung phones: Auto Blocker on | Settings > Security and privacy > Auto Blocker | Blocks apps from anywhere except the Galaxy Store and Play Store, and blocks commands over the USB cable. A caller who asks you to turn it off is a scammer |
| Review **Accessibility** access. Remove anything you do not recognize | Settings > Accessibility > Downloaded apps | This permission lets an app read the screen and tap for you. It is how remote-control and banking malware works |
| Review device admin apps | Settings > Security and privacy > More security and privacy > Device admin apps | Malware uses this to resist removal |
| Review "Display over other apps" and notification access | Settings > Apps > Special app access | Used to draw fake screens and read codes |
| Remove remote access apps you did not choose | Settings > Apps | A leftover remote tool is an open door |
| Caller ID and spam filtering on | Phone app > three dots > Settings > Caller ID and spam. Samsung: Phone > three dots > Settings > Caller ID and spam protection | Flags and filters scam calls |
| Scam Detection on (Pixel phones, where offered) | Phone app > Settings > Scam Detection | Listens on the phone itself and warns if a call sounds like a scam. It is off by default |
| Spam and scam protection on in Messages | Messages app > profile picture > Messages settings > Protection and Safety | Flags scam texts |
| Chrome: Enhanced protection on, and notifications blocked | Chrome > three dots > Settings > Privacy and security > Safe Browsing, and Site settings > Notifications | Fake virus warnings arrive as notifications. If one appears, swipe down and tap Unsubscribe |
| Private DNS set to a filtering service | Settings > Network and internet > Private DNS | Blocks known scam sites in every app. See [Tier 1](../tier-1-family-basics.md#filtering-dns-the-simplest-way). If the internet stops working afterwards, come back here and choose Automatic |
| Hide sensitive content on the lock screen | Settings > Notifications > Notifications on lock screen, then turn off Show sensitive content | Sign-in codes should not show on a locked phone |

## Advanced Protection

Android has a single switch called Advanced Protection (Android 16 or later): Settings > Security and privacy > Other settings > Advanced Protection > Device protection.

It blocks installing apps from outside the store, keeps Play Protect on, limits Accessibility access to real accessibility tools, turns on spam and scam protection in Messages and Phone, and restarts the phone after 72 hours locked. It is free, needs no reset, and suits someone who keeps installing junk, if they agree to it. See the [simple device pack](../scenarios.md#simple-device-pack).

It can be paused for a few hours or switched off by anyone who knows the PIN. So it slows a scammer down, but it does not replace the "hang up" rule.

This device switch is separate from Google's Advanced Protection Program for the Google **account**, which needs a passkey or security key. Enroll the account only with your helper, and keep a second key. Google's guide: [Advanced Protection for Android](https://support.google.com/android/answer/16339980).

## What Android does for you during a call

Newer Android phones refuse some risky actions while you are on a call with a number that is not in your contacts: turning off Play Protect, installing an app from a link for the first time, and turning on Accessibility for an app.

If a caller asks you to save their number as a contact first, or to hang up and carry on in a chat app, that is a way round this protection. Hang up.

## What scammers ask Android users to do

- **Install an app from a link** ("your bank's new security app," a delivery tracker, a "refund" tool). Banks distribute apps through the official app store on your phone, never by a link in a message or from a caller.
- **Tap "Allow restricted settings."** Android greys out Accessibility for apps that did not come from the store, on purpose. Anyone who talks you through turning that protection off is a scammer.
- **Turn on Accessibility for an app,** or allow screen sharing "so I can help you." This hands over the phone.
- **Share your screen in a chat or video call** while you open your bank app. Screen sharing is remote access.
- **Install a remote support app** such as AnyDesk or TeamViewer QuickSupport. Only your trusted helper asks for this, and only after you called them.
- **Read out a code** that just arrived by text.
- **Tap your card on the phone** or hold it to the back "to verify," or type your card PIN into an app a caller told you to install. This is used to relay your card to a criminal's device.
- **Pause Advanced Protection or turn off Auto Blocker** "just for a minute."

The answer to each is to hang up.

## Habits

- Before installing, check the developer name and the number of downloads. A copy of a popular app has few of either.
- Avoid "cleaner," "booster," and "antivirus" apps from unknown developers. The phone does not need them.
- A web page cannot scan your phone. A warning that says it has is an advert.
- Use passkeys and a password manager. If it does not offer to fill your password, you may be on a fake site.
- Report scam texts: tap Report spam in Messages, or forward the text to 7726 where your carrier supports it.

## For helpers: going further

Approved apps only, locked DNS, and managed protection: [Tier 2](../tier-2-managed-family.md). Google's own guides: [Play Protect](https://support.google.com/googleplay/answer/2812853), [theft protection](https://support.google.com/android/answer/15146908), [restricted settings](https://support.google.com/android/answer/12623953), [find, lock, or erase a device](https://support.google.com/accounts/answer/6160491), [update Android](https://support.google.com/android/answer/7680439), [caller ID and spam protection](https://support.google.com/phoneapp/answer/3459196). Samsung: [Auto Blocker](https://www.samsung.com/us/support/answer/ANS10003636).

Back to the [platform guides](README.md).
