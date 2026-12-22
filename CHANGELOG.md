# Changelog

## Version 2.7, December 2026

- Added [the recovery toolkit](docs/recovery-toolkit.md): a step-by-step Microsoft Defender Offline scan, second-opinion scanners (with retired tools to avoid), Sysinternals Autoruns and Process Explorer, Safe Mode, the Windows Recovery Environment, SFC, DISM, and chkdsk, rescue USB drives, and getting started with Hiren's BootCD PE.
- Removed Kaspersky tools from the recovery toolkit. The guide does not recommend Kaspersky software.
- Added [recovery prompts](prompts/recovery-prompts.md) for guiding someone through recovering an infected or broken computer.
- Added KopiaUI to [backups](docs/backups.md#a-free-tool-for-versioned-encrypted-backups-kopiaui), with getting-started steps and its ransomware protection limits.
- Added backup, recovery, and second-opinion scanner sections to [software I like](docs/software-i-like.md), and more free scanners (urlscan.io, URLhaus, PhishTool, online sandboxes, MetaDefender Cloud, Sucuri SiteCheck, Microsoft file submission) to [free tools](docs/free-tools.md#check-a-suspicious-link-file-or-message).

## Version 2.6, December 2026

- Added [spotting and triaging phishing](docs/phishing-triage.md): a step-by-step check of the sender, links, QR codes, attachments and risky file types, and spoofing clues in headers, a worked example, eight practice questions, and a business triage process. It opens with the warning that AI makes phishing harder to spot by eye.
- Added [social engineering: every channel](docs/social-engineering.md): smishing, vishing, voicemail callback phishing, AI voice impersonation, QR codes, fake help desks, tech support scams, help desk impersonation, fake LinkedIn profiles, job scams, trusted-user phishing, deepfakes, and USB baiting.
- Added [opening suspicious links and files safely](docs/safe-detonation.md): Windows Sandbox with an offline configuration file, virtual machine checkpoints, and online scanners with their privacy limits.
- Added [an AI firewall for messages](docs/ai-firewall.md): AI as a second opinion, a reputation score scale, prompt injection risks, and guardrail tools (NeMo Guardrails, Cisco Foundation-sec-8B and AI Defense, Llama Guard, Prompt Shields, LLM Guard, Guardrails AI, Model Armor). Added [triage prompts](prompts/triage-prompts.md).
- Added [finding when the attacker landed](docs/incident-timeline.md): where the clues are, a worked example, offline scanning, and choosing a clean backup.
- Added [getting full value from Intune and Defender](docs/intune-defender-value.md): license comparison, prevention features, remote isolation and live response, remote rebuilds, and recovery with and without preparation.
- Added [phishing tells slides](training/slides/phishing-tells.md), a short Marp deck.

## Version 2.5, December 2026

- Added [cleaning up after malware](docs/malware-recovery.md): how to tell whether the antivirus caught it, the device is cleanable, or it is time to factory reset; cleaning a Windows PC; factory reset steps for Windows, Mac, iPhone, Android, Chromebook, and smart devices; and what a reset does not remove (synced and policy-installed extensions, infected backups, account persistence, firmware and boot rootkits).
- Added [recovering an account after phishing](docs/account-compromise-recovery.md): rolling passwords, ending sessions, removing connected apps, forwarding, delegates, and malicious inbox rules, reading sign-in and audit logs at Google, Microsoft, Apple, Meta, Microsoft 365, and Google Workspace, a read-only Microsoft 365 hunting checklist, and blocking attackers.
- Linked both pages from the recovery runbooks, the scam first-aid page, beyond the password, and the business incident response playbook.

## Version 2.4, December 2026

Changes from an AI-assisted committee review (family, practitioner, small business, and editor perspectives). No independent human audit.

- Corrections: Windows Pro or higher is now stated as a requirement for Tier 2 and Tier 3 (Home cannot onboard to Defender for Endpoint or have BitLocker managed); Australia's spam reporting differs from 7726; Edge now syncs passkeys between Windows PCs; the "gets nowhere" claim on device hardening now notes token theft; Microsoft's SMS sign-in code retirement is dated; the Tier 3 backup wording now matches the backups page.
- One name for the family secret: "family passcode", with one storage rule everywhere. Glossary entries updated.
- Citation pass: sources added for AI safety, current tactics, travel, TVs, passkeys, methodology, myths, deepfakes, and reporting. The wire recall window now cites FinCEN's 72 hours. Claims without a source were dropped or labeled as this guide's judgment.
- Added [beyond the password](docs/beyond-the-password.md): consent phishing, device code phishing, fake sign-in pages, prompt bombing, infostealers, browser extensions, SIM swaps, callback scams, and AI coding supply chain risks.
- Added runbook 3 for information-stealing malware to [disaster recovery](docs/disaster-recovery.md).
- Added USB data blockers to [travel](docs/travel-and-borders.md#usb-data-blockers), with sources for every row of the travel scam table.
- Scenario packs: a caregiver and older relative pack, a quick list of the scams families hit most (Medicare, payment apps, tolls, charity, lottery, jury duty, utilities, immigration), a stalkerware and trackers pack, and game currency and grooming items for children and teens.
- Start here: the first 15 minutes are now three steps; the first weekend is split into must do and nice to have; help in other languages and for different needs.
- Small business: new playbooks for [incident response](playbooks/business-incident-response.md), [joiners and leavers](playbooks/joiner-leaver.md), and a [30/60/90-day rollout](playbooks/small-business-rollout.md); Tier 3 adds low-cost hardening and compliance and insurance pointers; the payments pack adds forwarding rule alerts and a vendor change log; costs add business password managers, Microsoft 365 Backup, and the Windows Pro upgrade.
- Microsoft tenant example: turn off or limit user consent to apps, and set outbound forwarding to Off explicitly.
- Playbooks: a pass or reschedule table for the dry run, a Windows note on the app allow-list, a RustDesk key backup note, a small business remote support note, and yearly emergency access account checks.
- Readability: text descriptions for every diagram, a "five to remember" list on myths, a short version on the family verification pack, a family stopping point on tabletop exercises, and A to Z sections in the glossary.
- Every page now carries a "Checked" date.
- The link check workflow now also checks page anchors and fails on non-ASCII characters. It also runs weekly (Mondays 16:00 UTC) and emails only on failure; the automation record is at the top of the workflow file. Hosts that block automated checkers are listed in `.lycheeignore` and need a manual check before each release.

## Version 2.3, December 2026

- Added a support note to the README. The author's Amazon author page is the only commercial link in this guide.
- Integration pass: backups, router hardening, passkeys, device hardening, and credit freezes are now linked from the tiers, the protection matrix and charts, costs, scenario packs, the recovery page, the curriculum, the playbooks, and the prompts.
- Fact-check pass on the home network, backups, credit freeze, device hardening, learning labs, careers, and current tactics pages. Corrected OneDrive restore, BitLocker on Windows Home, Windows 11 virtual machine needs, the Cyber Trust Mark status, the ISC2 figure on AI and entry-level work, and several renamed products and links.
- Safety pass: softened two absolutes that were false as written, added lockout warnings before encryption and account changes, limits on what a helper holds, and a watermark inside every example scam image.
- README: paths grouped into three short tables, and the full page list collapsed into six groups.
- Graphics restyled to one palette (violet and sky-blue on near-black), with three new diagrams: the five tiers, 3-2-1 backups, and how Conditional Access decides.
- Added 22 glossary terms, and a glossary pointer on the newer pages.
- Review notes in this changelog now say plainly that review was AI-assisted, with no independent human audit.
- Tier 1 now includes router hardening, one unplugged backup copy, and a passkey on the main email account, in its controls, steps, and exit check. Its time and cost are updated to match.
- All graphics redrawn narrower with larger text so they can be read on a phone. The bar charts and the cost and impact chart are now images in the same style.
- Page header strips now show a one-line purpose in place of the repeated title.
- The guide now says "two rules and five habits" everywhere.
- Issue templates and the code of conduct warn against posting personal details, and state that nobody from this project will contact anyone privately.
- Added [tabletop exercises](docs/tabletop-exercises.md): a six-step framework, a coordinator prompt, ten scenarios each for yourself, family, small business, and enterprise, sample conversations, a plan template, an after-action review, and how to build a practice agent.
- Added Keeper, AdGuard, and KnowBe4 to [software I like](docs/software-i-like.md).
- Added [smart TVs and streaming devices](docs/smart-tvs-and-streaming.md): the risks of untrusted devices on a home network, what TVs collect, a tier list of ways to watch, tracking settings, and why these devices need their own network.
- Added a winget introduction for helpers to the home network page.
- Added [systems management](docs/systems-management.md): Ansible and Azure Arc for configuration changes, Arc's free features and paid services with cost cautions, security cautions for the Arc agent, a comparison table, getting-started links, and use for supported family members.
- Added [sensitive data storage](docs/sensitive-data-storage.md): a scoring matrix from cloud storage to Purview labels and key vaults, what each option does not protect against, retention and storage advice for tax, financial, and medical records, and a layered recipe.
- Added [disaster recovery](docs/disaster-recovery.md): building a plan, offline and immutable backups, restore testing, a phished email account runbook built from Microsoft's response steps, and a failed-restore runbook.
- Added [security baselines](docs/security-baselines.md): a catalog of cloud, Windows, Apple, Linux, government, and network baselines, finding a balance point, and cautions on using AI for hardening decisions.
- Linked the new pages from backups, device hardening, if you were scammed, the README, and the glossary.
- Added [end-of-life software and devices](docs/end-of-life.md): support dates, options from extended updates to Linux, isolation, and air gapping, plus cautions on jailbreaking and rooting phones.
- Added [zero trust networking](docs/zero-trust.md): the NIST and CISA ideas in plain words, and a step-by-step start on Cloudflare's free plan.
- Added [encryption, keys, and your own PKI](docs/encryption-and-pki.md): end-to-end encryption and recovery key management, free private certificate authorities, signing AI-written code instead of disabling protections, and Microsoft Cloud PKI scenarios and limits.
- Added [a trusted communication plan](docs/trusted-communication.md): why no channel proves who is calling, a six-part plan, passcodes and how to share them, the playback trick, and open source intelligence to avoid as trust markers.
- Sourced or removed unsupported claims on the smart TV and security versus privacy pages: maker menu paths now cite the makers, the Vizio filing replaces an unsourced pricing claim, and Kape ownership cites news coverage.
- Added [security versus privacy](docs/security-vs-privacy.md): how the two differ and conflict, the limits of anonymous browsing, VPN claims and ownership, secure DNS, internet provider opt-outs, data brokers, privacy laws by region, and how to ask for a privacy law.
- Added a statement that this is a personal project and does not represent any organization the author works for or is associated with.
- Added [software I like](docs/software-i-like.md), the author's own toolkit as one example.
- Added [home network, smart devices, and updates](docs/home-network.md): separate networks, end-of-life devices, update routines, and zero trust links.
- Added [physical security and smart home tools](docs/physical-security.md).
- Added [credit freezes, and the limits of monitoring](docs/credit-freeze.md).
- Added router updates and a free hardening checklist to the home network page and the free tools list.
- Added [backups](docs/backups.md): 3-2-1, offline copies, cloud account problems, and what to do if ransomware hits.
- Added [learning labs](docs/learning-labs.md): free practice accounts, virtual machines, Hyper-V basics, and a staged home lab.
- Added [hardening devices, with and without a management tool](docs/device-hardening.md): security baselines, manual hardening, configuration drift, and Conditional Access.
- Added a visual style: page banners, charts, and labeled example images of common scams, in the assets folder.

## Version 2.2, December 2026

- Added [passkeys and phishing-resistant sign-in](docs/passkeys.md): password managers, hardware keys, Windows Hello, and Mac single sign-on.
- Added [international travel and border crossings](docs/travel-and-borders.md).
- Added [myths and marketing tricks](docs/myths.md), including fear-based selling by security vendors.
- Added [what attackers are doing now](docs/current-tactics.md), dated 20 December 2026, with sources.
- Added [getting started in cybersecurity](docs/careers.md): blue-team and red-team paths, training, and a certificate tier list.

## Version 2.1, December 2026

- Added [platform guides](docs/platforms/README.md) for Windows, macOS, Linux, Android, and iPhone.
- Added [deepfakes and cloned voices](docs/deepfakes.md), [using AI tools safely](docs/ai-safety.md), [public threat reports](docs/threat-reports.md), and [build your own security advisor](prompts/build-your-own-advisor.md) with prompt injection protection.
- Added the fake CAPTCHA and paste-this-command pack.
- Family verification pack: passphrase handling that leaves no record, fall back to the old number, never trust a new number or email.
- Methodology: no single fix, why everyone is a target, and the locksmith's advice.
- Second AI-assisted review pass, with an adversarial viewpoint. Main changes:
  - The family passcode can only say no, never yes. It is for family and the helper only, changes only face to face, and never replaces the call back.
  - A second person is named on the printed sheet, with rules for what the helper never asks.
  - New guidance for when the call back does not settle it, and for real emergencies.
  - The fake CAPTCHA rule now covers anything a page asks you to do outside the page.
  - Recovery scam wording no longer depends on a fee being asked.
  - The advisor instructions refuse to confirm that a tool or caller is legitimate, and treat reference files as untrusted.
  - Platform guides corrected against current vendor pages, with lockout warnings and a safe order of steps.
  - README states what this project will never do, to make fake copies easier to spot.

## Version 2, December 2026

- Added a beginner path: [Start here](docs/start-here.md), [If you were scammed](docs/if-you-were-scammed.md), [How to report a scam](docs/reporting.md), and a [glossary](docs/glossary.md).
- Added [free tools](docs/free-tools.md), [scenario packs](docs/scenarios.md), and [alternatives](docs/alternatives.md) for Google, Apple, independent, and free options.
- Added the [Microsoft tenant worked example](docs/microsoft-tenant-example.md).
- Added [AI prompts](prompts/README.md) with a context pack.
- Protection matrix: added part 2 (scams that happen in conversation) and a build-your-own method. Rescored four device rows after review: remote-access takeover at Tiers 2 and 3 (3 to 2), lost or stolen device at Tiers 0 and 1 (1 to 2), unsafe networks at Tier 0 (0 to 1). Device totals are now 9, 16, 22, 27, 30.
- Added checks on the helper, an "ending management" procedure, and lockout safeguards before a phone reset.
- Rewrote the one-page guide so it is true at every tier.
- Reviewed in structured AI-assisted passes from several viewpoints (beginner reader, fraud practitioner, platform fact-check, editor, and later an adversary). No independent human expert has audited this guide.

## Version 1, December 2026

- Initial tiers, protection matrix, charts, costs, playbooks, training curriculum, and templates.
