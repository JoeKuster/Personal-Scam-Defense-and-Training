# Six-month training curriculum (free)

![Ten minutes a month for six months, plus optional extra sessions.](../assets/headers/training-curriculum.svg)

Checked December 2026.

One short item a month, about 10 to 15 minutes each, from government agencies and nonprofits. Do month 1 together. Afterward, send one link a month and talk about it for five minutes.

Celebrate every scam the protected user reports. Never shame a click.

| Month | Item | Why |
| --- | --- | --- |
| 1 | [Phishing Quiz by Google Jigsaw](https://phishingquiz.withgoogle.com/), done together. Made-up name and email are fine | Interactive starting point. Write down the score to compare in month 6. It is not a grade |
| 2 | [FTC: How To Recognize and Avoid Phishing Scams](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams) | The core warning signs in emails and texts |
| 3 | [Deepfakes and cloned voices](../docs/deepfakes.md), [FTC: family emergency scams](https://consumer.ftc.gov/articles/scammers-use-fake-emergencies-steal-your-money) and [government impersonation scams](https://consumer.ftc.gov/articles/how-avoid-government-impersonation-scam). Then agree on a family passcode | Impersonation calls: fake banks, agencies, and relatives in trouble |
| 4 | [FTC: How To Spot, Avoid, and Report Tech Support Scams](https://consumer.ftc.gov/articles/how-spot-avoid-and-report-tech-support-scams), plus the [fake CAPTCHA rule](../docs/scenarios.md#fake-captcha-and-paste-this-command-pages) | Fake virus pop-ups, remote-access tricks, and pages that tell you to paste a command |
| 5 | [FTC: gift card scams](https://consumer.ftc.gov/articles/avoiding-and-reporting-gift-card-scams) and [romance scams](https://consumer.ftc.gov/articles/what-know-about-romance-scams) | Payment pressure, and scams that build a relationship first |
| 6 | Retake the [Phishing Quiz](https://phishingquiz.withgoogle.com/), then do one practice scam call together using the [practice call prompt](../prompts/learner-prompts.md#practice-a-scam-phone-call) or a family member | Compare with month 1, and rehearse hanging up |

Most items are from US agencies. The warning signs apply everywhere. Phone numbers and reporting sites in them are for the US.

## Extra sessions (optional, any order)

| Session | Item | Why |
| --- | --- | --- |
| A | Restore one file from your backup, then unplug the drive. [Backups](../docs/backups.md) | A backup nobody has tested is a hope |
| B | Update the router and move smart devices to the guest network. [Home network](../docs/home-network.md) | The most neglected device in the house |
| C | Add a passkey to the main email account. [Passkeys](../docs/passkeys.md) | A fake site cannot capture it |
| D | Freeze credit (US), and read what monitoring cannot do. [Credit freezes](../docs/credit-freeze.md) | Free, and blocks a whole type of fraud |
| E | Read [myths and marketing tricks](../docs/myths.md) and [using AI tools safely](../docs/ai-safety.md) | Fear sells, and AI gets things wrong |
| F | Skim [what attackers are doing now](../docs/current-tactics.md), then re-score your matrix | Tactics change |
| G | Run one 20-minute [tabletop exercise](../docs/tabletop-exercises.md) and write down the gaps | Practice beats reading |
| H | Show the [phishing tells slides](slides/phishing-tells.md), then try the [practice questions](../docs/phishing-triage.md#test-yourself) | AI-written scams no longer look sloppy |

## Keep handy after month 6

- [CISA advice for individuals and families](https://www.cisa.gov/audiences/individuals-and-families): recognize and report phishing, strong passwords, MFA, software updates.
- [National Cybersecurity Alliance online safety basics](https://staysafeonline.org/resources/online-safety-basics): short webinars and guides.
- FTC consumer alerts: pick one new scam alert a month to share.
- [FTC: spam text messages](https://consumer.ftc.gov/articles/how-recognize-and-report-spam-text-messages) and forwarding them to 7726.
- [Global Cyber Alliance: Cybersecurity for Individuals](https://edu.globalcyberalliance.org/bundles/cybersecurity-for-individuals), a free course (needs a free sign-up).
- Report real scams: see [how to report a scam](../docs/reporting.md).

## Learn with an AI assistant

The [learner prompts](../prompts/learner-prompts.md) add practice between monthly items: a quiz that mixes real and fake messages, a role-play scam call, and a ten-minute coach.

## Small businesses

Add a 15-minute session on invoice and payment fraud for anyone who pays bills, and a written rule that any change to bank details is confirmed by a phone call to a known number.

## For helpers: phishing simulation (optional, later)

Most families do not need this.

Free simulation tools exist (GoPhish is the best-known open-source one), but sending realistic phishing to a personal email address or phone runs into mail filtering, sending-service rules, and trust issues. Start with the curriculum. If you add simulation later:

- Get the protected user's agreement that tests will happen, without saying when.
- Send from a domain you own, with SPF, DKIM and DMARC, using modern authentication (many mail services are retiring basic SMTP authentication).
- Commercial SMS services often forbid phishing-style content even for tests. A spare phone with a prepaid SIM is the simplest SMS path.
- Every click lands on a short, kind teaching page.

Businesses at Tier 4 can use Microsoft Defender for Office 365 Plan 2 Attack Simulation Training for tenant mailboxes instead.
Back to the [README](../README.md).
