# Spotting and triaging phishing

![How to recognize a phishing email, check the sender, links, QR codes, and attachments step by step, and practice on examples.](../assets/headers/docs-phishing-triage.svg)

Checked December 2026.

Phishing is a message that pretends to come from someone you trust, to get you to click, open, pay, or give away a password or code. This page teaches a repeatable way to check a message, walks through a full example, and ends with practice questions. For calls, texts, fake profiles, and other channels, see [social engineering](social-engineering.md). For a quick visual summary, see the [phishing tells slides](../training/slides/phishing-tells.md).

## The honest warning first

AI has made phishing harder to spot by eye. The FBI warns criminals use generative AI "to limit grammatical or spelling errors". [FBI IC3](https://www.ic3.gov/PSA/2024/PSA241203). CISA notes "some emails will now have perfect grammar and spelling". [CISA](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing). Attackers also send from real, hacked accounts of people you know. Microsoft has documented attackers "hijacking and replying to ongoing finance-related email threads in the compromised account's mailbox". [Microsoft](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/).

So the most reliable test is not how a message looks. It is **what it asks you to do**. Any message, from anyone, that asks for a password, a code, a payment, a change of bank details, or access to your device gets verified through a channel you already trust. That rule works however good the fake is.

## The tells that still help

NCSC lists the pressure tactics scammers use. [NCSC](https://www.ncsc.gov.uk/collection/phishing-scams/spot-scams):

| Tactic | What it looks like |
| --- | --- |
| Authority | "Criminals often pretend to be important people or organisations": your bank, the tax office, the police, your boss |
| Urgency | A deadline, or a threat of "fines or other negative consequences" |
| Emotion | Fear, worry, or curiosity, or a false offer of help |
| Scarcity | "Fear of missing out on a good deal or opportunity" |
| Current events | Stories that "exploit current news stories, big events or specific times of year" |

The FTC adds that scam emails often "say you need to confirm some personal or financial information", and that "Attachments and links might install harmful malware". [FTC](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams). CISA lists "Incorrect email addresses or links". [CISA](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing).

## Step by step: checking a message

Work through these in order. Stop at the first strong warning sign: you do not need to finish to decide it is a scam.

### Step 1: what does it want?

Ask: does it want me to click, scan, open, call, pay, sign in, reply with information, or install something? If yes, the remaining steps decide whether you verify it another way. If it wants a code, a password, gift cards, crypto, a bank change, or remote access, treat it as a scam until proven otherwise, and verify through a channel you already trust.

### Step 2: the sender

- **Look at the actual address, not the display name.** Anyone can set the display name to "PayPal" or your boss's name. On a phone, tap the name to reveal the address.
- **Check the domain** (the part after the @). Look-alike sites use "a variation in spelling or a different domain", for example .com instead of .net. [CISA](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks). Watch for swapped letters (`rn` for `m`), extra words (`paypal-support-team.com`), and free mail services used for a company (`yourbank.alerts@gmail.com`).
- **Check the reply-to.** If you press Reply and a different address appears, the replies go somewhere else.
- **Business warnings:** a "You don't often get email from" banner or an [External] tag means the message came from outside your organization or from a new sender. [Microsoft](https://learn.microsoft.com/defender-office-365/anti-phishing-policies-about#first-contact-safety-tip).
- **A real address is not proof.** A real account can be hacked, as above.

### Step 3: the links

- **Hover, do not click.** On a computer, rest the pointer on the link and read the address that appears in the corner. On a phone, press and hold to preview. CISA describes checking that the link destination matches the displayed text. [CISA](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks).
- **Read the address from the right.** In `https://login.yourbank.com.secure-verify.net/`, the real site is `secure-verify.net`, not your bank. The part just before the first single `/` is what counts.
- **Be wary of link shorteners, and of links to file-sharing sites** asking you to sign in to "view a document".
- **Better still: do not use the link.** Type the company's address yourself, or use its app.

### Step 4: QR codes

The FTC says: "Don't scan a QR code in an email or text message you weren't expecting." [FTC](https://consumer.ftc.gov/consumer-alerts/2023/12/scammers-hide-harmful-links-qr-codes-steal-your-information). QR codes in email also slip past some filters, because they "appear as an image during mail flow and are unreadable until rendered". [Microsoft](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/protect-your-organizations-against-qr-code-phishing-with-defender-for-office-365/4007041). A QR code also moves you from a protected work computer to a personal phone. If you must scan one, read the address your camera shows before opening it, and apply step 3. On parking meters and posters, check for a sticker placed over the real code.

### Step 5: attachments and risky file types

An unexpected attachment is a warning sign on its own, even from someone you know. CISA lists unsolicited attachments among the signs of phishing. [CISA](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks).

| Type | Examples | Why it is risky |
| --- | --- | --- |
| Programs and scripts | `.exe`, `.msi`, `.scr`, `.bat`, `.cmd`, `.ps1`, `.js`, `.vbs`, `.wsf`, `.hta`, `.jar` | Run code directly. Gmail and Outlook on the web block these by default. [Google](https://support.google.com/mail/answer/6590), [Microsoft](https://learn.microsoft.com/troubleshoot/exchange/outlook-on-the-web-issues/cannot-open-attachments) |
| Shortcuts | `.lnk` | Look like documents but launch a program. Microsoft documented a shortcut used "as a shortcut/launcher for the hidden file". [Microsoft](https://www.microsoft.com/en-us/security/blog/2021/05/28/breaking-down-nobeliums-latest-early-stage-toolset/) |
| Disk images | `.iso`, `.img`, `.vhd`, `.vhdx` | Open like a folder, and have been used to carry malware past security warnings. [Microsoft](https://www.microsoft.com/en-us/security/blog/2021/05/28/breaking-down-nobeliums-latest-early-stage-toolset/) |
| Web pages | `.html`, `.htm` | Can build a fake sign-in page or a malware file inside your browser, a technique Microsoft calls HTML smuggling. [Microsoft](https://www.microsoft.com/en-us/security/blog/2021/11/11/html-smuggling-surges-highly-evasive-loader-technique-increasingly-used-in-banking-malware-targeted-attacks/) |
| Archives | `.zip`, `.rar`, `.7z`, especially password-protected | Can hide any of the above. In this guide's view, a password in the email body is a sign the sender wanted to stop scanners reading it |
| Office documents | `.docm`, `.xlsm`, or any document asking you to "Enable content" or "Enable editing" | Macros can run code. Never enable them on an unexpected document |

**Hidden extensions:** Windows can hide known file extensions, so `invoice.pdf.exe` may show as `invoice.pdf`. In this guide's view, every helper should turn on File Explorer > View > Show > **File name extensions**.

If you are not sure, do not open it. Ask the sender by another channel, or see [safe detonation](safe-detonation.md).

### Step 6: inconsistencies that point to spoofing

- **The headers.** Open the full headers (Gmail: **More > Show original**. [Google](https://support.google.com/mail/answer/29436). Outlook: **More actions > View > View message details**. [Microsoft](https://support.microsoft.com/en-us/outlook/view-internet-message-headers-in-outlook)). Look for `spf=`, `dkim=`, `dmarc=` and, in Microsoft 365, `compauth=` in the Authentication-Results line. A `fail` on a message claiming to be from a big company is a strong warning. A `pass` only proves the message came from that domain, not that the domain is honest: a look-alike domain can pass all three. Microsoft explains each result. [Microsoft](https://learn.microsoft.com/defender-office-365/message-headers-eop-mdo). NCSC explains SPF, DKIM, and DMARC in plain terms. [NCSC](https://www.ncsc.gov.uk/collection/email-security-and-anti-spoofing).
- **Mismatches.** A From address on one domain with a Reply-To or links on another. A company logo but a generic greeting. An "invoice" from a supplier you do not use. A thread from a colleague whose tone or request is suddenly different. A sign-off from a person who does not normally handle that request. These are this guide's examples of inconsistency, and any one of them is enough to verify by another channel.

### Step 7: decide and act

| Situation | Action |
| --- | --- |
| Clearly phishing | Do not reply. Report it (see [reporting](reporting.md)) and delete it. In Gmail and Outlook, use **Report phishing** |
| Unsure | Reach the sender a different way: a number you already have, the company's app, or a new message to an address you know. Never use contact details from the suspicious message |
| You already clicked, typed a password, or opened a file | See [if you were scammed](if-you-were-scammed.md), [recovering an account](account-compromise-recovery.md), and [cleaning up after malware](malware-recovery.md) |
| At work | Report it through your organization's button or process, even if you are not sure, so others are protected |

## A worked example

This is a fictional message, written for practice.

> **From:** Microsoft 365 Admin <no-reply@rnicrosoft-secure.example>
> **Reply-To:** helpdesk.verify@mailbox.example
> **Subject:** Action required: 3 messages held, password expires today
>
> Dear user,
>
> Your mailbox password expires in **2 hours**. Three incoming messages are being held until you confirm your account. Scan the code below with your phone to keep your messages.
>
> [QR code image]
>
> Attachment: `Held_Messages.pdf.html`
>
> Microsoft 365 Security Team

1. **What does it want?** A sign-in, through a QR code or an attachment. Verify before anything else.
2. **Sender:** `rnicrosoft-secure.example`: `rn` imitating `m`, plus an extra word. Not Microsoft's domain.
3. **Reply-To:** a different, unrelated address.
4. **Pressure:** a two-hour deadline, and fear of losing mail. Authority (an "admin"), and a generic "Dear user".
5. **QR code:** moves the sign-in to a phone, away from work protections.
6. **Attachment:** `.pdf.html`. The real type is the last one, `.html`, which can build a fake sign-in page.
7. **Verdict:** phishing. Report it and delete it. If you want to check your mailbox, go to it yourself in the usual way.

## Test yourself

Each example is fictional. Decide **scam** or **probably legitimate**, then check the answer.

1. A text: "Your parcel could not be delivered. Pay the 1.99 redelivery fee at parcel-redeliver[.]example within 24 hours."
2. An email from your colleague's real address, in a reply to a thread you are in, with a link to "the updated invoice" on a file-sharing site that asks you to sign in.
3. An email from your bank's usual address saying your statement is ready, with no link, telling you to sign in to the app as usual.
4. An email with the subject "Payroll update" and an attachment named `Salary_Review_2027.xlsx.lnk`.
5. A LinkedIn recruiter with 40 connections and no work history offers a well-paid remote job, and asks you to install a chat app for the interview.
6. A voicemail: "This is your bank's fraud team. Call us back on 0800 000 0000 about a suspicious payment."
7. A Teams message from "IT Support" outside your organization, saying your account will be locked unless you accept a remote session.
8. A calendar reminder from your own calendar for a dentist appointment you booked.

**Answers:**

1. **Scam.** Unexpected, urgent, small fee, link to an unknown site. See [the FTC on text scams](https://consumer.ftc.gov/articles/how-recognize-and-report-spam-text-messages).
2. **Treat as a scam until verified.** A real account may be hacked. A sign-in page behind a document link is a classic credential trap. Call the colleague.
3. **Probably legitimate.** It asks for nothing and sends you to the app you already use.
4. **Scam.** The real type is `.lnk`, a shortcut that runs a program.
5. **Scam.** Thin profile, too-good offer, and moving you off the platform. LinkedIn lists "Little or no information" and moving the conversation off the site as signs. [LinkedIn](https://www.linkedin.com/help/linkedin/answer/a1338436).
6. **Treat as a scam.** Call the number on your card, not the number in the voicemail. The FTC asks you to report "any number they told you to call back". [FTC](https://consumer.ftc.gov/articles/phone-scams).
7. **Scam.** Microsoft has documented attackers using Teams to impersonate help desk staff. [Microsoft](https://www.microsoft.com/en-us/security/blog/2024/05/15/threat-actors-misusing-quick-assist-in-social-engineering-attacks-leading-to-ransomware/).
8. **Legitimate.** You created it, and it asks for nothing.

**More practice:** [Google's phishing quiz](https://phishingquiz.withgoogle.com/), the "Practice with me" prompt in [triage prompts](../prompts/triage-prompts.md#practice-with-me), and for businesses, [attack simulation training](intune-defender-value.md#train-practice-before-the-real-thing).

## For businesses: a triage process

1. **Make reporting easy,** with a report button in Outlook or Gmail, and thank people who report, even false alarms.
2. **Triage each report** with the steps above, or the business prompt in [triage prompts](../prompts/triage-prompts.md#for-businesses-a-triage-note).
3. **Find everyone who received it,** and remove it from their mailboxes with your email admin tools.
4. **Block the sender, domain, and link** with the Tenant Allow/Block List. [Microsoft](https://learn.microsoft.com/defender-office-365/tenant-allow-block-list-about).
5. **Find anyone who clicked or replied,** and follow [recovering an account](account-compromise-recovery.md) for them.
6. **Turn on the protections** in [Intune and Defender](intune-defender-value.md#prevent-turn-on-what-you-already-own): Safe Links, Safe Attachments, external tagging, and a DMARC record for your own domain.

## Learn more

- [FTC: how to recognize and avoid phishing scams](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams)
- [NCSC: spotting scams](https://www.ncsc.gov.uk/collection/phishing-scams/spot-scams)
- [CISA: recognize and report phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing)
- [CISA: teach employees to avoid phishing](https://www.cisa.gov/audiences/small-and-medium-businesses/secure-your-business/teach-employees-avoid-phishing)

See also: [social engineering](social-engineering.md), [safe detonation](safe-detonation.md), [an AI firewall for messages](ai-firewall.md), and [what attackers are doing now](current-tactics.md).

Back to the [README](../README.md).
