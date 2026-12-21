# Playbook: incident response for a small business

![A one-page plan and contact sheet for the day something goes wrong.](../assets/headers/playbooks-business-incident-response.svg)

An incident response plan is a short written plan, agreed in advance, for who does what when something goes wrong. CISA describes it as a written plan approved by leadership with clear roles, and advises reviewing it with an attorney and keeping it current. [CISA](https://www.cisa.gov/resources-tools/resources/incident-response-plan-irp-basics). NIST's current guidance is SP 800-61 Revision 3 (2025). [NIST](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

This playbook is a starting template for a business of about 1 to 50 people. Print it. Keep a copy off the computer systems it protects.

Checked December 2026.

## Part 1: the contact sheet (fill in before you need it)

| Who | Name and number | Notes |
| --- | --- | --- |
| Incident lead (decides) | | And a deputy if they are away |
| IT helper or managed service provider | | After-hours number |
| Cyber insurer's claims line | | Policy number. Call before hiring anyone: see Part 3 |
| Bank fraud line | | The number on the card or statement, for each bank |
| Attorney | | Ideally one who knows breach notification |
| Domain registrar and DNS host | | Account owner, and how to reach support |
| Microsoft 365 or Google Workspace support | | Which admin account opens tickets |
| Payroll and accounting providers | | For payment and direct deposit fraud |
| Law enforcement | [IC3](https://www.ic3.gov/) (US), local police non-emergency | |
| Key customers and suppliers | | Who to warn if your email was misused |

Also record **where the admin accounts are,** without the passwords: the email tenant, the registrar, the bank portals, the website host, payroll, and every other service where someone holds admin rights. A business that cannot list its own admin accounts cannot lock them down in an emergency.

## Part 2: the first hour

1. **Write down the time and what you saw.** Keep notes as you go: who did what, and when.
2. **Contain, do not destroy.** Disconnect affected computers from the network but do not wipe them yet; they are evidence.
3. **Money first.** If a payment went out, call the bank's fraud line now and ask for a recall. Recovery is most likely when a fraudulent wire is reported to law enforcement within 72 hours. [FinCEN](https://www.fincen.gov/system/files/2026-04/RRPFactSheet.pdf). File at [IC3](https://www.ic3.gov/).
4. **Accounts next.** For a taken-over mailbox, follow [runbook 1](../docs/disaster-recovery.md#runbook-1-a-phished-email-account). For malware that steals sign-ins, follow [runbook 3](../docs/disaster-recovery.md#runbook-3-information-stealing-malware). For the full mailbox checklist and log review, see [recovering an account after phishing](../docs/account-compromise-recovery.md); for devices, see [cleaning up after malware](../docs/malware-recovery.md).
5. **Call the insurer** before engaging an incident response firm or paying anything.
6. **Use a clean channel.** If email may be compromised, coordinate by phone or a separate account.

## Part 3: insurance and outside help

- **Call the insurer early.** Cyber policies commonly require the insurer's prior consent before you hire a vendor or incur costs, and some only pay for firms on their own panel or ones named on the policy before an incident. [Reed Smith](https://www.reedsmith.com/articles/cyber-insurance-claims/pressure-points-in-cyber-insurance-policies-revealed-in-litigation/), [Chubb](https://www.chubb.com/us-en/business-insurance/products/cyber-insurance/non-panel-incident-response-service-providers.html).
- **If you do not have cyber insurance,** the FTC and state insurance regulators explain first-party and third-party coverage and suggest discussing it with an agent. [FTC](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity/cyber-insurance). In the author's experience, insurers' applications usually ask about MFA, endpoint detection, and backups, so those controls also affect whether you can buy cover.

## Part 4: notification

- **Personal data:** all 50 US states, DC, and several territories have breach notification laws. [NCSL](https://www.ncsl.org/technology-and-communication/security-breach-notification-laws). Ask your attorney which apply.
- **The FTC's guide** walks through securing operations, fixing the cause, and notifying, with a model letter. [FTC](https://www.ftc.gov/business-guidance/resources/data-breach-response-guide-business).
- **Regulated businesses** may have their own deadlines. See [compliance basics](../docs/tier-3-small-business.md#compliance-and-insurance-basics).

## Part 5: recover and learn

1. Restore from tested backups. See [disaster recovery](../docs/disaster-recovery.md).
2. Change passwords and revoke sessions for every affected account.
3. Within two weeks, meet and write down what happened, what worked, and what to change. Update this sheet.
4. Practice once or twice a year with a [tabletop exercise](../docs/tabletop-exercises.md).

See also: [Tier 3: small business](../docs/tier-3-small-business.md), [joiner and leaver playbook](joiner-leaver.md), and [reporting](../docs/reporting.md).

Back to the [README](../README.md).
