# Passkeys and phishing-resistant sign-in

![Sign in without a password that a fake site can steal.](../assets/headers/docs-passkeys.svg)

Checked December 2026.

Most account break-ins start with a stolen password or a sign-in code that the owner was tricked into handing over. A passkey removes both. There is nothing to type, nothing to read out, and nothing a fake website can capture.

This page explains the idea, then shows how to get started with the tools you already have.

Not sure what a word means? See the [glossary](glossary.md).

## The idea in plain words

- **A passkey is a secret key kept on your device,** in your password manager, or on a small hardware key. It is never sent to the website, and you never see or type it.
- **You unlock it with your face, your fingerprint, or your device PIN.** That check happens on your device. Your fingerprint is not sent to the website.
- **It only works on the real website.** A passkey made for your bank will not answer a look-alike site, however convincing the page is. This is what "phishing-resistant" means: the protection does not depend on you spotting the fake.
- **"Passwordless"** means signing in with no password at all. Some accounts let you remove the password completely once a passkey is set up.

## Which sign-in methods can be phished?

![Chart ranking sign-in methods from weakest to strongest. Passwords and codes can be phished. Passkeys and hardware keys will not answer a fake site](../assets/chart-sign-in-ladder.svg)

| Method | Can a fake site or a caller capture it? | Verdict |
| --- | --- | --- |
| Password alone | Yes | Weakest |
| Password plus a code by text message | Yes. You can be tricked into typing or reading out the code, and a number can be stolen | Better than nothing |
| A sign-in link or code sent by email | Yes. A fake site can ask you for the code | Better than nothing |
| Password plus a code from an authenticator app | Yes. A fake site passes the code along within seconds | Better |
| Password plus an "approve" prompt on your phone | Yes. People approve prompts they did not start, especially after many in a row | Better |
| Approve prompt with a number to match | Harder. It stops you approving by accident, but a fake site can still pass the number along | Good |
| **Passkey** (on a phone, computer, or password manager) | No. It will not answer a fake site | **Strong** |
| **Hardware security key** (such as a YubiKey) | No. It will not answer a fake site, and it cannot be copied | **Strongest** |

The first six are still worth having. Any second step beats a password alone. The bottom two are the ones to aim for on the accounts that matter: email first, then bank, then the password manager itself.

## Where a passkey can live

| Place | What it means | Good for |
| --- | --- | --- |
| **Your phone or computer's built-in manager:** Apple Passwords, Google Password Manager, Windows Hello | The passkey is created on the device. Apple and Google sync it to your other devices on the same account. On Windows, Microsoft Edge 142 and later can save passkeys to Microsoft Password Manager and sync them across your Windows PCs on the same personal Microsoft account, unlocked with a Password Manager PIN you set up once ([Microsoft](https://blogs.windows.com/msedgedev/2025/11/03/microsoft-edge-introduces-passkey-saving-and-syncing-with-microsoft-password-manager/)). Keep that PIN in your password manager or on paper. A passkey saved only to Windows Hello stays on that PC | Most people. It is free and already installed |
| **A separate password manager:** Bitwarden, 1Password, Proton Pass, and others | The passkey is stored in the manager's locked store (its vault) and works on every device where the manager is installed | Families using mixed devices (for example an iPhone and a Windows PC) |
| **A hardware security key:** YubiKey, Google Titan, Feitian, Token2, and others | The passkey lives on a small USB or tap-to-phone key. It cannot be copied or synced | The highest-value accounts, helpers' admin accounts, and anyone at higher risk |

A synced passkey is only as safe as the account that syncs it. Protect your Apple, Google, Microsoft, or password manager account with its own strong sign-in.

## Getting started in 20 minutes

