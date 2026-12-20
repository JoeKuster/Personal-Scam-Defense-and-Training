# Tier 3: Small business

**Cost:** about $22 per user per month at list price for Microsoft 365 Business Premium (about $264 per year paid upfront). **Goal:** everything in Tier 2, plus access that depends on device health, endpoint detection and response, and protection for business email.

Use this tier for a business with staff, customer data, invoices, or payments. Business Premium is sold for organizations of up to 300 users.

## What Business Premium adds over Tier 2

| Capability | Included component | What it stops |
| --- | --- | --- |
| Conditional Access | Microsoft Entra ID P1 | Sign-ins from unmanaged or non-compliant devices, legacy authentication, risky locations |
| Endpoint detection and response | Microsoft Defender for Business | Attacks that get past antivirus, with automated investigation and remediation |
| Email and collaboration protection | Microsoft Defender for Office 365 Plan 1 | Malicious links and attachments, impersonation and spoofing |
| Office apps, mailbox, 1 TB storage | Microsoft 365 apps, Exchange Online, OneDrive | Gives the business one managed platform with file versioning |
| Data protection basics | Sensitivity labels and data loss prevention | Accidental sharing of customer data |

## Recommended baseline

1. **Identity:** phishing-resistant MFA (passkeys or Windows Hello) for admins, MFA for everyone, legacy authentication blocked, separate admin accounts.
2. **Conditional Access:** require a compliant device for email and files, require MFA for all cloud apps, block sign-ins from countries the business never works in.
3. **Devices:** everything from Tier 2, plus Windows Autopilot or Entra join for company laptops, BitLocker, local admin rights removed.
4. **Email:** Defender for Office 365 Safe Links and Safe Attachments on, impersonation protection for owners and finance staff, SPF, DKIM and DMARC on every domain the business owns (including parked ones).
5. **Payments:** a written rule that any change to bank details is confirmed by a phone call to a known number, never by replying to the email.
6. **Backups:** OneDrive known folder move for laptops, plus a separate backup of Microsoft 365 data if the business cannot afford to lose it.
7. **Training:** the [six-month curriculum](../training/curriculum.md) for everyone, plus a 15-minute session on invoice and payment fraud for anyone who pays bills.

## Licensing trap

Defender for Business does not support mixed licensing with Defender for Endpoint Plan 2. Pick one endpoint product per tenant, or plan to license everyone for Plan 2 and ask Microsoft Support to switch the experience.
