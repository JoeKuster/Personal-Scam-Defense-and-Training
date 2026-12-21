# Recovering an account after phishing

![Roll passwords, kill sessions and app trusts, remove forwarding, delegates, and rules, then hunt through sign-in logs and block the attacker.](../assets/headers/docs-account-compromise-recovery.svg)

Checked December 2026.

You typed a password into a fake page, approved a prompt you did not start, gave an app permission, or an account is acting strangely. A password change alone does not finish the job. Attackers leave ways back in: open sessions, connected apps, forwarding, delegates, and inbox rules. This page closes each one, then shows how to check the sign-in logs for anything you missed and how to block the attacker.

For the short email-only version, see [runbook 1](disaster-recovery.md#runbook-1-a-phished-email-account). If malware may be on the device, start with [cleaning up after malware](malware-recovery.md).

## The short version

1. **Work from a clean device,** in this order: email, password manager, bank, then everything else.
2. **Change the password, then sign out everywhere.** "A password reset alone doesn't revoke all refresh tokens". [Microsoft](https://learn.microsoft.com/entra/fundamentals/users-reset-password-azure-portal).
3. **Remove the ways back in:** connected apps, forwarding, delegates, inbox rules, recovery details, and app passwords.
4. **Read the sign-in history** for anything you did not do, and keep checking for two weeks.
5. **Move the account to a [passkey](passkeys.md)** so a fake page cannot capture a reusable password again.

## Step 1: roll passwords in the right order

1. **Email first.** It resets everything else.
2. **Then the password manager,** then banks and payment apps, then any account that used the same password.
3. **Use a new, unique password** from your password manager. Do not just change a number or season in the old one. In this guide's view, an attacker who has the old password will try its obvious variations.
4. **Business: reset, then revoke.** Microsoft's offboarding guidance is to reset the password and then select **Sign out of all sessions**. A signed-in session can take up to an hour to end. [Microsoft](https://learn.microsoft.com/microsoft-365/identity/remove-former-employee-step-1). App passwords survive a reset, so delete them. See [runbook 1](disaster-recovery.md#runbook-1-a-phished-email-account).

## Step 2: kill the sessions

A session is a sign-in that is already open. Phishing pages that steal session cookies let the attacker in without the password. See [beyond the password](beyond-the-password.md#why-a-password-change-is-not-enough).

| Account | Where | Source |
| --- | --- | --- |
| Google | Google Account > Security > Your devices > Manage all devices. Sign out of any you do not recognize | [Google](https://support.google.com/accounts/answer/3067630) |
| Microsoft (personal) | Recent activity page. Select "This wasn't me" for anything unfamiliar, which leads you through a password reset and security info check | [Microsoft](https://support.microsoft.com/en-us/help/13782) |
| Apple | Settings > your name > device list, or account.apple.com > Devices. Remove devices you do not recognize. A removed device comes back if it is still signed in, unless it is signed out or erased | [Apple](https://support.apple.com/102649) |
| Facebook and Instagram | Accounts Center > Password and security > Where you're logged in. Log out of sessions you do not recognize | [Meta](https://www.facebook.com/help/211990645501187) |
| Microsoft 365 or Entra (business) | Disable the account, then **Revoke sessions** on the user's overview page | [Microsoft](https://learn.microsoft.com/entra/identity/users/users-revoke-access) |
| Google Workspace (business) | Admin console > the user > Security > Sign-in cookies > Reset. Gmail sessions can take up to an hour to end, and desktop apps such as Drive for desktop are not signed out | [Google](https://support.google.com/a/answer/178854) |

## Step 3: kill OAuth trusts (connected apps)

When you click "Allow" on an app's permission screen, the app gets its own key to your mail, files, or contacts. It keeps that key after you change your password. For business tenants, Microsoft says normal fixes such as "resetting passwords or requiring multifactor authentication (MFA)" are not effective against a malicious app, because the app is outside the organization. [Microsoft](https://learn.microsoft.com/defender-office-365/detect-and-remediate-illicit-consent-grants). See [consent phishing](beyond-the-password.md#tricks-that-skip-the-password).

| Account | Where | Source |
| --- | --- | --- |
| Google | Google Account > third-party connections > Have access to your Google Account > the app > See details > Remove access. Removing access stops future access but may not delete data the app already copied | [Google](https://support.google.com/accounts/answer/13533235) |
| Microsoft (personal) | The apps and services page of your Microsoft account. Select the app, then remove its permissions | [Microsoft Q&A community article](https://learn.microsoft.com/en-us/answers/questions/4375979/article-managing-apps-and-services-connected-to-ou) |
| Microsoft 365 (user) | My Apps portal > the app > revoke permissions | [Microsoft](https://support.microsoft.com/account-billing/edit-or-revoke-application-permissions-in-the-my-apps-portal-169be2b4-ee26-4338-aea8-d19bb2f329ee) |
| Microsoft 365 (admin) | Search the audit log for "Consent to application", review the user's Applications in the Entra admin center, and remove the grant | [Microsoft](https://learn.microsoft.com/defender-office-365/detect-and-remediate-illicit-consent-grants) |

**Business: disable a malicious app, do not just delete it.** Microsoft's playbook says a deleted app "might return later if another user grants consent". [Microsoft](https://learn.microsoft.com/security/zero-trust/security-operations-playbook-app-consent). Then limit who can consent to apps. See the [Microsoft tenant example](microsoft-tenant-example.md).

## Step 4: remove forwarding and download routes

Forwarding sends a copy of every message to the attacker, even after you lock them out.

- **Gmail:** Settings > See all settings > Forwarding and POP/IMAP. Remove forwarding addresses you do not recognize. If you only use Gmail in a browser or the Gmail app, consider turning off POP and IMAP. Google's security tips cover both. [Google](https://support.google.com/mail/answer/7036019).
- **Outlook.com:** Settings > Mail > Forwarding. Clear **Enable forwarding** and save. [Microsoft](https://support.microsoft.com/en-us/outlook/turn-on-or-off-automatic-forwarding-in-outlook-com).
- **Microsoft 365 (admin):** forwarding can be set on the mailbox itself, where the user never sees it. The audit log records it as `Set-Mailbox` with a `ForwardingSmtpAddress`. [Microsoft](https://learn.microsoft.com/purview/audit-troubleshooting-scenarios). To remove it: `Set-Mailbox <mailbox> -ForwardingSmtpAddress $null`. [Microsoft](https://learn.microsoft.com/purview/audit-log-identify-mailboxes).
- **Other download routes:** app passwords, mail apps signed in on devices you do not own, and old POP or IMAP connections. Remove the ones you do not use.

## Step 5: remove delegated access

A delegate is another account allowed to read or send your mail. It does not need your password.

- **Gmail:** Settings > See all settings > Accounts and Import > Grant access to your account. Delete accounts you do not recognize. Google notes a delegate can keep access even when the password expires, so remove the delegate. [Google](https://support.google.com/mail/answer/138350).
- **Microsoft 365 (admin):** list who has Full Access with `Get-MailboxPermission <mailbox>`, and remove an unknown delegate with `Remove-MailboxPermission`. Full Access includes items marked Private. [Microsoft](https://learn.microsoft.com/exchange/recipients/mailbox-permissions). Check Send As too: the audit log records it as `SendAs`. [Microsoft](https://learn.microsoft.com/purview/audit-log-identify-mailboxes).
- **Recovery details:** remove recovery phone numbers and email addresses you did not add, or the attacker can reset the password again. [Google](https://support.google.com/accounts/answer/6294825).

## Step 6: check mailbox rules for backdoors and hidden exfiltration

Inbox rules let an attacker hide their tracks and keep stealing mail. Microsoft describes rules that delete mail, move it to "a less noticeable folder (like RSS)", mark it read, or forward it out, sometimes only for messages with words like "invoice," "phish," or "do not reply". [Microsoft](https://learn.microsoft.com/defender-xdr/alert-grading-playbook-inbox-manipulation-rules).

Open the rules list (Gmail: Settings > Filters and Blocked Addresses; Outlook: Settings > Mail > Rules) and look for:

| Red flag | Why it matters |
| --- | --- |
| Forwards or redirects to an address you do not know | Copies your mail out. Microsoft says an unrecognized forwarding rule means you "can assume that the inbox account was compromised". [Microsoft](https://learn.microsoft.com/defender-cloud-apps/investigate-anomaly-alerts) |
| Deletes mail, or moves it to RSS, Archive, Junk, or Conversation History and marks it read | Hides replies and security alerts from you. [Microsoft](https://learn.microsoft.com/defender-xdr/alert-grading-playbook-inbox-manipulation-rules) |
| Matches words like your bank's name, "invoice," "payment," "password," or "security" | Targets exactly the mail you would need to notice the attack |
| Has a blank name or a name like "." or "..." | Built to be overlooked. Microsoft lists these names as signs. [Microsoft](https://learn.microsoft.com/defender-cloud-apps/investigate-anomaly-alerts) |
| Starts an application or refers to an .exe, .zip, or URL | A known Outlook persistence trick. [Microsoft](https://learn.microsoft.com/defender-office-365/detect-and-remediate-outlook-rules-forms-attack) |

Some malicious rules are hidden from the normal rules list. [Microsoft](https://learn.microsoft.com/defender-cloud-apps/investigate-anomaly-alerts). **Microsoft 365 admins** can list them with `Get-InboxRule -Mailbox <mailbox> -IncludeHidden`, and find who created or changed rules by searching the audit log for `New-InboxRule`, `Set-InboxRule`, and `Remove-InboxRule`. [Microsoft](https://learn.microsoft.com/powershell/module/exchangepowershell/get-inboxrule), [Microsoft](https://learn.microsoft.com/purview/audit-log-identify-mailbox-rules).

Also check Sent Items and Deleted Items for messages you did not send. They show who the attacker contacted in your name. Warn those people.

## Step 7: threat hunting, are you still compromised?

Threat hunting here means reading the sign-in history and the change history, looking for anything you did not do. Do it on the day you recover the account, again a week later, and again at two weeks. That schedule is this guide's judgment: attackers sometimes wait before using what they left behind.

### What to look for

- **Sign-ins from places, devices, or browsers you do not use,** especially a successful one soon after you clicked the phishing link.
- **New security changes:** a new phone number, authenticator, passkey, recovery address, or app password.
- **Many failed sign-ins followed by a success,** or sign-in approvals you did not make. See [prompt bombing](beyond-the-password.md#tricks-that-skip-the-password).
- **New rules, forwarding, delegates, or connected apps,** from steps 3 to 6.

**Read locations with care.** In this guide's view, a location from an IP address is a guess: phones, VPNs, and mobile carriers often show a city far away. Look for a device or browser you do not own, or a pattern, not one odd pin. For business logs, Microsoft notes that background sign-ins by some apps show the IP address of the original sign-in, not the current one. [Microsoft](https://learn.microsoft.com/entra/identity/monitoring-health/concept-noninteractive-sign-ins).

### Where to find the logs

| Provider | Where | How far back |
| --- | --- | --- |
| Google | Google Account > Security > Recent security activity. If you see a device you do not use, select "No, secure account" | 28 days. [Google](https://support.google.com/accounts/answer/6076895) |
| Gmail | "Details" link next to "Last account activity" at the bottom of the inbox on a computer | The last 10 IP addresses that used Gmail, and other open sessions. [Google](https://support.google.com/mail/answer/45938) |
| Microsoft (personal) | Recent activity page: date, time, location, IP address, device, and app for each sign-in | 30 days. [Microsoft](https://support.microsoft.com/en-us/help/13782) |
| Apple | The device list (step 2) | [Apple](https://support.apple.com/102649) |
| Facebook and Instagram | Accounts Center > Password and security > Where you're logged in: date, time, location, and device | Current sessions. [Meta](https://www.facebook.com/help/211990645501187) |
| Microsoft 365 or Entra (business) | Entra admin center > Entra ID > Monitoring & health > Sign-in logs. Check both interactive and non-interactive sign-ins | 7 days on Entra ID Free, 30 days on P1 or P2. [Microsoft](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-ins), [Microsoft](https://learn.microsoft.com/entra/identity/monitoring-health/reference-reports-data-retention) |
| Microsoft 365 audit log (business) | Microsoft Purview or Defender portal > Audit. Search for `New-InboxRule`, `Set-Mailbox`, `Consent to application`, and the user's activity | 180 days by default. Reading individual messages (`MailItemsAccessed`) needs higher licensing. [Microsoft](https://learn.microsoft.com/purview/audit-log-search-for-mailbox-activities), [Microsoft](https://learn.microsoft.com/purview/audit-log-identify-mailboxes) |
| Google Workspace (business) | Admin console > Reporting > Audit and investigation > User log events. Filter on "Is suspicious" | Sign-ins from mail apps and other non-browser apps are mostly not logged here. [Google](https://support.google.com/a/answer/4580120) |

The short retention on free business plans is one reason to export logs before you need them. Entra log retention is not retroactive: upgrading later does not bring back expired logs. [Microsoft](https://learn.microsoft.com/entra/identity/monitoring-health/reference-reports-data-retention).

### A business hunting checklist (Microsoft 365)

Run these after you connect to Exchange Online PowerShell. Each reads settings and changes nothing.

```powershell
# Inbox rules, including hidden ones
Get-InboxRule -Mailbox user@example.com -IncludeHidden | Format-List Name,Enabled,ForwardTo,RedirectTo,DeleteMessage,MoveToFolder,MarkAsRead
# Forwarding set on the mailbox itself
Get-Mailbox user@example.com | Format-List ForwardingSmtpAddress,ForwardingAddress,DeliverToMailboxAndForward
# Who else can open the mailbox
Get-MailboxPermission user@example.com | Where-Object { $_.User -notlike 'NT AUTHORITY*' }
# Rule and forwarding changes in the last 30 days
Search-UnifiedAuditLog -StartDate (Get-Date).AddDays(-30) -EndDate (Get-Date) -UserIds user@example.com -Operations New-InboxRule,Set-InboxRule,Set-Mailbox -ResultSize 1000
```

Sources for the commands: [Get-InboxRule](https://learn.microsoft.com/powershell/module/exchangepowershell/get-inboxrule), [mailbox permissions](https://learn.microsoft.com/exchange/recipients/mailbox-permissions), [audit log for rules](https://learn.microsoft.com/purview/audit-log-identify-mailbox-rules). Then check the user's sign-in logs and consented apps, as above. Look for the same attacker IP address on other users. Microsoft recommends reviewing activity from the IP address that created the rule "to detect other compromised users". [Microsoft](https://learn.microsoft.com/defender-cloud-apps/investigate-anomaly-alerts).

## Step 8: block the attacker

**At home:**

- Sign out of all sessions and remove unknown devices (step 2), with a new password and a passkey or authenticator app.
- Report the phishing message as phishing in your mail app, and report the scam. See [reporting](reporting.md).
- Turn on sign-in alerts if the service offers them, and keep watching the logs above.

**In a business:**

| Action | Notes |
| --- | --- |
| Disable the account and revoke sessions while you investigate | Disabling blocks new sign-ins, and revoking ends refresh tokens. Access tokens can last up to an hour. [Microsoft](https://learn.microsoft.com/entra/identity/users/users-revoke-access) |
| Block the sender domain, address, and phishing URL tenant-wide | Tenant Allow/Block List. A blocked domain also stops your users from sending mail to it. [Microsoft](https://learn.microsoft.com/defender-office-365/tenant-allow-block-list-about) |
| Block countries you never sign in from | Conditional Access named locations. Test in report-only mode first, and exclude your emergency access accounts. Conditional Access is checked after the first sign-in factor. [Microsoft](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-by-location) |
| Disable malicious apps | Step 3 |
| Google Workspace | Reset the user's sign-in cookies, reset the password, and review User log events. [Google](https://support.google.com/a/answer/178854) |

**Blocking IP addresses is a weak control on its own.** In this guide's view, attackers change addresses easily and often use addresses in your own country. Blocking is worth doing for the attacker's known addresses, but the durable fixes are phishing-resistant sign-in ([passkeys](passkeys.md)) and requiring a managed device. See [zero trust](zero-trust.md) and the [Microsoft tenant example](microsoft-tenant-example.md).

## Step 9: afterward

- **Warn the people the attacker emailed,** by phone or a new message, not by replying to the attacker's thread.
- **Assume anything in the mailbox or its cloud storage was read.** Freeze your credit if identity documents were there. See [credit freeze](credit-freeze.md).
- **Business:** decide whether the incident must be reported to customers, regulators, or your insurer. See [business incident response](../playbooks/business-incident-response.md).
- **Fix the gap** that let it happen, and run it as a [tabletop exercise](tabletop-exercises.md) so the next one is faster.

## Learn more

- [Microsoft: respond to a compromised email account](https://learn.microsoft.com/en-us/defender-office-365/responding-to-a-compromised-email-account)
- [Microsoft: detect and remediate illicit consent grants](https://learn.microsoft.com/defender-office-365/detect-and-remediate-illicit-consent-grants)
- [Microsoft: alert classification for suspicious inbox manipulation rules](https://learn.microsoft.com/defender-xdr/alert-grading-playbook-inbox-manipulation-rules)
- [Google: secure a hacked or compromised account](https://support.google.com/accounts/answer/6294825)
- [Google: find out if your Google Account has been hacked](https://support.google.com/accounts/answer/140921)
- [FTC: how to recover your hacked email or social media account](https://consumer.ftc.gov/articles/how-recover-your-hacked-email-or-social-media-account)

See also: [cleaning up after malware](malware-recovery.md), [beyond the password](beyond-the-password.md), [disaster recovery](disaster-recovery.md), and [if you were scammed](if-you-were-scammed.md).

Back to the [README](../README.md).