1. **Start with your main email account.** It is the key to every other account, because password resets go there.
2. **Create a passkey** in the account's security settings. Look for "Passkeys" or "Passkeys and security keys." The device will ask for your face, fingerprint, or PIN. That is all.
   - Google: [sign in with a passkey](https://support.google.com/accounts/answer/13548313)
   - Apple: [use passkeys on iPhone](https://support.apple.com/guide/iphone/use-passkeys-to-sign-in-to-websites-and-apps-iphf538ea8d0/ios)
   - Microsoft: [passkeys in Windows](https://support.microsoft.com/en-us/windows/passkeys-in-windows-301c8944-5ea2-452b-9886-97e4d2ef4422)
3. **Create a second one somewhere else** before you rely on it: another device, a password manager, or a hardware key. One passkey on one phone is a lockout waiting to happen.
4. **Print the account's backup codes,** or set up a recovery contact where the account offers one (Apple and Google both do). Keep the paper at home with your important papers.
5. **Sign out and sign back in with the passkey** to prove it works.
6. **Only then remove weaker methods,** starting with text-message codes. Do this with your helper. Keep at least two strong ways in at all times.
7. **Repeat for your bank and your password manager,** where they offer it. The [Passkeys Directory](https://passkeys.directory/) lists which sites support passkeys. It is run by a password manager company.

## Passkeys in a password manager

A password manager can hold passkeys next to your passwords. When a site offers to create a passkey, the manager asks whether to save it.

- Bitwarden: [storing passkeys](https://bitwarden.com/help/storing-passkeys/)
- 1Password: [save and use passkeys](https://support.1password.com/save-use-passkeys/)
- Built-in managers: Apple Passwords and Google Password Manager do this without any setup.

Two rules:

- **Protect the manager itself with the strongest sign-in it offers.** A long main password you have never used elsewhere, plus a passkey or a hardware key. Everything else depends on it.
- **Keep the manager's emergency kit or recovery code on paper.** If you forget the main password and lose your devices, nobody can let you back in.

**Moving and sharing.** Newer phones can move passkeys from one manager to another, but not every app supports it yet. If a move fails, make a new passkey in the new manager and delete the old one. For an account a couple shares, either make one passkey each, or keep it in a shared vault in your manager.

## Hardware security keys (YubiKey and others)

A hardware key is a passkey you can hold. You plug it in or tap it on your phone, and touch it.

1. **Buy two.** One for daily use and one spare kept at home. With only one key, losing it locks you out.
2. **Buy from the maker or a reseller the maker lists.** Avoid marketplace sellers and second-hand keys.
3. **Choose a key with FIDO2 on the box.** That is the name of the standard passkeys use. Pick the plug that fits your devices (USB-C for most newer devices), with NFC (the same tap feature as tap-to-pay) if you want to tap it on a phone. A basic key costs about $25 to $60; for example, Yubico's Security Key C NFC is listed at $29. [Yubico](https://www.yubico.com/product/security-key-c-nfc-by-yubico-black/).
4. **Set a PIN on the key** when asked. A stolen key is then useless without it. Write the PIN on paper kept at home. Do not guess the PIN. After eight wrong tries in a row a YubiKey locks and has to be reset, which wipes it ([Yubico](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-apps-fido.html)), another reason for the spare.
5. **Register both keys on each account** in the same sitting. Test both.
6. **Keep the spare somewhere else,** not on the same key ring.

Setup guides: [Yubico setup](https://www.yubico.com/setup/). The [high-risk person pack](scenarios.md#high-risk-person-pack) uses two keys as its first step.

A lost key is not an emergency if you registered the spare. Sign in with the spare, remove the lost key from each account, and buy a replacement.

## Windows Hello

Windows Hello is the face, fingerprint, or PIN you use to sign in to a Windows PC.

- **The PIN is not a weak password.** It only works on that one PC, and it is tied to a security chip inside it. Someone who learns the PIN still needs the PC in their hands.
- **Windows can store passkeys** and unlock them with Hello: Settings > Accounts > Passkeys. To use Bitwarden, 1Password, or another manager instead, turn it on under Advanced options on that page. Microsoft is moving these settings, so the path may change.
- **A Microsoft account can go passwordless.** In the account's Additional security options, turn on Passwordless account. Microsoft asks you to set up its Authenticator app first. Set up two ways in before you do it. See [go passwordless with your Microsoft account](https://support.microsoft.com/en-us/account-billing/how-to-go-passwordless-with-your-microsoft-account-674ce301-3574-4387-a93d-916751764c43).
- **Never tell anyone your PIN.** A caller who asks for it is a scammer.

See the [Windows guide](platforms/windows.md) for the rest of the settings.

## Mac: Touch ID and single sign-on

**At home,** a Mac uses Touch ID and the Passwords app. Passkeys sync through iCloud to your iPhone and iPad. Nothing else is needed.

**In a business,** Apple's Platform Single Sign-On links the Mac to the company's identity service (such as Microsoft Entra ID or Okta). Set up with a key held in the Mac's security chip, staff unlock the Mac and are signed in to work apps with no extra password. That key cannot leave the Mac, so the sign-in is phishing-resistant. Platform SSO can also be set up with a plain password, which is not.

Platform SSO needs the Macs to be enrolled in device management, so it belongs at [Tier 3](tier-3-small-business.md) and above. Guides: [Microsoft: Platform SSO for macOS](https://learn.microsoft.com/en-us/entra/identity/devices/macos-psso), [Apple: Platform Single Sign-on](https://support.apple.com/guide/deployment/platform-sso-for-macos-dep7bbb05313/web).

## If you lose the phone

- **Synced passkeys come back** when you sign in to your Apple, Google, or password manager account on a new device.
- **Passkeys kept only on the lost device, or on a lost hardware key, are gone.** That is why you set up a second one. Sign in another way, remove the lost device from each account, and make new passkeys.
- **Your phone's passcode now guards every passkey on it.** Anyone who can unlock the phone can use them. Use six digits or more, shield it in public, and turn on the phone's theft protection.

## What passkeys do not fix

There is no one thing. A passkey closes the front door. These are the ways round it.

- **The weak method you left switched on.** If the account still accepts a password and a text code, an attacker simply chooses that path. Scammers now push people toward it: "the passkey is not working, use the code we just texted you."
- **Account recovery.** "I lost my phone" is often easier to fake than a sign-in. Check which recovery phone numbers and email addresses are on each account, and remove old ones.
- **Malware that is already on the device.** Password-stealing software copies the "already signed in" pass your browser keeps, so the thief does not need to sign in at all. A passkey does not stop that. See [fake CAPTCHA pages](scenarios.md#fake-captcha-and-paste-this-command-pages).
- **Being talked into approving something.** "Enter this code on the real sign-in page" and "click Accept so the app can read your mail" both use the real website, so the passkey works as designed, for the attacker. Never type a code someone gave you into a sign-in page. If a screen asks you to let an app read your mail or files, and you did not set out to install that app, choose Cancel.
- **A QR code for sign-in.** Signing in on a nearby computer by scanning a code with your phone is a real feature. Never scan a sign-in code that someone sent you, or one on a page you reached from a message.
- **Browser add-ons.** A bad add-on can read pages after you sign in. Remove any you do not use.
- **A call to the help desk.** In a business, attackers phone IT and ask for a reset. See the small business steps below.
- **Scams that need no sign-in at all.** A passkey does nothing when you are persuaded to send the money yourself. The [two rules](methodology.md#the-two-rules) cover that.

## For helpers

- Set up the protected user's passkeys **with them**, on their device, and register a second method you can help with: a hardware key kept in their home, or a recovery contact.
- Do not hold another adult's passkeys in your own vault unless they ask you to. See [checks on the helper](methodology.md#checks-on-the-helper).
- Your own admin account deserves hardware keys before anyone else's. See [the helper's own locks](methodology.md#the-helpers-own-locks).
- A passkey prompt appears only when the user is signing in. Teach one line: "If a prompt appears and you were not signing in, say no and call me."

## For a small business

1. **Require phishing-resistant sign-in for administrators first,** then for anyone who approves payments, then for everyone.
2. **Use the identity service's own controls.** In Microsoft Entra ID, a Conditional Access policy with the "phishing-resistant MFA" authentication strength. This needs Microsoft Entra ID P1, which is part of Microsoft 365 Business Premium. The policy forces a strong second step. It does not remove the password, so keep step 3. In Google Workspace, turn on "Skip passwords" so staff can sign in with a passkey, and keep 2-Step Verification enforced for anyone still using a password. See [Microsoft: authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths) and [Google: allow users to skip passwords](https://knowledge.workspace.google.com/admin/users/allow-users-to-skip-passwords-at-sign-in).
3. **Turn off text-message and voice-call codes** once everyone has a stronger method.
4. **Write the help-desk rule:** no sign-in reset on the strength of a phone call. Verify by a call back to a number on file, or in person.
5. **Keep two emergency admin accounts** with hardware keys stored in separate places.
6. **Review which apps have been granted access** to mailboxes and files, and remove any nobody recognizes.

Background reading: [FIDO Alliance: passkeys](https://fidoalliance.org/passkeys/), [CISA: phishing-resistant MFA](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf).

See also: [Tier 1](tier-1-family-basics.md) and [hardening devices](device-hardening.md).

Back to the [README](../README.md).
