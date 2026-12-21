# Free tools and services

![Free tools and services, grouped by the job they do.](../assets/headers/docs-free-tools.svg)

Checked December 2026.

Everything on this page is free at the time of writing (December 2026), or has a free version that is good enough to start with. Free plans change. Check the provider's site before you rely on one.

None of these are sponsored. Where several options do the same job, pick one. More tools is not more safety.

## What you already own

Start here. These are built in, and most people have never opened them.

| Job | Android | iPhone and iPad | Windows | Mac |
| --- | --- | --- | --- | --- |
| Malware protection | [Google Play Protect](https://support.google.com/googleplay/answer/2812853) | Built in, with App Store review | Microsoft Defender Antivirus (Windows Security app) | XProtect and Gatekeeper |
| Password manager | Google Password Manager | Apple Passwords app | Browser built-in | Apple Passwords app |
| Find, lock, erase a lost device | [Find Hub](https://www.google.com/android/find) | [Find My](https://support.apple.com/find-my) | Find my device (Settings) | Find My |
| Backup | Google One backup, Google Photos | iCloud Backup | OneDrive folder backup, File History | Time Machine, iCloud |
| Scam call and text filtering | Phone and Messages app spam protection | Call screening or Silence Unknown Callers, message filtering | Not applicable | Not applicable |
| Account security review | [Google Security Checkup](https://myaccount.google.com/security-checkup) | Settings > your name > Sign-In and Security | [Microsoft account security](https://account.microsoft.com/security) | Same as iPhone |
| Simplified home screen with fewer buttons | Maker-specific "easy mode" | [Assistive Access](https://support.apple.com/guide/assistive-access-iphone/welcome/ios) | Not applicable | Not applicable |

## Check whether a device is still supported

| Tool | What it does |
| --- | --- |
| [endoflife.date](https://endoflife.date/) | Community-maintained support dates for phones, Windows, macOS, and much more |
| [Samsung security updates list](https://security.samsungmobile.com/workScope.smsb) | Which Samsung models still get monthly, quarterly, or biannual updates |
| [Google Pixel update dates](https://support.google.com/pixelphone/answer/4457705) | The guaranteed update end date for every Pixel |
| [Apple security releases](https://support.apple.com/en-us/100100) | The latest security update for each Apple system |
| [Windows lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-11-home-and-pro) | Which Windows 11 versions are in support. Windows 10 reached end of support in October 2025 |

## Passwords and sign-in

| Tool | Free plan | Notes |
| --- | --- | --- |
| Built-in password manager (Google, Apple) | Yes | The easiest start. Works best if the person stays in one ecosystem |
| [Bitwarden](https://bitwarden.com/) | Yes, unlimited passwords and devices | Open source, works everywhere. Paid family plan adds sharing |
| [Proton Pass](https://proton.me/pass) | Yes | Open source, works everywhere |
| [KeePassXC](https://keepassxc.org/) | Yes, fully | For technical users. You manage the file and its backup yourself |
| [Have I Been Pwned](https://haveibeenpwned.com/) | Yes | Check whether an email address appears in known data breaches |
| [2FA Directory](https://2fa.directory/) | Yes | Look up whether a site supports two-step sign-in and how to turn it on |
| [Passkeys Directory](https://www.passkeys.directory/) | Yes | Which sites support passkeys |
| Authenticator apps (Google Authenticator, Microsoft Authenticator, [Ente Auth](https://ente.io/auth/)) | Yes | Any of them works. Turn on the app's backup so codes survive a lost phone |

## Filtering DNS (blocks scam sites in every app)

| Service | Free plan | Blocks | Notes |
| --- | --- | --- | --- |
| [Quad9](https://www.quad9.net/) | Yes, unlimited | Malware and phishing | Nonprofit. No account, nothing to manage. Does not block ads |
| [Cloudflare 1.1.1.1 for Families](https://one.one.one.one/family/) | Yes, unlimited | Malware, and optionally adult content | No account needed. Does not block ads |
| [AdGuard DNS](https://adguard-dns.io/) | Yes (public servers, or a personal plan with a monthly query cap) | Ads, trackers, malware | Public servers need no account |
| [NextDNS](https://nextdns.io/) | Yes, with a monthly query cap | Malware, phishing, ads, trackers; fully customizable | Used in this repository's worked example. Past the free cap the internet keeps working but nothing is blocked, with no warning on the device |
| [Control D](https://controld.com/free-dns) | Yes (preset public resolvers) | Malware, ads, and other presets | Custom profiles are paid |
| [CleanBrowsing](https://cleanbrowsing.org/filters/) | Yes (three free filters) | Malware, adult content | Popular for families with children |

How to set it: on Android, Settings > Network and internet > Private DNS, and enter the provider's hostname (for Quad9, `dns.quad9.net`). On iPhone, install the provider's profile or app. On a home router, set the DNS addresses once and every device on the Wi-Fi is covered.

## Home network and router (free)

Updating many Windows programs at once: see [winget for helpers](home-network.md#winget-for-helpers-update-most-windows-programs-with-one-command). Turning off TV tracking: see [smart TVs and streaming devices](smart-tvs-and-streaming.md#turn-off-the-tracking).

| Step | Notes |
| --- | --- |
| Update the router and turn on its automatic updates | The most neglected device in most homes |
| Change the router's admin password, and turn off remote management, WPS, and UPnP | A free half hour. See [start with the router](home-network.md#start-with-the-router-30-minutes-free) |
| Put smart devices on the guest network | See [home network, smart devices, and updates](home-network.md) |
| Check end-of-support dates at [endoflife.date](https://endoflife.date/) | Replace or quarantine what no longer gets fixes |
| Back up with the tools built in to your devices, plus one drive you unplug | See [backups](backups.md) |

## Safer browsing

| Tool | Notes |
| --- | --- |
| The browser's own protection | Keep Safe Browsing (Chrome), SmartScreen (Edge), or Fraudulent Website Warning (Safari) switched on. In Chrome, [Enhanced protection](https://support.google.com/chrome/answer/9890866) is stronger |
| [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) | Free ad and scam-ad blocker for Chrome, Edge, Firefox, and Safari |
| A browser with blocking built in (Brave, Firefox, Edge) | Fewer scam ads and fake download buttons |

## Check a suspicious link, file, or message

Never open the link to check it. Copy it, or take a screenshot.

| Tool | What it checks |
| --- | --- |
| [Microsoft Safety Scanner](https://learn.microsoft.com/defender-endpoint/safety-scanner-download) | A free on-demand second scan of a Windows PC. It stops working 10 days after download. See the [recovery toolkit](recovery-toolkit.md) for more |
| [urlscan.io](https://urlscan.io/) | What a web page does and where it redirects, without you visiting it. Choose Unlisted or Private for anything personal: public scans can be searched by anyone. [urlscan.io](https://docs.urlscan.io/pages/faq) |
| [URLhaus](https://urlhaus.abuse.ch/) | Whether a link is in a database of addresses known to spread malware, from abuse.ch and Spamhaus |
| [PhishTool](https://www.phishtool.com/) | "A forensic phishing email analysis platform" for a suspicious email file. A free Community edition exists, for one user with limited analyses |
| [Hybrid Analysis](https://www.hybrid-analysis.com/), [ANY.RUN](https://any.run/plans/), [Joe Sandbox Basic](https://joesecurity.org/joe-sandbox-cloud), [Triage](https://tria.ge/) | Online sandboxes that run a suspicious file and report what it does. Free tiers are limited, and free results are generally shared publicly: Joe Sandbox Basic lists "Samples & results publicly shared". For helpers. See [safe detonation](safe-detonation.md) |
| [MetaDefender Cloud](https://www.opswat.com/products/metadefender/cloud) | A file checked with "20+ industry-leading anti-malware engines". OPSWAT says it removes files "immediately after analysis" |
| [Sucuri SiteCheck](https://sitecheck.sucuri.net/) | Whether your own website shows signs of malware or blocklisting. It "will not detect anything on the server-side" |
| [Microsoft file submission](https://www.microsoft.com/en-us/wdsi/filesubmission) | Send Microsoft a file you think Defender got wrong, either way. Up to 50 MB |
| [VirusTotal](https://www.virustotal.com/) | Links and files against many security scanners. Do not upload personal documents: uploaded files can be seen by other subscribers |
| [Google Safe Browsing site status](https://transparencyreport.google.com/safe-browsing/search) | Whether Google currently flags a site |
| [Bitdefender Scamio](https://www.bitdefender.com/en-us/consumer/scamio) | A free chatbot that reviews a message, link, or screenshot |
| [Malwarebytes Scam Guard](https://www.malwarebytes.com/solutions/scam-guard) | A scam-checking assistant in the Malwarebytes mobile app |
| Your AI assistant | See the [prompts folder](../prompts/README.md). Useful for a second opinion, never the final word |

A clean result does not prove a link is safe. Brand-new scam sites are often not listed yet. When in doubt, do not click, and go to the real site or app yourself.

## Calls and texts

| Tool | Notes |
| --- | --- |
| Forward spam texts to 7726 | Free with most carriers in the US, UK, Canada, and New Zealand. Australia differs: see [reporting](reporting.md) |
| Your carrier's free scam blocking (US) | AT&T ActiveArmor, T-Mobile Scam Shield, and Verizon Call Filter all have free tiers |
| [National Do Not Call Registry](https://www.donotcall.gov/) (US) | Stops lawful telemarketers, which makes the remaining calls easier to recognize as scams |
| Phone number lock (US) | Free from US carriers. Stops your number being moved without your approval. Search your carrier's site for "number lock" or "port-out protection" |

## Money and identity (US)

| Tool | Notes |
| --- | --- |
| Credit freeze at [Equifax](https://www.equifax.com/personal/credit-report-services/credit-freeze/), [Experian](https://www.experian.com/freeze/center.html), and [TransUnion](https://www.transunion.com/credit-freeze) | Free by law. Do all three. See the [FTC explainer](https://consumer.ftc.gov/articles/what-know-about-credit-freezes-fraud-alerts) |
| [AnnualCreditReport.com](https://www.annualcreditreport.com/) | The official free credit report site |
| [IRS Identity Protection PIN](https://www.irs.gov/identity-theft-fraud-scams/get-an-identity-protection-pin) | Stops someone filing a tax return in your name |
| Bank and card alerts | Turn on a text or app alert for every transaction. Free at almost every bank |
| [Trusted contact](https://www.finra.org/investors/insights/trusted-contact) | A person your brokerage can call if it suspects you are being exploited |
| [IdentityTheft.gov](https://www.identitytheft.gov/) | Recovery plans if your identity is misused |
| [Credit freezes, and the limits of monitoring](credit-freeze.md) | This guide. How to freeze, and why paid monitoring is optional |

## Remote assist

| Tool | Notes |
| --- | --- |
| Quick Assist (built into Windows) | Free, Windows to Windows. Scammers also ask victims to open it. Use it only if it is your one chosen tool, and teach the trusted-helper rule first |
| Screen sharing in FaceTime and Messages (Apple) | Free between Apple devices |
| [RustDesk](https://rustdesk.com/) | Free and open source. Can be self-hosted. See the [remote assist playbook](../playbooks/remote-assist.md) |
| TeamViewer free | Free for personal use only |
| Chrome Remote Desktop | Free, needs a Google account |

## Family controls for children

These are designed for children's accounts. For protecting an adult, see [alternatives](alternatives.md#what-about-family-safety-apps).

| Tool | Platform |
| --- | --- |
| [Google Family Link](https://families.google/familylink/) | Android and Chromebook |
| [Apple Screen Time with Family Sharing](https://support.apple.com/en-us/108806) | iPhone, iPad, Mac |
| [Microsoft Family Safety](https://www.microsoft.com/en-us/microsoft-365/family-safety) | Windows, Xbox, Android |

## Learning

| Resource | From |
| --- | --- |
| [Public threat reports](threat-reports.md) | The yearly reports from the FBI, FTC, Microsoft, Verizon, and others, with prompts for studying them |
| [The six-month curriculum](../training/curriculum.md) | This repository, built from free government and nonprofit material |
| [FTC consumer scam advice](https://consumer.ftc.gov/scams) | US Federal Trade Commission |
| [Pass It On](https://consumer.ftc.gov/features/pass-it-on) | FTC material written for older adults to share |
| [CISA advice for individuals and families](https://www.cisa.gov/audiences/individuals-and-families) | US Cybersecurity and Infrastructure Security Agency |
| [NCSC Cyber Aware](https://www.ncsc.gov.uk/cyberaware/home) | UK National Cyber Security Centre |
| [Global Cyber Alliance toolkits](https://gcatoolkit.org/) | Free toolkits for individuals and small businesses |
| [FTC cybersecurity for small business](https://www.ftc.gov/business-guidance/small-businesses/cybersecurity) | Short guides and quizzes for owners and staff |
| [NIST small business cybersecurity corner](https://www.nist.gov/itl/smallbusinesscyber) | Planning guides and checklists |
| [Learning labs and a home lab](learning-labs.md) | This guide. Free practice accounts and virtual machines |
| [Getting started in cybersecurity](careers.md) | This guide. Free training and a certificate tier list |

## Free for small businesses

| Tool | Notes |
| --- | --- |
| [CISA cyber hygiene services](https://www.cisa.gov/cyber-hygiene-services) | Free vulnerability scanning for US organizations |
| [Cloudflare Zero Trust free plan](https://www.cloudflare.com/plans/zero-trust-services/) | DNS and web filtering for small teams |
| DMARC, SPF, DKIM | Free to publish. See [dmarc.org](https://dmarc.org/) and your email provider's setup guide |
| Security defaults in Microsoft Entra | Free baseline MFA for every Microsoft 365 tenant. See [Microsoft Learn](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults) |
| 2-Step Verification enforcement in Google Workspace | Included in every Workspace edition. See [Google Workspace Admin Help](https://support.google.com/a/answer/9176657) |
Back to the [README](../README.md).
