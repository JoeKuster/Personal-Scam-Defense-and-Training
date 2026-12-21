# Tier 3: Small business

![Device management, sign-in rules, and payment checks for a small team.](../assets/headers/docs-tier-3-small-business.svg)

Checked December 2026.

**Cost:** about $22 per user per month at list price for Microsoft 365 Business Premium (about $264 per year paid upfront). **Goal:** everything in Tier 2, plus access that depends on device health, endpoint detection and response, and protection for business email.

Use this tier for a business with staff, customer data, invoices, or payments. Business Premium is sold for organizations of up to 300 users.

## What Business Premium adds over Tier 2

| Capability | Included component | What it stops |
| --- | --- | --- |
| Conditional Access | Microsoft Entra ID P1 | Sign-ins from unmanaged or non-compliant devices, legacy authentication, risky locations |
| Endpoint detection and response | Microsoft Defender for Business | Attacks that get past antivirus, with automated investigation and remediation |
| Email and collaboration protection | Microsoft Defender for Office 365 Plan 1 | Malicious links and attachments, impersonation and spoofing |
| Office apps, mailbox, 1 TB storage | Microsoft 365 apps, Exchange Online, OneDrive | Gives the business one managed platform with file versioning |
| Data protection basics | Sensitivity labels and data loss prevention. See [sensitive data storage](sensitive-data-storage.md) | Accidental sharing of customer data |

## Recommended baseline

