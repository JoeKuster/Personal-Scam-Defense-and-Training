# Changelog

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
  - The passphrase can only say no, never yes. It is for family and the helper only, changes only face to face, and never replaces the call back.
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
