# Social engineering: every channel

![Phishing by text, call, voicemail, QR code, chat, fake profiles, trusted contacts, deepfakes, help desks, and USB drives, and how to protect yourself from each.](../assets/headers/docs-social-engineering.svg)

Checked December 2026.

Social engineering is tricking a person rather than breaking a computer. Phishing by email is the best-known kind, but the same trick arrives by text, call, voicemail, chat, video, a fake profile, or a parcel in the post. This page is a field guide to each channel. For checking an email step by step, see [phishing triage](phishing-triage.md). For what is most common right now, see [what attackers are doing now](current-tactics.md).

## One rule covers every channel

**Whoever contacts you first does not get a code, a password, a payment, or access to your device, until you have checked through a channel you already trust.** Hang up, close the chat, and call back on a number you already had: the back of your card, the official app, or a saved contact. This guide's [trusted communication plan](trusted-communication.md) makes that a household habit.

## The field guide

| Kind | What it looks like | The tell | What protects you | Source |
| --- | --- | --- | --- | --- |
| **Email phishing** | A message from a "bank", "delivery company", or "IT" with a link or attachment | A request to sign in, pay, or open something you did not expect | [Phishing triage](phishing-triage.md) | [FTC](https://consumer.ftc.gov/articles/how-recognize-and-avoid-phishing-scams) |
| **Smishing** (text messages) | Parcel fees, toll charges, bank alerts, "is this you?" | "Legitimate companies won't ask for information about your account by text" | Do not tap. Use the company's app. Forward spam texts to 7726 in the US and UK | [FTC](https://consumer.ftc.gov/articles/how-recognize-and-report-spam-text-messages), [NCSC](https://www.ncsc.gov.uk/collection/phishing-scams/report-scam-email) |
| **Vishing** (voice calls) | A "fraud team", "police", "tax office", or "tech support" on the phone | Pressure to act now, keep it secret, or move money | Hang up and call the number you already have. "Don't get pressured into making a decision on the spot" | [FTC](https://consumer.ftc.gov/articles/phone-scams) |
| **Voicemail and callback phishing** | A voicemail or email with no link, only "call us on this number" about a charge or subscription | The number came from the message | Never call a number from the message. Microsoft documented emails that "do not have a link or attachment" and instead tell people to call, leading to remote access and ransomware | [Microsoft](https://www.microsoft.com/en-us/security/blog/2021/07/29/bazacall-phony-call-centers-lead-to-exfiltration-and-ransomware/), [CISA](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing) |
| **AI voice and text impersonation** | Texts and "AI-generated voice messages" claiming to be from a senior official or someone you know, then moving you to another app | A known person contacting you in a new way, then asking for something | Verify through a contact you already had. Do not move to another app | [FBI IC3](https://www.ic3.gov/PSA/2025/PSA250515) |
| **Quishing** (QR codes) | A QR code in an email, letter, or sticker on a parking meter | An unexpected code that leads to a sign-in or payment | "Don't scan a QR code in an email or text message you weren't expecting" | [FTC](https://consumer.ftc.gov/consumer-alerts/2023/12/scammers-hide-harmful-links-qr-codes-steal-your-information) |
| **Fake help desk by chat** | A Teams or chat message from "IT Support" outside your organization, then a call and a remote session | Unrequested support asking for remote access | Only accept help you asked for, through your known IT channel | [Microsoft](https://www.microsoft.com/en-us/security/blog/2024/05/15/threat-actors-misusing-quick-assist-in-social-engineering-attacks-leading-to-ransomware/) |
| **Tech support scams** | A pop-up says your computer is infected and to call a number | A warning with a phone number. "Real security pop-up warnings and messages will never ask you to call a phone number" | Close the browser. Never call | [FTC](https://consumer.ftc.gov/articles/how-spot-avoid-and-report-tech-support-scams) |
| **Help desk impersonation** (attacking a business) | A caller pretends to be an employee and asks the help desk to reset a password or sign-in method | A reset request by phone, often urgent | Verify the person on a known number or in person before any reset. Attackers have been documented convincing "IT helpdesk personnel to reset passwords and/or MFA tokens" | [CISA](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a) |
| **Fake LinkedIn profiles and recruiters** | A recruiter or contact with a thin profile and an attractive offer | "Little or no information", unusual photos, pressure to move off LinkedIn, requests for money | Check the person on the employer's own site. Look for LinkedIn's verification badge, but do not rely on it alone | [LinkedIn](https://www.linkedin.com/help/linkedin/answer/a1338436), [LinkedIn](https://www.linkedin.com/help/linkedin/answer/a1359065) |
| **Job scams** | An easy, well-paid job that needs a fee, equipment purchase, or your bank details early | Paying to get a job. "Honest employers ... will never ask you to pay to get a job" | Apply through the employer's own site | [FTC](https://consumer.ftc.gov/articles/job-scams) |
| **Trusted-user phishing** (business email compromise) | A real message from a colleague's or supplier's hacked account, often a reply in a real thread, asking you to pay or change bank details | A change of payment details, or a new urgent request, even from a real address | Call back on a number already on file. Two people approve payment changes. The FBI calls this a "$55 Billion Scam" | [FBI IC3](https://www.ic3.gov/PSA/2024/PSA240911), [Microsoft](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/) |
| **Deepfake voice and video** | A loved one's cloned voice in distress, or a video call with a boss or official | Pressure right after "proving" who they are | A short call or video is no longer proof. Use a family passcode or call back | [FBI IC3](https://www.ic3.gov/PSA/2024/PSA241203), [deepfakes](deepfakes.md) |
| **Baiting with USB drives** | A USB stick in the post, as a "gift" or from a "government agency" | An unexpected device that asks you to plug it in | Never plug in an unknown USB device. In 2022, the FBI warned of criminals mailing USB drives that type commands when plugged in, disguised as packages from Amazon and the US health department | [HHS HC3 summary](https://www.aha.org/cybersecurity-government-intelligence-reports/2022-02-04-hc3-tlp-white-vulnerability-bulletin), [physical security](physical-security.md) |
| **Fake support numbers and adverts** | You search for a company and call a fake number from an advert or forum | A number found by search | Use the company's app, your card, or a bill | [current tactics](current-tactics.md) |

## How to protect yourself and your family

1. **Agree a family passcode** for emergencies and money requests. See [trusted communication](trusted-communication.md#passcodes-simple-and-free).
2. **Save real numbers now:** your bank (from the card), your helper, and key contacts. Call those, never numbers from messages.
3. **Use passkeys** where offered. A fake sign-in page cannot capture them. See [passkeys](passkeys.md).
4. **Slow down when pushed.** Every channel above uses urgency, fear, or excitement. Pressure is the tell.
5. **Lock down what scammers can learn:** limit public profiles, and keep your phone number and family details off public posts. See [what attackers may already know](trusted-communication.md#what-attackers-may-already-know).
6. **Report it.** Reports help others. See [reporting](reporting.md). In the UK, forward suspicious emails to NCSC: "Send us emails that feel suspicious, even if you're not certain they're a scam." [NCSC](https://www.ncsc.gov.uk/collection/phishing-scams/report-scam-email).

## For businesses

- **Payment changes:** a call-back to a number already on file, and two people to approve. See [small business payments](scenarios.md#small-business-payments-pack).
- **Help desk:** a written identity check before any password or sign-in reset, including for executives. See [joiner and leaver](../playbooks/joiner-leaver.md).
- **External chat:** limit who outside your organization can message staff in Teams or similar tools, and label external senders. See [Intune and Defender](intune-defender-value.md#prevent-turn-on-what-you-already-own).
- **Practice:** run [tabletop exercises](tabletop-exercises.md) on each channel, not just email.

## Learn more

- [NCSC: spotting scams](https://www.ncsc.gov.uk/collection/phishing-scams/spot-scams)
- [CISA: avoiding social engineering and phishing attacks](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks)
- [FBI IC3 public service announcements](https://www.ic3.gov/PSA)
- [FTC: phone scams](https://consumer.ftc.gov/articles/phone-scams)

See also: [phishing triage](phishing-triage.md), [deepfakes](deepfakes.md), [scenario packs](scenarios.md), and [the phishing tells slides](../training/slides/phishing-tells.md).

Back to the [README](../README.md).
