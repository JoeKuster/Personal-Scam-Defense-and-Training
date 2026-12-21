# Playbook: joiners and leavers

![Setting people up safely, and closing every door when they leave.](../assets/headers/playbooks-joiner-leaver.svg)

Accounts left open after someone leaves are a quiet risk: a former employee, or whoever later steals their password, can still get in. This playbook covers both ends for a small business on Microsoft 365. The same steps apply on Google Workspace with different menu names.

Checked December 2026.

## When someone joins

1. **Create the account** with the least access the role needs. No admin roles for daily accounts.
2. **Assign the license and groups,** so policies and apps follow the group, not the person.
3. **Register phishing-resistant sign-in** (a passkey or Windows Hello) on day one. Microsoft-provided text-message codes are being retired from February 2027. [Microsoft](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement).
4. **Enroll their devices** in Intune, or issue a company laptop set up through Autopilot.
5. **Give access to the business password manager** through shared vaults or collections for their role. [Bitwarden](https://bitwarden.com/pricing/business/), [1Password](https://1password.com/business-pricing).
6. **Payment roles:** if they will approve or send payments, train them on the [payments pack](../docs/scenarios.md#small-business-payments-pack) before they get access.
7. **Record what they were given** in the admin and asset register (see the [incident response contact sheet](business-incident-response.md#part-1-the-contact-sheet-fill-in-before-you-need-it)).

## When someone leaves

Microsoft's own sequence, with additions. [Microsoft](https://learn.microsoft.com/microsoft-365/identity/remove-former-employee).

1. **Block sign-in and reset the password,** then **sign out of all sessions.** Microsoft notes that blocking "can take up to 24 hours to take effect", so the reset and sign-out make it immediate. [Microsoft](https://learn.microsoft.com/microsoft-365/identity/remove-former-employee-step-1).
2. **Remove their sign-in methods and devices** from the account.
3. **Wipe or retire company devices** in Intune, and collect hardware.
4. **Preserve the mailbox:** convert it to a shared mailbox or set up forwarding to their manager. If you do either, do not delete the account.
5. **Give their manager access** to OneDrive files that the business needs.
6. **Remove the license** once data is preserved. Microsoft keeps data for 30 days after a license is removed or the account deleted.
7. **Password manager:** remove their access, then **change every shared password they could see,** starting with banking, the domain registrar, and social media.
8. **Payment roles:** tell the bank, and remove them from approval lists and payment portals.
9. **Third-party services:** remove them from every service in the admin register, especially those not linked to Microsoft sign-in.
10. **Check for leftovers:** mail forwarding rules they set, apps they consented to, and shared links to company files.

**For an unfriendly departure,** do steps 1 to 3 and 7 before or during the conversation, not after.

See also: [Tier 3: small business](../docs/tier-3-small-business.md), [incident response](business-incident-response.md), and [ongoing operations](ongoing-operations.md).

Back to the [README](../README.md).
