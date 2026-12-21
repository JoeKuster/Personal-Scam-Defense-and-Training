# Backups: so ransomware is not the end of the world

![Three copies, one unplugged, and a restore you have tested.](../assets/headers/docs-backups.svg)

Checked December 2026.

A good backup turns a disaster into an inconvenience. Ransomware, a stolen phone, a failed drive, a house fire, a mistaken delete, and a locked cloud account all have the same answer: a copy somewhere the problem cannot reach.

Most people who lose everything had a backup of some kind. It was plugged in when the ransomware ran, or it was a sync folder that faithfully copied the damage, or nobody had ever tried to restore from it.

Not sure what a word means? See the [glossary](glossary.md).

## The rule: 3-2-1

- **3 copies** of anything you would hate to lose: the original and two backups.
- **2 different kinds of storage,** such as your computer and an external drive, or your phone and a cloud service.
- **1 copy somewhere else,** away from your home, so a fire, flood, or burglary cannot take all three.

Two additions matter for ransomware and are worth the small effort:

- **One copy that is offline or cannot be changed.** A drive that is unplugged, or a cloud backup that keeps old versions the attacker cannot delete.
- **A restore you have actually tested.** An untested backup is a hope, not a backup. See [restore testing](disaster-recovery.md#restore-testing-step-by-step).

![The 3-2-1 backup rule: three copies, two kinds of storage, one somewhere else, plus one copy kept offline](../assets/diagram-3-2-1-backup.svg)

## Sync is not backup

Services such as OneDrive, iCloud Drive, Google Drive, and Dropbox keep the same files on all your devices. That is syncing. If a file is deleted, damaged, or scrambled by ransomware (locked so you cannot open it) on one device, the change syncs everywhere.

They still help, because most of them keep old versions and deleted files for a limited time, often 30 days. That window is your safety net. Know how long yours is, and do not count on it as the only copy.

## A simple setup for a home (about an hour)

1. **Decide what matters.** Photos, documents, tax and legal papers, a password manager export, and anything you made yourself. Programs can be reinstalled. Memories cannot.
2. **Turn on the built-in backup for each device.**
   - Windows: Windows Backup for settings and folders, and File History to an external drive.
   - Mac: [Time Machine](https://support.apple.com/en-us/104984) to an external drive.
   - iPhone and iPad: iCloud Backup.
   - Android: Backup (in Settings, under Google), which uses your Google account storage.
3. **Buy one external drive** (about $60 to $100). Back up to it on a set day each month, then **unplug it and put it away.** An unplugged drive is the cheapest ransomware protection there is.
4. **Add an off-site copy.** Either a cloud backup service that keeps version history, or a second drive kept at a relative's home or at work and swapped a few times a year.
5. **Check that phone photos really are backing up.** Open the cloud photo site on a computer and look for last week's pictures.
6. **Do a restore test.** Pick one file, delete a copy, and bring it back from each backup. Repeat twice a year.
7. **Write down where the backups are and how to open them,** and keep that with your important papers. Tell your helper.

## A free tool for versioned, encrypted backups: KopiaUI

The built-in tools above are enough for most homes. If you want one tool that backs up a PC or Mac to an external drive or a cloud storage account, keeps many versions, and encrypts everything before it leaves the computer, [Kopia](https://kopia.io/) is a good free option. KopiaUI is its desktop app.

- **What it does:** "Kopia uses end-to-end encryption, with user-controlled encryption keys". Each snapshot "is always incremental", and "Multiple copies of the same file will be stored once", which saves space. Policies set "how frequently/when Kopia should automatically create snapshots". [Kopia](https://kopia.io/docs/features/).
- **Where it can store backups:** cloud storage such as S3-compatible services, Backblaze B2, Azure, and Google Cloud, plus SFTP, WebDAV, and a Kopia repository server. [Kopia](https://kopia.io/docs/features/). A folder on an external drive also works. [Kopia](https://kopia.io/docs/getting-started/).
- **Cost:** free and open source (Apache 2.0). [GitHub](https://github.com/kopia/kopia). Cloud storage is paid separately.
- **Platforms:** Windows, Mac, and Linux. On Windows: `winget install Kopia.KopiaUI`. [Kopia](https://kopia.io/docs/installation/).

**Getting started (about 30 minutes):**

1. Install KopiaUI from the [installation page](https://kopia.io/docs/installation/).
2. Create a repository (the place backups go): an external drive folder, or a cloud storage bucket.
3. Choose a long repository password and **save it in your password manager and on paper.** Kopia warns: "There is absolutely no way to restore any of your backed up files from a repository if you forget your password!" [Kopia](https://kopia.io/docs/getting-started/).
4. Add the folders to protect (Documents, Pictures, Desktop) and set a schedule.
5. **Test a restore.** Mount a snapshot or use Restore, and open one file. Kopia calls mounting "the recommended way of restoring files/directories from snapshots". [Kopia](https://kopia.io/docs/getting-started/).

**Ransomware protection:** malware on the PC can reach a backup the PC can write to. Kopia can use object lock (storage that cannot be changed or deleted for a set time), but "Kopia currently only supports object locks when using an S3 repo", and "Once a bucket has Object Lock enabled, it cannot be disabled". [Kopia](https://kopia.io/docs/advanced/ransomware-protection/). For a home, an external drive you unplug after each backup gives similar protection for free.

## Protect the backup itself

- **Unplug it.** Ransomware encrypts every drive it can reach, including a backup drive left connected and any shared folder on the network.
- **Encrypt it.** A lost or stolen backup drive holds everything. Windows Pro and above (BitLocker To Go), Mac (the "Encrypt backups" option in Time Machine), and most cloud services offer this. Windows Home cannot encrypt an external drive with BitLocker; buy a drive with built-in encryption or use the backup program's own encryption. Save the recovery key on paper before you put any data on the drive. Without it the backup cannot be opened by anyone, including you.
- **Use a different sign-in for the cloud backup** than for your everyday accounts, with two-step sign-in or a [passkey](passkeys.md). An attacker who gets your email should not be able to delete your backups.
- **Keep version history on,** for as long as the service allows.
- **Do not store the only copy of the recovery key on the device being backed up.**

## When the cloud itself is the problem

Cloud providers rarely lose data. People lose access to it far more often.

| What can go wrong | What helps |
| --- | --- |
| Your account is locked, suspended, or taken over | A local copy of what is in it. Recovery codes on paper. A recovery contact |
| You delete something and notice after the recycle bin has emptied | A real backup with long version history |
| The service shuts down or changes its terms | A copy in a format you can open elsewhere |
| A long outage on the day you need a document | Key papers stored offline as well |
| A family member dies or becomes unable to manage the account | A legacy contact (someone you name in the account's settings to get access after your death), and a written list of where things are |
| You stop paying, or a card expires | Calendar reminders. Many services delete data after a grace period |

**Keep your own copy of cloud-only content.** Once or twice a year, export it:

- Google: [Google Takeout](https://takeout.google.com/)
- Apple: [Data and Privacy](https://privacy.apple.com/)
- Microsoft: download from OneDrive, and export mail from Outlook
- Your password manager: an encrypted export, kept offline with your important papers
- Photos: a full download to the external drive

Also back up the things people forget: an authenticator app (turn on its own backup or keep the setup codes), contacts, notes, and the configuration of your router and smart home hub.

## If ransomware hits

1. **Disconnect the device** from Wi-Fi and unplug its network cable. At home, then switch it off. In a business, leave it on but disconnected until your IT person has looked.
2. **Leave your backup drive unplugged.** Do not connect it to the infected device.
3. **From a different device, change the passwords** for email, banking, and your cloud accounts, and sign out other sessions.
4. **Do not pay.** Paying funds the next attack, and many victims who pay never get working files back. Police and government agencies advise against it.
5. **Check whether a free decryption tool exists** at [No More Ransom](https://www.nomoreransom.org/), a project run by police forces and security companies.
6. **Wipe the device completely and reinstall the system.** Cleaning is not reliable.
7. **Restore from a backup made before the infection.** Scan the restored files.
8. **Report it.** See [reporting](reporting.md).
9. **Watch for the recovery scam.** Anyone who contacts you offering to decrypt your files for a fee is a second criminal. See [if you were scammed](if-you-were-scammed.md).

Cloud drives can help here. OneDrive, for example, can roll the whole drive back to a point in the last 30 days if you have a Microsoft 365 subscription. Without one, you can only restore files one at a time. See [restore your OneDrive](https://support.microsoft.com/en-us/office/restore-your-onedrive-fa231298-759d-41cf-bcd0-25ac53eb8a15).

## For a helper

- Set the backup up with the protected user, and add a monthly reminder to your own calendar to check it ran.
- Ask them which three things they would most hate to lose. Check those first.
- Keep a second drive for them at your home, swapped when you visit, encrypted, with the recovery key kept by them, not by you.

## For a small business

- **The provider does not back up your data for you.** Microsoft 365 and Google Workspace keep their service running. Keeping copies of your mail and files is your job. Use a separate backup service.
- **Keep one copy that cannot be changed or deleted** for a set period (called immutable storage or object lock), or kept offline.
- **Backup administration gets its own account,** not used for anything else, with a hardware key. Attackers go for the backups first.
- **Back up more than files:** accounting data, the password manager, device configurations, and the list of who has access to what.
- **Decide two numbers:** how much work you can afford to lose (a day? an hour?), and how long you can be down. They set how often you back up and how fast you must restore.
- **Run a full restore drill once a year,** and write down how long it took.
- **Write a one-page plan** for the day it happens: who to call, where the backups are, and how staff will work meanwhile.

See [Tier 3](tier-3-small-business.md).

## Learn more

- [CISA: StopRansomware](https://www.cisa.gov/stopransomware)
- [UK NCSC: protect your data](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/protect-your-data)
- [No More Ransom](https://www.nomoreransom.org/)

Next: turn these backups into a plan with [disaster recovery](disaster-recovery.md), including what to do when a restore fails. For where to keep the most sensitive files, see [sensitive data storage](sensitive-data-storage.md).

```text
Help me design a backup plan. Ask me, one at a time, what devices I have, where my photos and documents live now, and what I already back up.
Then tell me which of my important things have only one copy, and give me the cheapest plan that reaches three copies with one off-site and one offline.
Remind me how to test a restore.
```

See also: [home network](home-network.md), [hardening devices](device-hardening.md), [Tier 0](tier-0-foundation.md), and [Tier 1](tier-1-family-basics.md).

Back to the [README](../README.md).
