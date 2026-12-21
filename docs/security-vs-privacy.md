# The difference between security and privacy

![Two different things, sometimes at odds, and the privacy steps worth doing first.](../assets/headers/docs-security-vs-privacy.svg)

Security and privacy are often sold as one thing. They are two different things, and sometimes one is bought at the cost of the other. This page explains the difference, shows where they pull against each other, and lists the privacy steps that are worth doing first.

Not sure what a word means? See the [glossary](glossary.md).

**If you only do one thing:** tell companies not to sell your data. Turn on [Global Privacy Control](https://globalprivacycontrol.org/) in your browser, and use the "Do not sell or share my personal information" link on the sites and services you use most. In some places the law makes them obey.

Checked December 2026. Laws, court cases, and company ownership change, so check the linked sources before you rely on a detail.

## Two different questions

| | Security | Privacy |
| --- | --- | --- |
| The question | Can someone get in who should not? | Who knows what about me, and what do they do with it? |
| The threat | Criminals, intruders, malware | Companies, advertisers, data brokers, and sometimes governments, often acting legally |
| A failure looks like | A stolen password, an emptied account, a locked computer | A profile of you that is sold, shared, or leaked |
| Typical tools | Two-step sign-in, updates, backups, passkeys | Opt-outs, data deletion requests, tracker blocking, sharing less |

These definitions are this guide's plain-language summary, not a legal standard.

A service can be very secure and not private at all. A large email or social media company may protect your account well against criminals while its own business reads your activity to target adverts. The reverse also happens: an anonymous tool can hide who you are and still be easy to break into.

Most of this guide is about security, because scams are a security problem. Privacy still matters to scam defense: the less a stranger can look up about you, the harder it is to write a convincing lie.

## Where they work together

Many good habits help both. A [password manager](tier-0-foundation.md) and [two-step sign-in](passkeys.md) keep criminals out, which also keeps your data from being copied. Encryption protects a message from thieves and from snoops alike. Sharing less gives both a scammer and a data broker less to work with.

## Where they pull against each other

| Situation | The security gain | The privacy cost |
| --- | --- | --- |
| **Security software that reads encrypted traffic** | Some antivirus and workplace tools open your encrypted web traffic to scan it for threats | The tool sees everything, and US CISA has warned that doing this can weaken the connection it inspects. [CISA](https://www.cisa.gov/news-events/alerts/2017/03/16/https-interception-weakens-tls-security) |
| **Home cameras and video doorbells** | You can see who is at the door | The FTC alleged that Ring let employees and contractors view customers' private videos, and failed to stop attackers taking over accounts and cameras. [FTC](https://www.ftc.gov/news-events/news/press-releases/2023/05/ftc-says-ring-employees-illegally-surveilled-customers-failed-stop-hackers-taking-control-users) |
| **Proving your age or identity online** | Keeps some people out of places they should not be | It creates stores of ID documents that can leak. The EFF sets out the privacy case against these schemes. [EFF](https://www.eff.org/issues/age-verification) |
| **A VPN** | Hides your traffic from the network you are on | Hands all of that traffic to the VPN company instead. See [below](#vpns-be-skeptical) |
| **Family or workplace monitoring** | A helper or employer can spot trouble early | The person being watched gives up privacy. This guide's [trusted-helper rule](methodology.md#the-two-rules) exists for that reason |

Neither side is always right. The useful habit is to ask, for each tool: who can see more of my life after I install this, and do I trust them more than who could see it before?

## Decide what you are protecting against

Before you spend money or effort on privacy, work out what you actually need. The EFF calls this a security plan, and asks: what do I want to protect, who do I want to protect it from, how bad would it be if I failed, how likely is it, and how much trouble am I willing to go through? [EFF: your security plan](https://ssd.eff.org/module/your-security-plan).

> In my experience, private browsing is inconvenient no matter how you do it. Decide what you are trying to protect yourself against first, then pick the least effort that covers it. Most people need the basic steps on this page, not an anonymity tool.
>
> The author's view

Three rough levels:

| You want to | Reasonable effort |
| --- | --- |
| Get fewer scam calls, less junk, and a smaller public profile | The [basics](#do-the-basics-first) below |
| Stop your internet provider and advertisers building a browsing profile | The basics, plus [secure DNS](#secure-dns-a-smaller-fix-that-often-does-enough) and a tracker-blocking browser |
| Hide your identity from a capable, determined adversary | Specialist advice. Start with [EFF Surveillance Self-Defense](https://ssd.eff.org/). This guide does not cover it |

## Why anonymous browsing is so hard

Tools that hide where you are do not hide who you are once you tell a site yourself.

The Tor Project, which makes the best-known anonymity browser, says so plainly. If you sign in to a website through Tor, "they still don't know your location but they know who you are." Its own advice lists more habits that undo the protection: adding browser extensions, opening downloaded documents while online, and using file-sharing software over Tor. [Tor Project: staying anonymous](https://support.torproject.org/faq/staying-anonymous/).

A real case shows the point. In 2013 a Harvard student sent bomb threats using Tor and an anonymous email service. Tor was not broken. Harvard's network records showed that he had connected to Tor from the campus network shortly before, and he confessed when questioned. [Schneier on Security](https://www.schneier.com/blog/archives/2013/12/tor_user_identi.html).

The same applies to a VPN or a private browsing window. Sign in to your email, your shop account, or your social media, and that company knows it is you, whatever is in between.

## Do the basics first

These cost little or nothing and help almost everyone.

1. **Tell companies not to sell your data.** Turn on Global Privacy Control, a browser setting that sends the request automatically. California's Attorney General says covered businesses must honor it. [Global Privacy Control](https://globalprivacycontrol.org/), [California Attorney General](https://oag.ca.gov/privacy/ccpa/gpc).
2. **Use your legal rights where you have them.** See [privacy laws where you live](#privacy-laws-where-you-live).
3. **Remove yourself from people-search sites.** These sites sell your address, phone number, and relatives' names. See [data brokers](#data-brokers-and-removal-services) below.
4. **Opt out at your internet and phone provider.** See [your internet provider](#your-internet-provider).
5. **Ask Google to remove results that show your home address, phone number, or email.** [Google: results about you](https://support.google.com/websearch/answer/12719076).
6. **Turn off tracking on your TV and streaming devices.** See [smart TVs and streaming devices](smart-tvs-and-streaming.md).
7. **Freeze your credit.** It is free and stops new accounts being opened in your name. See [credit freeze](credit-freeze.md).
8. **Share less.** Review who can see your social media, and skip optional fields on forms.

## Data brokers and removal services

Data brokers collect and sell personal details. People-search sites are the kind you can see. The US FTC explains what they hold and how to opt out. [FTC: people search sites](https://consumer.ftc.gov/articles/what-know-about-people-search-sites-sell-your-information).

**Do it yourself (free):**

- The [Big Ass Data Broker Opt-Out List](https://github.com/yaelwrites/Big-Ass-Data-Broker-Opt-Out-List) is a maintained list of brokers with opt-out links.
- DeleteMe publishes [free do-it-yourself opt-out guides](https://joindeleteme.com/help/diy-free-opt-out-guide/).
- [Privacy Guides](https://www.privacyguides.org/en/data-broker-removals/) recommends doing the opt-outs by hand first.
- **California residents** can use the state's free deletion platform, DROP, which sends one deletion request to every registered data broker. It opened in January 2026, and brokers began processing requests in August 2026. [California DROP](https://privacy.ca.gov/drop/).

**Pay someone (if you need help):** services such as DeleteMe send the requests for you and repeat them, because profiles come back. Set your expectations first. A 2024 Consumer Reports study followed 32 volunteers for four months and found that paid removal services, taken together, removed only about a third of the profiles found. Results varied a lot between services. [The Record on the Consumer Reports study](https://therecord.media/data-removal-services-mostly-worthless-study).

A removal service is a convenience, not a cure. It also means giving one more company your personal details so it can search for them.

## VPNs: be skeptical

A VPN (virtual private network) sends your internet traffic through another company's computers. It does not make your traffic disappear. It changes who can see it. The EFF puts it this way: a VPN hides your browsing from your internet provider, but it is all visible to the VPN provider. [EFF: choosing a VPN](https://ssd.eff.org/module/choosing-vpn-thats-right-you).

So the real question is whether you trust the VPN company more than your internet provider. Often you know far less about it.

### "No logs" is an advertising claim

Many VPNs promise they keep no records. Several have been shown otherwise:

| VPN | What happened | Source |
| --- | --- | --- |
| HideMyAss, 2011 | Complied with a UK court order and supplied records that helped identify a member of the LulzSec hacking group | [TorrentFreak](https://torrentfreak.com/vpn-providers-mull-fraudster-database-in-wake-of-lulzec-fiasco-111006) |
| IPVanish, 2016 | Advertised no logs, yet gave US investigators a user's name, email, home internet address, and connection times. It came to light in 2018 | [TorrentFreak](https://torrentfreak.com/ipvanish-no-logging-vpn-led-homeland-security-to-comcast-user-180505/) |
| PureVPN, 2017 | An FBI affidavit in a cyberstalking case showed the company could tie a customer to the addresses he connected from | [TorrentFreak](https://torrentfreak.com/purevpn-explains-how-it-helped-the-fbi-catch-a-cyberstalker-171016) |
| UFO VPN and six related apps, 2020 | Seven "no log" VPN apps, apparently one product under different names, left more than a billion user records open on the internet, including passwords in plain text | [Comparitech](https://www.comparitech.com/blog/information-security/ufo-vpn-data-exposure/) |

To be fair, some claims have held up when tested. Private Internet Access produced nothing useful in two FBI cases, and Mullvad reported that Swedish police left a 2023 search with no customer data. [TorrentFreak on Private Internet Access](https://torrentfreak.com/private-internet-access-no-logging-claims-proven-true-again-in-court-180606/), [Mullvad's statement](https://mullvad.net/en/blog/2023/4/20/mullvad-vpn-was-subject-to-a-search-warrant-customer-data-not-compromised). A good result in one case shows what happened in that case. It is not a guarantee about tomorrow.

### Many brands, few owners

The VPN market looks crowded and is not.

- One company, Kape Technologies, owns ExpressVPN, CyberGhost, and Private Internet Access, and folded ZenMate into CyberGhost in 2023. [Comparitech](https://www.comparitech.com/blog/vpn-privacy/best-zenmate-vpn-alternatives/). [The Register](https://www.theregister.com/2021/09/14/expressvpn_bought/).
- A 2025 study by Citizen Lab researchers found three groups of Android VPN apps that looked independent, shared hidden ownership and the same security flaws, and had more than 700 million downloads between them. [Citizen Lab: Hidden Links](https://citizenlab.ca/2025/08/hidden-links-analyzing-secret-families-of-vpn-apps/).
- The seven apps in the 2020 leak above appeared to be one white-labeled service: the same product sold under seven names. [Comparitech](https://www.comparitech.com/blog/information-security/ufo-vpn-data-exposure/).

Review sites can be owned by VPN companies too. In 2021 Kape bought the company behind vpnMentor and Wizcase, two large VPN review sites. [TechRadar](https://techradar.com/news/kape-signs-dollar150m-deal-for-fellow-security-firm-webselense). Read "best VPN" lists with care.

### Some "privacy" tools make you less safe

A privacy tool can move your traffic from a connection you had reason to trust to one you do not.

- In 2024 the FBI warned that free VPN apps, including MaskVPN, DewVPN, and ShieldVPN, had secretly turned users' computers into a network that criminals rented to hide their own activity. [FBI notice](https://www.ic3.gov/PSA/2024/PSA240529).
- The Citizen Lab study above found serious security flaws shared across the app families it examined.

Those free apps paid for themselves with their users' computers. If you cannot tell how a free VPN earns its money, be wary of it.

### When a VPN is worth it

A VPN from a company you have reason to trust is useful for hiding your traffic from a network you do not trust, such as hotel or cafe Wi-Fi, and for hiding your location from the sites you visit. It does not stop scams, does not stop tracking by sites you sign in to, and does not make you anonymous. See also [myths and marketing tricks](myths.md).

## Secure DNS: a smaller fix that often does enough

Every time you visit a site, your device first looks up its address. This lookup is called DNS. By default it is sent in the clear, so your internet provider can read, log, and even alter the list of sites you look up.

Secure DNS (also called encrypted DNS, DNS over HTTPS, or DNS over TLS) encrypts those lookups. [Cloudflare: encrypted DNS](https://developers.cloudflare.com/1.1.1.1/encryption/).

How it compares with a VPN:

| What your internet provider can see | Nothing extra | Secure DNS | VPN |
| --- | --- | --- | --- |
| The names you look up | Yes | No | No |
| The addresses you connect to | Yes | Yes | No, only the VPN's address |
| The site name sent when a secure connection starts | Yes | Usually yes | No |
| Who sees it instead | | The DNS service you chose sees your lookups | The VPN company sees everything |

The "usually yes" matters. A newer feature called Encrypted Client Hello hides that site name too, but only on sites and browsers that support it. [Cloudflare: Encrypted Client Hello](https://developers.cloudflare.com/ssl/edge-certificates/ech/).

So secure DNS is not equal to a VPN. It hides less. For the common goal of stopping your provider keeping an easy log of every site you look up, it gets a good share of the benefit for free, with a provider you choose.

**Turn it on:**

- Android: [Private DNS](https://support.google.com/android/answer/9654714)
- Chrome: [Use secure DNS](https://support.google.com/chrome/answer/10468685)
- Firefox: [DNS over HTTPS](https://support.mozilla.org/en-US/kb/firefox-dns-over-https)
- Windows 11: Settings > Network & internet > Wi-Fi or Ethernet > DNS server assignment > Edit. [Microsoft's guide](https://learn.microsoft.com/en-us/windows-server/networking/dns/doh-client-support), [Quad9's Windows 11 guide](https://docs.quad9.net/Setup_Guides/Windows/Windows_11_(Encrypted)/)
- Whole household: a filtering DNS service on the router also blocks known scam sites. See [filtering DNS](tier-1-family-basics.md#filtering-dns-the-simplest-way).

Learn more: [Cloudflare: DNS over TLS and DNS over HTTPS](https://www.cloudflare.com/learning/dns/dns-over-tls/), [Quad9 FAQ](https://quad9.net/support/faq/), [the DNS over HTTPS standard, RFC 8484](https://www.rfc-editor.org/rfc/rfc8484).

## Your internet provider

Your provider carries everything you do online, so it is in a strong position to profile you. A 2021 FTC staff report on six large US providers found that they combined data across their products, used browsing and app data to target adverts, grouped customers by sensitive traits, and offered opt-outs that were hard to use. [FTC](https://www.ftc.gov/news-events/news/press-releases/2021/10/ftc-staff-report-finds-many-internet-service-providers-collect-troves-personal-data-users-have-few).

What you can do:

1. **Use the provider's privacy page and opt out of advertising and data-sharing programs.**
   - [Comcast Xfinity](https://www.xfinity.com/privacy/manage-preference)
   - [Verizon](https://www.verizon.com/privacy/your-privacy-choices). Its Custom Experience program, which uses the sites you visit and apps you use, is on unless you opt out. [Verizon's explanation](https://www.verizon.com/support/verizon-custom-experience-programs-faqs/)
   - [AT&T](https://about.att.com/privacy/choices-and-controls.html)
   - [Spectrum](https://www.spectrum.com/policies/your-privacy-rights-opt-out)
   - Other providers: search the provider's site for "privacy choices" or "do not sell".
2. **Turn on secure DNS** (above), so the provider cannot simply read your lookups.
3. **Check again once a year.** New programs are often switched on by default.
4. **Use your legal rights** if your region has a privacy law (next section).

## Privacy laws where you live

Your rights depend on where you live. Find your region, then use the official page to make a request or a complaint.

| Region | Law | What it gives you, in short | Where to go |
| --- | --- | --- | --- |
| European Union | GDPR | See, correct, delete, and move your data, object to its use, and complain to a regulator | [Find your national authority](https://www.edpb.europa.eu/about-edpb/about-edpb/members_en) |
| United Kingdom | UK GDPR | Much the same rights | [Information Commissioner's Office](https://ico.org.uk/for-the-public/) |
| California | CCPA | Know, delete, and correct your data, and opt out of its sale or sharing | [California Attorney General](https://oag.ca.gov/privacy/ccpa) |
| Other US states | State laws, where passed | Varies. More than twenty states had passed a broad privacy law by mid-2026 | [IAPP state law tracker](https://iapp.org/resources/article/us-state-privacy-legislation-tracker/), [Bloomberg Law](https://news.bloomberglaw.com/privacy-and-data-security/industry-bets-state-privacy-laws-clear-way-for-federal-standard) |
| Canada | PIPEDA | See and correct your data, and complain to the commissioner | [Privacy Commissioner of Canada](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/) |
| Australia | Privacy Act | See and correct your data, and complain to the regulator | [OAIC](https://www.oaic.gov.au/privacy/your-privacy-rights) |
| Brazil | LGPD | Rights overseen by the national authority | [ANPD](https://www.gov.br/anpd/pt-br) |
| Anywhere else | | Look your country up | [UN worldwide list of data protection laws](https://unctad.org/page/data-protection-and-privacy-legislation-worldwide) |

The United States has no single national law covering all personal data. A bill was introduced in Congress in April 2026. [IAPP](https://iapp.org/news/a/us-republicans-introduce-latest-comprehensive-privacy-legislation).

### If your region has no privacy law

You can ask for one.

1. **Find who represents you.**
   - United States, national and state: [USA.gov elected officials](https://www.usa.gov/elected-officials), [find your state legislator](https://pluralpolicy.com/find-your-legislator)
   - United Kingdom: [WriteToThem](https://www.writetothem.com/)
   - Canada: [House of Commons members](https://www.ourcommons.ca/members/en)
   - Australia: [Parliament of Australia members](https://www.aph.gov.au/Senators_and_Members/Members)
   - European Union: [Members of the European Parliament](https://www.europarl.europa.eu/meps/en/home)
2. **Write a short message.** Say that you live in their area. Say what you want: a law that lets you see, delete, and stop the sale of your personal data. Add one sentence on why it matters to you.
3. **If a bill already exists, name it** and ask them to support it. The state tracker above lists US bills.
4. **Keep it polite and brief.** One clear request does more than a long complaint.

## Best practices

- Decide what you are protecting against before you buy anything.
- Do the free basics before any paid tool.
- For every privacy product, ask who sees your data after you install it.
- Treat "no logs", "military grade", and "anonymous" as advertising until shown otherwise.
- Prefer tools you can check: published owners, independent audits, a clear way of earning money.
- Never trade away security for privacy without noticing. Keep updates, backups, and two-step sign-in in place.
- Recheck your opt-outs once a year. They expire, and new programs appear.

## Learn more

- [EFF Surveillance Self-Defense](https://ssd.eff.org/)
- [Privacy Guides](https://www.privacyguides.org/en/basics/threat-modeling/)
- [Consumer Reports Security Planner](https://securityplanner.consumerreports.org/)
- [Tor Project: staying anonymous](https://support.torproject.org/faq/staying-anonymous/)

See also: [smart TVs and streaming devices](smart-tvs-and-streaming.md), [home network, smart devices, and updates](home-network.md), [credit freeze](credit-freeze.md), and [myths and marketing tricks](myths.md).

Back to the [README](../README.md).