1. **Identity:** phishing-resistant MFA (passkeys or Windows Hello) for admins and for anyone who approves payments, MFA for everyone, legacy authentication blocked, separate admin accounts.
2. **Conditional Access:** require a compliant device for email and files, require MFA for all cloud apps, block sign-ins from countries the business never works in.
3. **Devices:** everything from Tier 2, plus Windows Autopilot or Entra join for company laptops, BitLocker, local admin rights removed.
4. **Email:** Defender for Office 365 Safe Links and Safe Attachments on, impersonation protection for owners and finance staff, SPF, DKIM and DMARC on every domain the business owns (including parked ones).
5. **Payments:** a written rule that any change to bank details is confirmed by a phone call to a known number, never by replying to the email. This is free and belongs in place before you buy anything. Email filtering does not help when a vendor's real mailbox has been broken into.
6. **Backups:** OneDrive known folder move for laptops, plus a separate backup of Microsoft 365 data. Backing up that data is the business's job, not Microsoft's. See [backups](backups.md).
7. **Training:** the [six-month curriculum](../training/curriculum.md) for everyone, plus a 15-minute session on invoice and payment fraud for anyone who pays bills.
8. **Read alongside:** [passkeys for a small business](passkeys.md#for-a-small-business), [backups for a small business](backups.md#for-a-small-business), [how Conditional Access decides](device-hardening.md#linking-the-tools-together-conditional-access), [AI rules](ai-safety.md#for-a-small-business), and [physical security](physical-security.md#for-a-small-business).
9. **Practice:** run a [tabletop exercise](tabletop-exercises.md#level-3-your-small-business-60-to-90-minutes) twice a year, and write up the gaps.

## Low-cost hardening that is easy to miss

- **Windows LAPS:** a unique, rotated local administrator password on every PC, "available at no cost". [Microsoft](https://learn.microsoft.com/windows-server/identity/laps/laps-overview).
- **Restrict user consent to apps,** so a phishing link cannot get an app into someone's mailbox. [Microsoft](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-user-consent). See [beyond the password](beyond-the-password.md).
- **Block automatic external forwarding** explicitly. [Microsoft](https://learn.microsoft.com/defender-office-365/outbound-spam-policies-external-email-forwarding).
- **Protect the domain:** MFA on the registrar account, registrar lock on, and a periodic review of DNS records. [ICANN](https://www.icann.org/news/blog/do-you-have-a-domain-name-here-s-what-you-need-to-know-part-4).
- **A business password manager** with shared vaults by role, so leavers can be removed cleanly. See [costs](costs.md) and the [joiner and leaver playbook](../playbooks/joiner-leaver.md).
- **Secure Score** as the monthly measure. [Microsoft](https://learn.microsoft.com/defender-xdr/microsoft-secure-score).

For the order to do all of this in, see the [30/60/90-day rollout](../playbooks/small-business-rollout.md). For the bad day, see the [incident response plan](../playbooks/business-incident-response.md).

## Compliance and insurance basics

Not legal advice. These are pointers to the official starting places.

| If your business | Look at | Source |
| --- | --- | --- |
| Prepares taxes, brokers mortgages, lends, or finances car sales, among others (US) | The FTC Safeguards Rule: a written security program, and notice to the FTC as soon as possible, and no later than 30 days after discovery, of a breach of unencrypted information about 500 or more people | [FTC](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know) |
| Handles patient health information (US) | The HIPAA Security Rule and its risk analysis. A free Security Risk Assessment tool is aimed at small practices | [HHS](https://www.hhs.gov/hipaa/for-professionals/security/guidance/guidance-risk-analysis), [HealthIT.gov tool](https://www.healthit.gov/security-risk-assessment-tool/) |
| Takes card payments | PCI DSS. The self-assessment questionnaire you need depends on how you take cards; ask your bank or payment provider | [PCI SSC](https://www.pcisecuritystandards.org/faq/articles/Frequently_Asked_Question/which-self-assessment-questionnaire-saq-should-i-complete) |
| Holds personal data of customers anywhere in the US | State breach notification laws, which exist in all 50 states | [NCSL](https://www.ncsl.org/technology-and-communication/security-breach-notification-laws) |
| Is thinking about cyber insurance | First-party and third-party coverage, and what the insurer requires before and after an incident | [FTC](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity/cyber-insurance) |

## Licensing trap

Defender for Business does not support mixed licensing with Defender for Endpoint Plan 2. Pick one endpoint product per tenant. The details are in the [Tier 2 licensing traps](tier-2-managed-family.md#licensing-traps).

## Exit check

- [ ] MFA is on for every mailbox.
- [ ] A sign-in from an unmanaged device is blocked.
- [ ] The payment rule is written and staff can repeat it.
- [ ] A file was restored from backup.

## Free steps to take before you buy anything

1. Turn on MFA for every mailbox. It is included in every Microsoft 365 and Google Workspace plan.
2. Write the payment call-back rule and teach it. See the [small business payments pack](scenarios.md#small-business-payments-pack).
3. Publish SPF, DKIM, and DMARC for your domain.
4. Remove admin rights from everyday accounts.
5. Confirm backups exist and that someone has restored a file from them.

## On another platform

Business Premium is the worked example. The same tier on Google Workspace, Apple, or independent tools is in [alternatives](alternatives.md#the-same-tiers-on-each-ecosystem).

## Official documentation and free guidance

- [Microsoft 365 Business Premium security overview](https://learn.microsoft.com/en-us/microsoft-365/business-premium/)
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Microsoft Defender for Business](https://learn.microsoft.com/en-us/defender-business/mdb-overview)
- [Safe Links in Defender for Office 365](https://learn.microsoft.com/en-us/defender-office-365/safe-links-about)
- [Set up DMARC](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dmarc-configure)
- [FTC cybersecurity for small business](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity)
- [NIST small business cybersecurity corner](https://www.nist.gov/itl/smallbusinesscyber)
- [CISA free cyber hygiene services](https://www.cisa.gov/cyber-hygiene-services)

**Ask your AI assistant:** "Write a one-paragraph payment verification rule for my [type of business] that staff can follow without asking me." More in the [small business prompts](../prompts/small-business-prompts.md).

Previous: [Tier 2](tier-2-managed-family.md). Next: [Tier 4](tier-4-enterprise.md). Back to the [README](../README.md).
