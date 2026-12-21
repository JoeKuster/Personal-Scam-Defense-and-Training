# Software I like

![The tools the author uses and likes, as one example.](../assets/headers/docs-software-i-like.svg)

This is the software and hardware the author of this guide uses regularly. It is one person's toolkit, offered as an example, not as a shopping list.

**Read this first:**

- **This is personal opinion.** This site does not represent any organization the author works for or is associated with. See the [disclaimer](../README.md#disclaimer).
- **The links are plain links.** There are no affiliate codes.
- **Liking a tool is not proof that you need it.** Apply the same test this guide applies to every product: which threat does it cover, what already covers that for free, and how would you know it worked? See [how to judge a security product](myths.md#how-to-judge-a-security-product).
- **Most of the protection in this guide needs none of these.** [Tier 0](tier-0-foundation.md) is free and uses what is already on your devices. For other options in each category, see [alternatives](alternatives.md) and [free tools](free-tools.md).
- **Checked December 2026.** Products, plans, and prices change.

Not sure what a word means? See the [glossary](glossary.md).

## Accounts and passwords

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [1Password](https://1password.com/) | Password manager for passwords, passkeys, and secure notes, with family and business sharing | One place for every sign-in, on every device, with a travel feature that can take vaults off a device. See [passkeys](passkeys.md) | No free plan. Bitwarden, Apple Passwords, and Google Password Manager are free |
| [Keeper](https://www.keepersecurity.com/) | Password manager for passwords, passkeys, and secure files, with family and business plans | Another strong option for one place for every sign-in, with admin controls for businesses. See [passkeys](passkeys.md) | A limited free plan exists. Check current terms. Bitwarden, Apple Passwords, and Google Password Manager are free |

## Network and connections

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Cloudflare](https://www.cloudflare.com/) | Filtering DNS ([1.1.1.1 for Families](https://one.one.one.one/family/)), plus Zero Trust access tools and website protection for businesses | Blocking known scam and malware sites for a whole household takes five minutes. The business tools put a sign-in check in front of private apps | The family DNS filter is free. The Zero Trust tools have a free plan for small teams |
| [Tailscale](https://tailscale.com/) | A private network between your own devices, wherever they are | Reaching home devices while away without opening any port on the router. See [home network](home-network.md) | Free personal plan |
| [pfSense](https://www.pfsense.org/) | Firewall and router software | Separate networks for trusted devices, smart home devices, and guests, with rules between them | The community edition is free. It needs suitable hardware and patience |

## Microsoft security stack

The worked example in this guide uses a Microsoft tenant. See [the Microsoft tenant example](microsoft-tenant-example.md).

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| The security tools in [Microsoft 365 E7](https://www.microsoft.com/security/pricing/enterprise/security-suites) | Microsoft's top enterprise bundle: Microsoft 365 E5 security (Defender, Entra, Intune, Purview), the Entra Suite, Copilot, and Agent 365 for governing AI agents | One connected set of identity, device, email, and data protection. It is far more than a family needs. A household or small team gets the core of it in Microsoft 365 Business Premium. See [costs](costs.md) | No. Windows Security and a free Microsoft account cover a single home PC |
| [Microsoft Zero Trust guidance](https://learn.microsoft.com/security/zero-trust/zero-trust-overview) | Free documentation and deployment plans | A clear order of work for identity, devices, network, and data | Free |
| [Zero Trust Assessment](https://learn.microsoft.com/security/zero-trust/assessment/overview) | A free tool that reads a Microsoft 365 tenant's settings and reports what to fix | A concrete, prioritized list in place of guesswork. It is a community project maintained by Microsoft staff, not a supported product, and it only reads settings | Free |

A candid note on what this stack is like to live with is in [hardening devices](device-hardening.md#a-candid-remark-about-the-microsoft-security-stack).

## Cloud and patching (for organizations)

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Wiz](https://www.wiz.io/) | Cloud security platform, now part of Google Cloud, that finds exposed and misconfigured resources across the major clouds | Shows which cloud weaknesses an attacker could actually reach. An enterprise tool, not for home use | No |
| [Patch My PC](https://patchmypc.com/) | Keeps third-party Windows programs updated, for managed fleets and for single PCs | Unpatched everyday programs are a common way in. See [keeping everything updated](home-network.md#keeping-everything-updated-without-the-chore) | The [Home Updater](https://patchmypc.com/product/home-updater/) is free |

## Awareness training (for organizations)

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [KnowBe4](https://www.knowbe4.com/) | Security awareness training and simulated phishing for staff | Regular short training and practice emails help a team spot scams. Treat simulation results as one signal, not proof of safety. See [how to judge a security product](myths.md#how-to-judge-a-security-product) | The [six-month curriculum](../training/curriculum.md) in this guide is free. KnowBe4 also offers some free tools |

## Browsing and search

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Brave](https://brave.com/) | Web browser that blocks adverts and trackers by default | Fewer adverts means fewer fake download buttons and fake support numbers | Free |
| [AdGuard](https://adguard.com/) | Blocks adverts and trackers across browsers and apps, with an optional filtering DNS service | Fewer adverts means fewer fake download buttons and fake support numbers, on devices where the browser alone does not cover it. See [filtering DNS](tier-1-family-basics.md#filtering-dns-the-simplest-way) | Free browser extension and a free tier of AdGuard DNS. The apps are paid |
| [DuckDuckGo](https://duckduckgo.com/) | Search engine that does not build a profile of you | Private search. Adverts are still shown, so the rule stands: never call a number or download software from a search result | Free |
| [Ground News](https://ground.news/) | News reader that shows how different outlets cover the same story | Seeing who reports a story, and how, is practice for the same skill that spots a scam: checking a claim against a second source | Limited free version |

## Messaging

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Signal](https://signal.org/) | Private messaging and calls with end-to-end encryption | A good channel for a family group. Scammers use Signal too, so the [contact-first rule](methodology.md#the-two-rules) still applies | Free |

## AI tools

Read [using AI tools safely](ai-safety.md) before connecting any of these to your email, files, or accounts.

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Claude](https://claude.ai/) | AI assistant from Anthropic | Learning, drafting, checking a suspicious message, and working through this guide with the [prompts](../prompts/README.md) | Free plan |
| [ChatGPT](https://chatgpt.com/) | AI assistant from OpenAI | The same uses. A second assistant is a useful cross-check on the first | Free plan |
| [Hermes Agent](https://hermesagent.com/) | Open-source AI agent from Nous Research that runs on your own machine and can use local models | Private or sensitive work can stay on hardware you control. An agent that can act for you needs the cautions in [agents and connectors](ai-safety.md#ai-agents-browser-assistants-and-connectors) | Free and open source |
| [Plaud](https://www.plaud.ai/) | AI voice recorder and note-taker | Turning meetings and thoughts into notes. Tell people before you record, check the law where you are, and never record a family passcode or account details. See [AI note-takers](ai-safety.md) | Paid hardware, with a limited free plan |

## Backup and recovery

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Kopia and KopiaUI](https://kopia.io/) | Open-source backup with encryption, version history, and deduplication, to a drive or cloud storage | Encrypted, versioned backups of a PC or Mac without a subscription to a backup company. Save the repository password safely: without it, nothing can be restored. See [backups](backups.md#a-free-tool-for-versioned-encrypted-backups-kopiaui) | Free and open source. Cloud storage is paid separately |
| [Hiren's BootCD PE](https://www.hirensbootcd.org/) | A bootable rescue USB with a Windows PE desktop and many repair and data recovery tools | Getting files off a PC that will not start, and fixing boot problems. Download only from the official site. See the [recovery toolkit](recovery-toolkit.md) | Free |
| [Rufus](https://rufus.ie/en/) and [Ventoy](https://www.ventoy.net/en/index.html) | Tools that make bootable USB sticks from ISO files | Making Windows installation and rescue drives. Ventoy holds several on one stick | Free and open source |
| [Microsoft Sysinternals](https://learn.microsoft.com/sysinternals/) (Autoruns, Process Explorer) | Free Microsoft utilities that show what runs and what starts automatically | Finding a remote-access tool or unwanted startup item a scanner missed, with VirusTotal checks built in | Free |

## Second-opinion scanners

None of these replaces the rule in [phishing triage](phishing-triage.md): verify a request through a channel you already trust. A clean result is not proof of safety.

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [VirusTotal](https://www.virustotal.com/) | Checks a file, link, or file hash against more than 70 security scanners | The quickest second opinion. Search by hash where you can: "The contents of submitted files or pages may also be shared with premium VirusTotal customers". [VirusTotal](https://docs.virustotal.com/docs/how-it-works) | Free for non-commercial use |
| [urlscan.io](https://urlscan.io/) | Loads a web page on its servers and shows what it does | Seeing where a link really goes without visiting it. Use Unlisted or Private for anything personal | Free tier |
| [URLhaus](https://urlhaus.abuse.ch/) | "a platform from abuse.ch and Spamhaus dedicated to sharing malicious URLs" | A quick check of whether a link is already known to spread malware | Searchable on the web |
| [PhishTool](https://www.phishtool.com/) | "a forensic phishing email analysis platform" | Pulls apart a suspicious email's headers, links, and attachments in one view, for helpers and small teams | Free Community edition, limited |
| [Malwarebytes Free](https://www.malwarebytes.com/mwb-download) | On-demand scanner and cleanup tool | A second scan from a different company after Microsoft Defender. See the [recovery toolkit](recovery-toolkit.md#step-2-second-opinion-scanners) | Free cleanup. Real-time protection is paid |
| [Microsoft Safety Scanner](https://learn.microsoft.com/defender-endpoint/safety-scanner-download) | Microsoft's on-demand scanner | A fresh, portable scan that does not conflict with Defender | Free |

## Notes and work

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Obsidian](https://obsidian.md/) | Note-taking app that stores plain text files on your own device | Your notes stay yours, readable without the app, and easy to back up | Free. Sync is a paid extra |
| [Visual Studio Code](https://code.visualstudio.com/) | Code and text editor | Editing guides like this one. Install extensions only from publishers you recognize, because an extension can read your files | Free |
| [Ubuntu](https://ubuntu.com/) | A free Linux operating system | Servers, and a second life for an older PC that can no longer run a supported version of Windows. See the [Linux guide](platforms/linux.md) | Free |

## Smart home

Every device in this section belongs on a separate network. See [home network, smart devices, and updates](home-network.md) and [physical security](physical-security.md).

| Tool | What it is | Why it is here | Free option |
| --- | --- | --- | --- |
| [Home Assistant](https://www.home-assistant.io/) | Open-source smart home hub that runs in your home | Local control. Devices keep working without the internet or the maker's cloud, and you can see what each device is doing | The software is free. It needs a small computer to run on |
| [Aqara](https://www.aqara.com/) | Sensors, locks, cameras, and hubs | Door, motion, and leak sensors that work with local hubs and the Matter standard | No |
| [ecobee](https://www.ecobee.com/) | Smart thermostats and sensors | Alerts when the house is unusually hot or cold while you are away | No |

To try many of these for free, see [learning labs](learning-labs.md).

## What this list is not

- **Not an endorsement by anyone but the author.** No vendor asked to be listed.
- **Not a claim that these are the best.** Good alternatives exist for every row.
- **Not a promise of safety.** No product stops a phone call. The habits in this guide do the real work.

I do not get paid for this guide or for anything on this list. If you would like to support the author, see [support this project](../README.md#support-this-project).

Back to the [README](../README.md).
