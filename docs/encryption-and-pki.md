# Encryption, keys, and your own PKI

![Encryption that only you can unlock, the keys that make it work, and signing your own code.](../assets/headers/docs-encryption-and-pki.svg)

This page has two halves. The first is for everyone: end-to-end encryption, and why the recovery key matters more than the encryption. The second is for the technical helper and the small business: running your own certificate authority (PKI) for free, and signing your own code, including code an AI assistant wrote, so your machines can run it without switching protections off.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026. Products and prices change, so check the linked pages before you rely on a detail.

## Part 1: end-to-end encryption

End-to-end encryption means only the sender and the intended recipient can read the message, and the company in the middle cannot. [EFF Surveillance Self-Defense](https://ssd.eff.org/module/deep-dive-end-end-encryption-how-do-public-key-encryption-systems-work).

That is a real protection against breaches and snooping. It has one cost that people learn the hard way: **if the company cannot read your data, the company cannot recover it for you either.** The key is yours to keep.

### Where you probably already have it

| Service | What is end-to-end encrypted | Source |
| --- | --- | --- |
| Signal | Messages and calls, always | [Signal](https://signal.org/) |
| Apple iCloud | Passwords and Keychain by default. Messages in iCloud only "when iCloud Backup is disabled", because the backup holds a copy of the key | [Apple](https://support.apple.com/en-us/102651) |
| Apple Advanced Data Protection | Most of iCloud, including photos and backups, if you turn it on | [Apple](https://support.apple.com/en-us/108756) |
| Google Password Manager | Passwords and passkeys, if you turn on on-device encryption | [Google](https://support.google.com/accounts/answer/11350823) |
| Android backup | "Some of your data", using your screen lock. Not Google Photos | [Google](https://support.google.com/android/answer/2819582) |
| WhatsApp backups | Chats, if you turn on encrypted backup with a passkey, password, or 64-digit key | [WhatsApp](https://faq.whatsapp.com/490592613091019) |

In 2025 Apple stopped offering Advanced Data Protection to new users in the UK. It remains available elsewhere. [Apple](https://support.apple.com/en-us/122234).

### The keys and backups are the hard part

Read these before you turn anything on:

| What | If you lose the key | Source |
| --- | --- | --- |
| Apple Advanced Data Protection | Setup requires a recovery contact or a 28-character recovery key. "Apple doesn't have the encryption keys needed to help you recover" | [Apple](https://support.apple.com/en-us/108756) |
| Signal secure backups | A 64-character recovery key made on your phone. "Losing it means losing access to your backup permanently" | [Signal](https://signal.org/blog/introducing-secure-backups/) |
| WhatsApp encrypted backup | WhatsApp "can't send you a copy, reset it, or restore your backup for you" | [WhatsApp](https://faq.whatsapp.com/490592613091019) |
| Google on-device encryption | "if you lose the key, you could lose your data too", and once on it "can't be removed" | [Google](https://support.google.com/accounts/answer/11350823) |
| BitLocker (Windows disk encryption) | Microsoft Support "doesn't have the ability to retrieve, provide, or recreate" the key. Resetting the PC without it removes all your files | [Microsoft](https://support.microsoft.com/en-us/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-ea08-f143-056f5ab347d6) |
| FileVault (Mac disk encryption) | Lose both the account and the recovery key, and "your files and settings will be lost forever" | [Apple](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac) |

### How to manage recovery keys

1. **Before you turn encryption on, decide where the key goes.** Do not click through the recovery step.
2. **Keep two copies in two places.** For example, one in your password manager and one on paper in a sealed envelope at home or with your second person. Keep the paper away from the device it unlocks.
3. **Test it once** where the service lets you, for example by checking that the recovery key shows in your Microsoft account for BitLocker.
4. **Name a recovery contact** where it is offered (Apple), and tell them what it is for.
5. **Write down what is encrypted and where each key is,** on the same paper list your [backups page](backups.md) asks you to keep.
6. **Never give a recovery key to anyone who contacts you.** Signal says it never contacts users first and never asks for recovery keys. [Signal](https://signal.org/blog/introducing-secure-backups/). Treat any request for a key as a scam, whoever it seems to come from. See the [trusted communication plan](trusted-communication.md).
7. **Keep a normal backup too.** Encryption protects data from other people. It does not protect it from loss. See [backups](backups.md).

For many families the honest advice is: turn on what is on by default, use disk encryption with the key saved to your account, and only add the stronger options (Advanced Data Protection, on-device encryption) once the key plan is in place.

## Part 2: your own PKI and code signing

This part is for helpers, home lab owners, and small businesses. A PKI (public key infrastructure) is the system that issues and checks certificates. Running your own private one lets you:

- give your own servers and devices trusted certificates, without warnings,
- sign your own scripts and programs, so your machines run them because they are yours, and refuse unsigned code,
- move from passwords to certificates for Wi-Fi and VPN sign-in.

A private PKI is trusted only on the machines you set up to trust it. It is for your own systems, not for software you hand to strangers.

### Free ways to run one

| Tool | What it is | Notes |
| --- | --- | --- |
| [smallstep step-ca](https://smallstep.com/docs/step-ca/) | A free, open-source private certificate authority, Apache-2.0 licensed. Includes "Your own private ACME server", so tools that renew certificates automatically work with it | The easiest path for anything ongoing. [Source](https://github.com/smallstep/certificates) |
| [OpenSSL](https://docs.openssl.org/master/man1/openssl-ca/) | The command line toolkit. Its `ca` command is a "sample minimal CA application" | Good for learning how it works. [Feisty Duck's OpenSSL Cookbook](https://www.feistyduck.com/library/openssl-cookbook/online/openssl-command-line/private-ca-creating-root.html) walks through it |
| PowerShell `New-SelfSignedCertificate` | Makes a single certificate, including a code signing one (`-Type CodeSigningCert`) | Microsoft describes it as "for testing purposes". [Microsoft](https://learn.microsoft.com/powershell/module/pki/new-selfsignedcertificate) |

Ground rules, whatever you use:

1. **Keep the root key offline.** Create the root, use it to sign one intermediate, then store the root key on an encrypted drive in a drawer. If the root key leaks, everything it signed is suspect.
2. **Protect signing keys.** Microsoft advises strong private key protection for code signing certificates. [Microsoft about_Signing](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_signing). A hardware security key or a TPM-backed key is better than a file.
3. **Keep certificates short-lived** and renew them automatically.
4. **Write down what you issued and where,** so you can revoke it.

These ground rules are this guide's recommendations, drawn from common practice.

### Signing code from AI coding projects

AI coding assistants produce a lot of scripts and small programs. The tempting fix when Windows refuses to run them is to switch protection off, for example by setting PowerShell's execution policy to Unrestricted or Bypass, or turning off application control. That lets everything run, including the next malicious script.

The better pattern: **sign what you have reviewed, and let only signed code run.**

1. **Review the code first.** A signature says "I approved this", not "this is safe". Microsoft's own page lists the risk of "running signed, but malicious, scripts". [Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies).
2. **Get a code signing certificate** from your private CA (or `New-SelfSignedCertificate` for a single machine).
3. **Sign the script:** `Set-AuthenticodeSignature` "Adds an Authenticode signature to a PowerShell script or other file." [Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/set-authenticodesignature).
4. **Trust your certificate on your machines only,** by installing your root on them. Note that "a script signed by a self-signed certificate will not run on other computers" until they trust it. [Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_signing).
5. **Require signatures:** the AllSigned policy "Requires that all scripts and configuration files be signed by a trusted publisher". [Microsoft](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies).
6. **For programs, not just scripts:** Windows App Control for Business can allow code by its signing certificate (publisher and file publisher rules), so your signed tools run and unsigned code does not. Microsoft lists "Use your organization's public key infrastructure (PKI)" as one way to get the certificate, and recommends the narrowest signer rule that works. [Rule types](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/design/select-types-of-rules-to-create), [code signing for App Control](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/deployment/use-code-signing-for-better-control-and-protection).
7. **Sign your commits as well,** so you know which changes came from you. GitHub says "SSH signatures are the simplest to generate". [GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification). Sigstore's free, keyless tools (`gitsign` for commits, `cosign` for containers and files) are an alternative. Gitsign's own page notes that GitHub does not show its signatures as verified. [gitsign](https://github.com/sigstore/gitsign), [cosign](https://docs.sigstore.dev/cosign/signing/overview/).

**If you ship software to other people,** a private certificate will not help: their machines do not trust your root. Use a public code signing service. Microsoft's Artifact Signing (formerly Trusted Signing) costs about $10 a month for the Basic tier according to Microsoft, and is limited to certain countries. Individual developers must be in the US or Canada. [Microsoft code signing options](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options), [Artifact Signing eligibility](https://learn.microsoft.com/azure/artifact-signing/quickstart).

### If you have Intune Suite: Microsoft Cloud PKI

Microsoft Cloud PKI is a certificate authority that Microsoft runs for you, managed in Intune. It is included in the Intune Suite, sold as a standalone Intune add-on, and, from July 2026, included with Microsoft 365 E5. [Microsoft Intune pricing](https://www.microsoft.com/en-us/security/business/microsoft-intune-pricing), [Cloud PKI overview](https://learn.microsoft.com/intune/cloud-pki/).

What Microsoft documents it for:

| Use | Notes |
| --- | --- |
| Secure Wi-Fi sign-in (802.1X, EAP-TLS) | Certificates in place of Wi-Fi passwords, issued to managed Windows, Mac, iPhone, iPad, and Android devices. [Microsoft](https://learn.microsoft.com/intune/cloud-pki/) |
| VPN sign-in | The same client certificates. [Microsoft](https://learn.microsoft.com/intune/cloud-pki/deployment-models) |
| Certificate-based sign-in to Microsoft Entra ID | Upload the Cloud PKI certificate authorities to Entra's trust store, and the certificates can serve as a passwordless sign-in method. [Intune passwordless](https://learn.microsoft.com/intune/solutions/passwordless), [Entra certificate-based authentication](https://learn.microsoft.com/entra/identity/authentication/how-to-certificate-based-authentication) |
| Your existing CA | "Bring your own CA": anchor a Cloud PKI issuing CA to an Active Directory Certificate Services root or another private CA. [Microsoft](https://learn.microsoft.com/intune/cloud-pki/configure-byoca) |

Limits to know:

- It "only issues certificates to network devices that are MDM-enrolled", and the private key "never leaves the device". [Microsoft](https://learn.microsoft.com/intune/cloud-pki/deployment-models).
- It does not issue the server certificate for your Wi-Fi (RADIUS) or VPN server. That comes from another CA.
- **Code signing is not a documented Cloud PKI use.** The certificate authorities accept custom key usages, but Microsoft does not describe code signing, and certificates go only to enrolled devices by SCEP with no export. Treat it as untested until you have proved it in a lab. For code signing, Microsoft's documented routes are your own PKI or Artifact Signing. [Cloud PKI CA settings](https://learn.microsoft.com/intune/cloud-pki/configure-ca).

## Learn more

- [EFF: end-to-end encryption explained](https://ssd.eff.org/module/deep-dive-end-end-encryption-how-do-public-key-encryption-systems-work)
- [smallstep: step-ca documentation](https://smallstep.com/docs/step-ca/)
- [Microsoft: Cloud PKI](https://learn.microsoft.com/intune/cloud-pki/)
- [Sigstore overview](https://docs.sigstore.dev/about/overview/)

See also: [backups](backups.md), [device hardening](device-hardening.md), [zero trust networking](zero-trust.md), [passkeys](passkeys.md), and the [Microsoft tenant example](microsoft-tenant-example.md).

Back to the [README](../README.md).
