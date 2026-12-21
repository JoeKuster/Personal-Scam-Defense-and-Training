# Disaster recovery: a plan for the bad day

![A written plan, offline backups, tested restores, and runbooks for a phished account and a failed restore.](../assets/headers/docs-disaster-recovery.svg)

A backup is what you have. A recovery plan is what you do with it, on the worst day, when you are stressed and possibly locked out of your email. This page covers building a simple plan, keeping backups offline, proving them with restore tests, and two worked runbooks: a phished account, and a restore that fails.

Start with [backups](backups.md) if you have none yet. Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026.

## The rule: an untested backup is not a backup

**A backup that has never been restored is a hope, not a backup.** Microsoft's own backup guidance says "a successful backup job alone doesn't demonstrate that a workload is recoverable", and warns of "corrupted backup data" despite "successful backup job completion". [Microsoft](https://learn.microsoft.com/azure/backup/azure-backup-3-2-1-1-0-strategy), [Microsoft cloud security benchmark](https://learn.microsoft.com/security/benchmark/azure/mcsb-v2-backup-recovery#br-4). The US CISA tells organizations to "regularly test the availability and integrity of backups in a disaster recovery scenario". [CISA](https://www.cisa.gov/stopransomware/ransomware-guide).

## Why offline matters

- CISA: "many ransomware variants attempt to find and subsequently delete or encrypt accessible backups", so "Maintain offline, encrypted backups of critical data". [CISA](https://www.cisa.gov/stopransomware/ransomware-guide).
- The UK NCSC advises having "at least one backup offline at any given time", and notes ransomware has "compromised connected cloud storage locations containing backups". [NCSC](https://www.ncsc.gov.uk/blog-post/offline-backups-in-an-online-world).
- In a 2023 survey of 1,200 organizations hit by ransomware, attackers went after backup storage in 93% of incidents. [Veeam](https://www.veeam.com/company/press-release/new-veeam-research-finds-93-percent-of-cyber-attacks-target-backup-storage-to-force-ransom-payment.html). Veeam sells backup software, so read that as a vendor survey.

At home, "offline" means an encrypted drive that is unplugged except while it runs. For a business, add immutable storage, which uses "a write-once-read-many (WORM) model" so nobody can delete a locked copy before its date. [AWS S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html), [Backblaze Object Lock](https://www.backblaze.com/docs/cloud-storage-object-lock).

## Build a plan in an afternoon

Ready.gov's disaster recovery outline fits a family or a small business: priorities, a strategy for each kind of loss, an inventory, a backup strategy, and testing, because "Test the plan periodically to make sure that it works." [Ready.gov](https://www.ready.gov/business/emergency-plans/recovery-plan). Write the answers on paper. Keep one copy in the lockbox and one with your second person.

1. **List what matters most.** Email (it resets everything else), photos, tax and financial documents, the password manager, and for a business, the systems that bring in money.
2. **Decide two numbers for each.** How much you can afford to lose, called the recovery point objective: "The point in time to which data must be recovered after an outage." And how long you can be without it, the recovery time objective. [NIST RPO](https://csrc.nist.gov/glossary/term/recovery_point_objective), [NIST RTO](https://csrc.nist.gov/glossary/term/recovery_time_objective). A family might say "a week of photos, and two days without email."
3. **Write the inventory.** Devices, accounts, where each backup is, and where each recovery key is. See [sensitive data storage](sensitive-data-storage.md).
4. **Prepare the way back into your accounts** before you need it:
   - Google backup codes: a set of 10, each works once. [Google](https://support.google.com/accounts/answer/1187538).
   - Microsoft account recovery code: 25 digits. Print it, keep it "in a safe place", and not on a device you sign in with. [Microsoft](https://support.microsoft.com/en-us/accounts-billing/manage/how-to-get-a-microsoft-account-recovery-code).
   - Apple recovery contact, who gets "only the ability to give you a code". [Apple](https://support.apple.com/en-us/102641).
   - For a Microsoft 365 business: two cloud-only emergency access accounts, excluded from Conditional Access, alerted on use, and tested regularly. [Microsoft](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access).
5. **Name who does what.** Who calls the bank, who restores the laptop, who tells the family or the customers. Include phone numbers on paper: your email may be the thing that is down.
6. **Write the runbooks** below for your own accounts.
7. **Test it.** One restore per backup every six months, and one full drill a year. Write down how long it took. A [tabletop exercise](tabletop-exercises.md) is a good way to rehearse the people side.

## Restore testing, step by step

| Test | How | How often |
| --- | --- | --- |
| Single file | Rename a file, restore the original from each backup, and open it | Every six months |
| Folder of photos | Restore to a different folder and spot-check that pictures open | Every six months |
| Whole device | Restore a full image to a spare drive or a virtual machine, and sign in | Yearly, or before you rely on it |
| Cloud account | Use the provider's restore, such as rolling OneDrive back up to 30 days with Microsoft 365 | Once, so you know where the button is. [Microsoft](https://support.microsoft.com/en-us/office/restore-your-onedrive-fa231298-759d-41cf-bcd0-25ac53eb8a15) |
| Encrypted backup | Prove you can unlock it with the recovery key from the lockbox, not the one in your memory | Yearly |

A restore test passes only when you open the files and they are right, not when the software says "complete".

## Runbook 1: a phished email account

Your email resets every other account, so it comes first. This runbook starts from Microsoft's response steps for a compromised business mailbox and adds the home and follow-up steps. The longer version, with sign-in log checks and blocking, is [recovering an account after phishing](account-compromise-recovery.md). [Microsoft: respond to a compromised cloud email account](https://learn.microsoft.com/en-us/defender-office-365/responding-to-a-compromised-email-account).

**Signs** (from Microsoft's list): missing or deleted mail, inbox rules you did not make that forward mail or move it to odd folders, strange messages in Sent Items such as "I'm stuck in London, send money", new forwarding, a changed signature, password resets or lockouts you did not cause, and the mailbox being blocked from sending.

**Contain (first hour)**

1. **Use a clean device.** If the computer may be infected, scan it before changing passwords. Microsoft's consumer guide says to "run a full scan on your PC before you change your password". [Microsoft](https://support.microsoft.com/help/24ca907d-bcdf-a44b-4656-47f0cd89c245).
2. **Business: disable the account first,** if you can. Otherwise reset the password, and do not email the new one. App passwords survive a reset, so delete them.
3. **Change the password** to a new, unique one, from your password manager.
4. **Sign out everywhere.** Business: revoke sessions. Home: use "sign out of all devices". The FTC lists the same. [FTC](https://consumer.ftc.gov/articles/how-recover-your-hacked-email-or-social-media-account).
5. **Check the security info.** Remove sign-in methods, phones, and devices you do not recognize, then turn on two-step sign-in or passkeys.

**Clean up (same day)**

6. **Remove inbox rules and forwarding you did not create.** Business: include hidden rules. Home: Gmail's filters and forwarding, Outlook's rules. [Google](https://support.google.com/accounts/answer/6294825).
7. **Review connected apps** and revoke anything unfamiliar. Business: review consented apps and admin roles too.
8. **Check recovery email and phone,** so the attacker cannot come back through them.
9. **Look at Sent and Deleted Items** to see who was contacted. Deleted mail can usually be recovered for 14 days by default in Exchange Online. [Microsoft](https://learn.microsoft.com/en-us/exchange/security-and-compliance/recoverable-items-folder/recoverable-items-folder).

**Follow up (this week)**

10. **Warn your contacts** not to click links or send money. [FTC](https://consumer.ftc.gov/articles/how-recover-your-hacked-email-or-social-media-account).
11. **Change passwords on accounts that reset through that email,** starting with the bank and the password manager.
12. **Assume files the account could reach were seen.** OneDrive or Google Drive contents, attachments, tax documents. Freeze your credit if identity documents were there. See [credit freeze](credit-freeze.md).
13. **Check for payment and purchase changes** in linked services. [Google](https://support.google.com/accounts/answer/6294825).
14. **Business: investigate,** using sign-in logs, audit logs, and message trace, before you re-enable the account.
15. **Report it.** See [reporting](reporting.md) and [if you were scammed](if-you-were-scammed.md).
16. **Write down what happened and fix the gap,** for example moving to [passkeys](passkeys.md) if a password was phished.

## Runbook 2: the restore fails or the backup is corrupted

1. **Stop.** Do not overwrite or format anything, including the damaged device. A failed restore is not the end if you still have the original and other copies.
2. **Try the next copy.** This is why 3-2-1 exists: a second backup, an older version, the cloud's version history, the offline drive.
3. **Try an older point in time.** Ransomware or corruption may have been copied into recent backups. Go back to a date before the trouble started.
4. **Restore to a different place** (a new folder, a spare drive, a virtual machine), never over the only copy you have.
5. **Check the files open,** not just that they exist.
6. **If the backup is encrypted, confirm you are using the right key,** from the lockbox list.
7. **For a disk that has failed physically,** stop using it and consider a reputable data recovery service.
8. **Afterward,** find out why. Was the backup never tested? Plugged in during the attack? Missing a folder? Fix it, and run a new restore test.

Preparing for this scenario is mostly the testing above: a restore that fails in a drill is a gift.

## Runbook 3: information-stealing malware

Information stealers copy saved passwords, browser cookies, card details, and crypto wallets, then send them to criminals. [CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-141b). Signs: a warning from your antivirus, a "free" program or game cheat you ran recently, or several accounts taken over at once. See [beyond the password](beyond-the-password.md).

1. **Disconnect the infected device** from the internet. Do not use it to change passwords: anything typed there may be captured.
2. **From a clean device, change the password on your main email first,** then the password manager, banks, and anything that stored a card.
3. **Sign out of all sessions** on every important account. A password change alone does not end stolen sessions: "A password reset alone doesn't revoke all refresh tokens". [Microsoft](https://learn.microsoft.com/entra/fundamentals/users-reset-password-azure-portal).
4. **Remove unknown connected apps, forwarding rules, and recovery details,** as in runbook 1.
5. **Move crypto to a new wallet** created on a clean device, because the old wallet's keys may have been copied.
6. **Call your card issuers** about any cards saved in the browser.
7. **Wipe and reinstall the device,** or restore from a backup made before the infection. See [cleaning up after malware](malware-recovery.md). Scan the backup before restoring. See [runbook 2](#runbook-2-the-restore-fails-or-the-backup-is-corrupted).
8. **Move key accounts to passkeys,** which a stealer cannot reuse on another device. See [passkeys](passkeys.md).
9. **Report it** to [IC3](https://www.ic3.gov/) in the US, or your national agency. See [reporting](reporting.md).

## For a small business

- Use immutable or offline copies for at least one backup, and keep backup admin accounts separate from everyday accounts.
- Consider a separate backup service for Microsoft 365 or Google Workspace data. In this guide's view, the service's own retention and recycle bins are a safety net, not a backup you control.
- Run a full drill yearly and time it against your recovery time objective.
- Keep this page's runbooks with your [incident response plan and contact sheet](../playbooks/business-incident-response.md).

## Learn more

- [CISA #StopRansomware guide](https://www.cisa.gov/stopransomware/ransomware-guide)
- [NCSC: offline backups in an online world](https://www.ncsc.gov.uk/blog-post/offline-backups-in-an-online-world)
- [NIST SP 800-34: contingency planning guide](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [Ready.gov IT disaster recovery plan](https://www.ready.gov/business/emergency-plans/recovery-plan)

See also: [backups](backups.md), [sensitive data storage](sensitive-data-storage.md), [if you were scammed](if-you-were-scammed.md), and [tabletop exercises](tabletop-exercises.md).

Back to the [README](../README.md).
