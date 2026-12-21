# Storing sensitive information: a scoring matrix

![Where to keep tax returns, medical records, and financial papers, and what each option does not protect.](../assets/headers/docs-sensitive-data-storage.svg)

Tax returns, bank statements, medical records, passport scans, and recovery keys are what scammers and thieves want most. There are many ways to store them, from a locked filing box to an encrypted cloud vault, and each one protects against some threats and not others. This page compares the common options, says plainly what each does not protect against, and ends with a layered recipe.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026. Products and plans change, so check the linked sources before you rely on a detail.

## The one lesson: no single option covers everything

A common surprise: **disk encryption (BitLocker, FileVault) does not protect the cloud copy.** BitLocker is built for "lost, stolen, or inappropriately decommissioned devices". [Microsoft](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/). If your tax folder also syncs to OneDrive or iCloud and a scammer phishes your account, they download it from the cloud. The laptop's encryption never comes into play. Microsoft warns that stolen sign-in tokens get attackers in "even if that user has satisfied multifactor authentication". [Microsoft](https://learn.microsoft.com/security/zero-trust/security-operations-playbook-token-theft).

The same goes for malware. Once you are signed in, Windows applies "its normal file permissions" and the encryption is out of the way. [Microsoft](https://learn.microsoft.com/windows/security/hardware-security/tpm/how-windows-uses-the-tpm). Information-stealing malware takes saved browser data, financial credentials, and files matching chosen extensions from a running computer. [FBI and CISA advisory](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-141b).

So you need layers. Each one below covers a gap the others leave.

## The scoring matrix

Scores are this guide's judgment, based on the sources in the next table: **0** no protection, **1** a little, **2** good, **3** strong. "Phished account" means someone has your cloud or email sign-in. "Unlocked device" means malware or a person using your computer while you are signed in.

| Option | Lost or stolen device | Phished account | Malware on unlocked device | Sent to the wrong person | Data loss (deleted, ransomware, failure) | Cost |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| Plain cloud storage (OneDrive, Google Drive, iCloud) with two-step sign-in | 2 | 1 | 0 | 1 | 2 | Free tier, or paid |
| OneDrive Personal Vault | 2 | 2 | 1 | 1 | 2 | Included with OneDrive |
| Plain USB thumb drive | 0 | 3 | 1 | 1 | 1 | Low |
| Encrypted USB drive (BitLocker To Go, or a hardware-encrypted drive) | 3 | 3 | 1 | 2 | 1 | Low to moderate |
| Whole disk encryption (BitLocker, FileVault) | 3 | 0 | 0 | 0 | 0 | Free, built in |
| Password-encrypted Office document | 2 | 2 | 1 | 2 | 0 | Free with Office |
| 7-Zip archive with AES-256 | 2 | 2 | 1 | 2 | 0 | Free |
| Password manager (secure notes and file attachments) | 3 | 2 | 1 | 2 | 2 | Free tier, or paid |
| Purview sensitivity label with encryption (business) | 2 | 1 | 1 | 3 | 0 | Business Premium or E3 and up |
| Purview data loss prevention (business) | 0 | 1 | 1 | 3 | 0 | Business Premium or E3 and up |
| Encrypted email (Purview Message Encryption, S/MIME) | 1 | 1 | 0 | 2 | 0 | Business Premium or E3 and up |
| Gmail confidential mode | 0 | 0 | 0 | 1 | 0 | Free |
| Azure Key Vault (developers and admins) | 3 | 2 | 1 | 3 | 2 | Pay as you go |
| Encrypted backup drive, kept unplugged | 3 | 3 | 3 | 2 | 3 | Low |
| Paper in a locked, fire-resistant box | 3 | 3 | 3 | 2 | 1 | Low |

Read across a row to see the gaps. Whole disk encryption scores 3 for a stolen laptop and 0 for nearly everything else, which is exactly why it is a layer and not a plan.

## What each option does, and what it does not protect against

| Option | What it does | What it does not protect against | Source |
| --- | --- | --- | --- |
| Whole disk encryption | Makes a powered-off or stolen device unreadable. On Apple silicon and T2 Macs, data is encrypted automatically, and FileVault adds a further layer | Cloud copies, a phished account, malware or a person using the device while you are signed in. A sleeping laptop may not ask again. Losing the recovery key loses the data | [BitLocker](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/), [countermeasures](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/countermeasures), [FileVault](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac) |
| Cloud storage | Copies files off the device, with version history | Anyone signed in as you, including with a stolen token. Files deleted in a synced folder are deleted in the cloud too, so keep a separate backup. See [backups](backups.md#sync-is-not-backup) | [Microsoft token theft](https://learn.microsoft.com/security/zero-trust/security-operations-playbook-token-theft), [restore your OneDrive](https://support.microsoft.com/en-us/office/restore-your-onedrive-fa231298-759d-41cf-bcd0-25ac53eb8a15) |
| OneDrive Personal Vault | A folder that needs "a second step of identity verification" and locks itself after a few idle minutes | Anything once it is unlocked, and an attacker who controls your second step too | [Microsoft](https://support.microsoft.com/en-us/office/protect-your-onedrive-files-in-personal-vault-6540ef37-e9bf-4121-a773-56f98dce78c4) |
| USB thumb drive | An offline copy that a phished account cannot reach | Loss or theft unless encrypted. A single drive fails without warning. Malware on the computer it is plugged into | [BitLocker To Go](https://learn.microsoft.com/windows/security/operating-system-security/data-protection/bitlocker/faq), [NIST validated drives](https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules) |
| Password-encrypted Office file | The file stays encrypted wherever it is copied, including the cloud | Malware that captures the password, and a forgotten password: "Microsoft does not offer a service to retrieve documents to which passwords have been added." "Restrict editing" is not encryption | [Microsoft how-to](https://support.microsoft.com/en-us/office/protect-a-document-with-a-password-05084cc3-300d-4c1a-8416-38d3e37d6826), [no recovery](https://support.microsoft.com/en-US/Word/you-cannot-recover-a-document-that-is-protected-with-a-password-if-the-password-is-lost-in-word) |
| Encrypted archive (7-Zip) | "Strong AES-256 encryption in 7z and ZIP formats" | The same as an Office file. Choose AES-256: the older ZIP 2.0 encryption is weak. File names inside may still show | [7-Zip](https://www.7-zip.org/) |
| Password manager | Encrypted notes and files: up to 1 GB on 1Password personal and family plans, and 5 GB per user on Bitwarden's paid plans | Malware on an unlocked device, and losing the master password and recovery kit | [1Password](https://support.1password.com/files/), [Bitwarden](https://bitwarden.com/help/attachments/) |
| Purview sensitivity labels | "Protection settings that include encryption and content markings" that stay with the file | Someone signed in as the user, who can open what the user can. Manual labels need Business Premium or E3. Automatic labeling needs E5-class licenses | [Microsoft](https://learn.microsoft.com/purview/sensitivity-labels), [licensing](https://learn.microsoft.com/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description), [auto-labeling](https://learn.microsoft.com/purview/apply-sensitivity-label-automatically) |
| Purview data loss prevention | Spots sensitive data such as Social Security numbers and can "block the sharing" | Theft from a stolen device, and data that does not match a pattern you set up | [Microsoft](https://learn.microsoft.com/purview/dlp-learn-about-dlp) |
| Encrypted email | Purview Message Encryption works "with Outlook.com, Yahoo!, Gmail". An S/MIME message "can only be decrypted by the recipient" | The recipient's own security once they open it | [Purview Message Encryption](https://learn.microsoft.com/purview/ome), [S/MIME](https://learn.microsoft.com/purview/office-365-customer-managed-encryption-features) |
| Gmail confidential mode | Blocks forwarding and downloading, and can expire messages | Google says recipients "can still take screenshots or photos", and malware may still copy the message | [Google](https://support.google.com/mail/answer/7674059) |
| Azure Key Vault | Stores "tokens, passwords, certificates, API keys, and other secrets" for applications | It is designed for application secrets, not a family's documents. Use it for scripts and apps, not tax returns | [Microsoft](https://learn.microsoft.com/azure/key-vault/general/overview), [developer guide](https://learn.microsoft.com/azure/key-vault/general/developers-guide) |
| Paper in a lockbox | No hacker can reach it | Fire, flood, and theft of the box. The FTC advises locking up originals such as birth certificates and passports | [FTC](https://consumer.ftc.gov/consumer-alerts/2025/06/protecting-your-personal-information-which-documents-keep-and-which-shred) |

## Recommendations by type of document

| What | Keep how long | Recommended storage |
| --- | --- | --- |
| Tax returns and records | Generally 3 years, 6 if income was underreported by more than 25%, 7 for a worthless security or bad debt, indefinitely if no return was filed. [IRS](https://www.irs.gov/businesses/small-businesses-self-employed/how-long-should-i-keep-records) | Encrypted file or Personal Vault in the cloud, plus a copy on an encrypted backup drive kept unplugged |
| Bank, investment, and loan papers | Follow the FTC's keep-and-shred list. [FTC](https://consumer.ftc.gov/consumer-alerts/2025/06/protecting-your-personal-information-which-documents-keep-and-which-shred) | Download statements from the bank's site when needed rather than keeping every one. Shred paper copies you no longer need |
| Medical records | You have the right to "see and get a copy of your health record". [HealthIT.gov](https://www.healthit.gov/how-to-get-your-health-record/) | The provider's patient portal for day to day. An encrypted copy of key records (diagnoses, medicines, allergies) on the backup drive and in the password manager for emergencies |
| Birth certificates, passports, Social Security cards | Keep originals | Paper originals in a locked, fire-resistant box. Scans in the password manager or an encrypted file, so a copy survives a fire |
| Passwords and recovery keys | While in use | Password manager, plus a paper copy of the master password hint and recovery keys in the lockbox. See [encryption, keys, and your own PKI](encryption-and-pki.md) |
| Estate papers and wills | Keep current | Paper with the lawyer or in the lockbox. Tell your second person where they are |

Shred what you no longer need. The safest sensitive document is the one you no longer have.

## The layered recipe

1. **Lock the accounts.** Passkeys or two-step sign-in on email and cloud storage. This defends the copies that disk encryption cannot. See [passkeys](passkeys.md).
2. **Encrypt the devices.** BitLocker or FileVault, with the recovery key saved in two places.
3. **Encrypt the most sensitive files themselves** (tax returns, ID scans): Personal Vault, a password manager, or an encrypted file. That way a phished account or a wrongly shared link exposes a locked file, not the contents.
4. **Keep an offline, encrypted backup** that is unplugged when not in use. It is the only option above that scores well for phishing, malware, and data loss at once. See [backups](backups.md).
5. **Keep paper originals locked away,** and shred the rest.
6. **For a business, add labels and data loss prevention** in Microsoft Purview, so protection follows the file and mistakes get caught before they leave.
7. **Plan the recovery.** Know what you would do if the account is phished or the restore fails. See [disaster recovery](disaster-recovery.md).

For most families, steps 1 to 5 cost little or nothing and cover the threats in the matrix.

See also: [backups](backups.md), [disaster recovery](disaster-recovery.md), [encryption, keys, and your own PKI](encryption-and-pki.md), [credit freeze](credit-freeze.md), and [security baselines](security-baselines.md).

Back to the [README](../README.md).
