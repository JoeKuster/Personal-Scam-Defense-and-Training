# Playbook: a 30/60/90-day small business rollout

![An ordered plan for putting Tier 3 in place, with a test at the end of each stage.](../assets/headers/playbooks-small-business-rollout.svg)

[Tier 3](../docs/tier-3-small-business.md) lists the controls. This playbook puts them in order for a business of about 5 to 50 people on Microsoft 365 Business Premium. The order is this guide's judgment: identity and money first, because most small business losses start with a taken-over mailbox or a redirected payment, then devices, then data.

Each stage ends with an exit test. Do not move on until it passes.

Checked December 2026.

## Before you start

- Confirm every Windows PC runs Pro or higher. Defender and BitLocker management do not support Home. [Microsoft](https://learn.microsoft.com/defender-endpoint/minimum-requirements). Budget for upgrades in [costs](../docs/costs.md).
- Fill in the [incident response contact sheet](business-incident-response.md), including every service where someone holds admin rights.
- Create two emergency access accounts. [Microsoft](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access).

## Days 1 to 30: identity, email, and money

1. Separate admin accounts with passkeys or security keys for anyone with admin rights.
2. MFA for everyone. Phishing-resistant sign-in for owners and anyone who approves payments.
3. Block legacy authentication, and restrict user consent to apps from verified publishers. [Microsoft](https://learn.microsoft.com/entra/identity/enterprise-apps/configure-user-consent).
4. Set outbound spam policy forwarding to Off, so mail cannot be silently forwarded outside. [Microsoft](https://learn.microsoft.com/defender-office-365/outbound-spam-policies-external-email-forwarding).
5. Defender for Office 365 Safe Links, Safe Attachments, and impersonation protection. SPF, DKIM, and DMARC on every domain.
6. Write the payment rule: bank detail changes are confirmed by calling a number already on file, and two people approve. The FBI advises using secondary channels to verify changes to account information. [FBI](https://www.ic3.gov/Home/BEC).
7. Lock the domain: MFA on the registrar account, registrar lock turned on, and records reviewed. [CISA](https://www.cisa.gov/news-events/directives/ed-19-01-mitigate-dns-infrastructure-tampering) (historical directive, still useful), [ICANN](https://www.icann.org/news/blog/do-you-have-a-domain-name-here-s-what-you-need-to-know-part-4).

**Exit test:** every user has registered MFA; a test forwarding rule to an outside address is blocked; a fake "new bank details" email to finance is caught by the written rule in a short drill.

## Days 31 to 60: devices

1. Enroll every company laptop (Autopilot or Entra join) and phone in Intune.
2. Defender for Business onboarded on every device. BitLocker required, recovery keys escrowed.
3. Remove local admin rights from daily accounts. Turn on Windows LAPS so each PC's local admin password is unique and rotated; it is "available at no cost". [Microsoft](https://learn.microsoft.com/windows-server/identity/laps/laps-overview).
4. Conditional Access: require a compliant device for email and files, and block the device code sign-in flow. [Microsoft](https://learn.microsoft.com/entra/identity/conditional-access/policy-block-authentication-flows).
5. Roll out the business password manager with shared vaults by role.

**Exit test:** a personal, unenrolled laptop cannot open company email; a daily user cannot install an unapproved program; Secure Score has been recorded as a baseline. [Microsoft](https://learn.microsoft.com/defender-xdr/microsoft-secure-score).

## Days 61 to 90: data, backup, and people

1. OneDrive known folder move for every laptop. A separate backup of Microsoft 365 data. See [backups](../docs/backups.md).
2. Sensitivity labels for the few document types that matter most. See [sensitive data storage](../docs/sensitive-data-storage.md).
3. Run a full restore test. See [disaster recovery](../docs/disaster-recovery.md).
4. Training for everyone, and the payment fraud session for finance. See the [curriculum](../training/curriculum.md).
5. Adopt the [joiner and leaver playbook](joiner-leaver.md).
6. Run a [tabletop exercise](../docs/tabletop-exercises.md) on a phished mailbox.

**Exit test:** a file restored from backup opens; a leaver drill completes every step; the tabletop gaps are written down with owners.

## After day 90

Follow [ongoing operations](ongoing-operations.md), check [compliance basics](../docs/tier-3-small-business.md#compliance-and-insurance-basics), and review Secure Score monthly.

Back to the [README](../README.md).
