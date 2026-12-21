# Security baselines: the catalog, and finding your balance point

![Published hardening standards, and how to use them without breaking everything.](../assets/headers/docs-security-baselines.svg)

A security baseline is a published list of recommended settings. [Device hardening](device-hardening.md#what-a-security-baseline-is) has the short version for homes. This page is the full catalog for helpers, small businesses, and anyone studying for a security career, plus the part no catalog teaches: deciding how far to go.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026. Baselines are revised often, so check the linked pages for the current version.

## The catalog

### Cloud and Microsoft 365

| Baseline | What it is | Cost |
| --- | --- | --- |
| [Microsoft Purview Data Protection Baseline](https://learn.microsoft.com/purview/compliance-manager-assessments#data-protection-baseline-default-assessment) | The default assessment in Compliance Manager, drawn mainly from NIST CSF and ISO. Microsoft says the score "shouldn't be interpreted as a guarantee" of compliance. [FAQ](https://learn.microsoft.com/purview/compliance-manager-faq) | "included at all subscription levels" |
| [CISA SCuBA baselines](https://www.cisa.gov/resources-tools/services/secure-cloud-business-applications-scuba-project) | CISA's secure settings for Microsoft 365 (Entra ID, Exchange Online, and more) and Google Workspace, with free checking tools: [ScubaGear](https://github.com/cisagov/ScubaGear) for Microsoft 365 and [ScubaGoggles](https://github.com/cisagov/ScubaGoggles) for Google Workspace | Free |
| [Microsoft Secure Score](https://learn.microsoft.com/defender-xdr/microsoft-secure-score) | A running score of your Microsoft 365 settings with recommended actions. It "isn't an absolute measurement" of how likely a breach is | Included with eligible licenses |

### Windows

| Baseline | What it is | Cost |
| --- | --- | --- |
| [Microsoft security baselines](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) and the [Security Compliance Toolkit](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10) | Microsoft's recommended settings for Windows, Windows Server, Microsoft 365 apps, and Edge, with tools to "download, analyze, test, edit, and store" them | Free |
| [Intune security baselines](https://learn.microsoft.com/intune/device-security/security-baselines/overview) | The same idea, deployed from Intune. Microsoft warns "the default settings in the security baselines are the most restrictive" | Needs Intune Plan 1 |

### Apple

| Baseline | What it is | Cost |
| --- | --- | --- |
| [macOS Security Compliance Project](https://github.com/usnistgov/macos_security) | An open project from federal security staff at NIST, NASA, DISA, and Los Alamos that generates Mac settings profiles and checking scripts | Free |
| [Apple Platform Security](https://support.apple.com/guide/security/welcome/web) | Apple's explanation of how its security works. Background reading, not a checklist | Free |
| [Apple Platform Deployment](https://support.apple.com/guide/deployment/welcome/web) | How to deploy and manage Apple devices in an organization | Free |

### Linux

| Baseline | What it is | Cost |
| --- | --- | --- |
| [SCAP Security Guide and OpenSCAP](https://www.open-scap.org/security-policies/scap-security-guide/) | Machine-checkable rules with fix scripts, including STIG and CIS-based profiles | Free, open source |
| [Red Hat STIG support](https://access.redhat.com/compliance/disa-stig) | STIG profiles for Red Hat Enterprise Linux. Red Hat notes that running the profile is not full compliance, and "you always need to review the results" | With a Red Hat subscription |
| [Ubuntu Security Guide](https://documentation.ubuntu.com/security/docs/compliance/usg/) | CIS and DISA STIG profiles for Ubuntu, with tailoring | Needs Ubuntu Pro |

### Cross-platform and government

| Baseline | What it is | Cost |
| --- | --- | --- |
| [DISA STIGs](https://public.cyber.mil/stigs/) | Security Technical Implementation Guides: the US Department of Defense's product-by-product settings. Strict, written for defense systems | Free to download |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Settings for almost every system, cloud service, and browser. Level 1 "is designed to not have an extensive performance impact". Level 2 "can have an adverse effect" if applied without care. [FAQ](https://www.cisecurity.org/cis-benchmarks/cis-benchmarks-faq) | Free as PDFs |
| [CIS Controls, Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) | 56 safeguards that CIS defines as "essential cyber hygiene" for small and medium organizations | Free |
| [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) | Not settings but a framework for managing cybersecurity risk: govern, identify, protect, detect, respond, recover | Free |
| [NIST SP 800-53](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) and [800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) | The US federal catalog of controls, with low, moderate, and high baselines and "tailoring guidance" | Free |
| [NIST SP 800-171](https://csrc.nist.gov/pubs/sp/800/171/r3/final) | Requirements for protecting Controlled Unclassified Information, common for US defense contractors | Free |
| [NIST National Checklist Program](https://csrc.nist.gov/projects/national-checklist-program) | A public library of configuration checklists | Free |
| [UK Cyber Essentials](https://www.ncsc.gov.uk/cyberessentials/overview) | Five technical controls, the "minimum standard of cyber security recommended by the Government" in the UK | Certification is paid |
| [Australian Essential Eight](https://www.cyber.gov.au/business-government/asds-cyber-security-frameworks/essential-eight) | Eight mitigation strategies with maturity levels zero to three | Free |

### Networks

| Guidance | What it is | Cost |
| --- | --- | --- |
| [NSA Network Infrastructure Security Guide](https://media.defense.gov/2022/Mar/01/2002947139/-1/-1/0/CTR_NSA_NETWORK_INFRASTRUCTURE_SECURITY_GUIDANCE_20220301.PDF) | Best practices for routers, switches, and firewalls in organizations. [CISA summary](https://www.cisa.gov/news-events/alerts/2022/03/03/nsa-releases-network-infrastructure-security-guidance) | Free |
| [NSA Best Practices for Securing Your Home Network](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICS_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | The home version | Free |
| [CISA Cross-Sector Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) | A short list of the most important practices, "prioritizing investment in a limited number of essential actions" | Free |

See also [home network](home-network.md) and [zero trust networking](zero-trust.md).

## Nobody runs all of it

**The author's view:** most enterprise organizations do not have every control from these baselines in place. They find a balance point that fits their users' experience and their risk profile. Getting that balance right is an art, and it is the part of security work that takes judgment.

The publishers say much the same:

- Microsoft builds its Windows baselines so they do not cause "operational issues that are worse than the risks they mitigate". [Microsoft](https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines).
- Microsoft Secure Score: "security should be balanced with usability, and not every recommendation can work" for every organization, and you can mark a recommendation as risk accepted. [Microsoft](https://learn.microsoft.com/defender-xdr/microsoft-secure-score).
- NIST: "Understanding cybersecurity risk tolerance will help your organization prioritize cybersecurity activities", and "Your organization may choose to handle risk in different ways." [NIST CSF FAQ](https://www.nist.gov/cyberframework/faqs).
- CIS: "we recommend applying CIS Benchmark guidance in a test environment first". [CIS](https://www.cisecurity.org/cis-benchmarks/cis-benchmarks-faq).

### How to find your balance point

1. **Start with the short lists.** CIS IG1, CISA's performance goals, or Cyber Essentials. They are built to be achievable.
2. **Measure before you change.** Run ScubaGear, Secure Score, or an OpenSCAP scan to see where you stand.
3. **Fix the high-value, low-pain items first:** sign-in protection, updates, admin rights, backups. See [protection charts](protection-charts.md).
4. **Test each stricter setting on one device or a pilot group.** Microsoft's own advice is to "test the security baseline on a pilot group". [Microsoft](https://learn.microsoft.com/windows-365/enterprise/deploy-security-baselines).
5. **For each setting you skip, write down why and who decided.** An accepted risk is a decision. A forgotten one is a hole.
6. **Revisit yearly,** or when your risk changes: a new employee, a new kind of data, an incident.

## A warning about using AI for this

**The author's view:** AI assistants are poor judges of the balance point. Ask one to lock a system down, and it will often produce something so strict nobody can work. Ask it to open things up, and it will often do so without warning you that you have made a serious mistake.

The research points the same way:

- In a Stanford study, people using an AI coding assistant wrote less secure code and "were more likely to believe they wrote secure code". [Perry and others, 2023](https://arxiv.org/abs/2211.03622).
- OWASP lists the risk that a model "suggests insecure or non-existent code libraries", and warns of "Overreliance" when people "place excessive trust in LLM-generated content". [OWASP](https://genai.owasp.org/llmrisk/llm092025-misinformation/).
- Researchers found that "sycophancy is a general behavior of state-of-the-art AI assistants": they tend to tell you what you want to hear. [Sharma and others](https://arxiv.org/abs/2310.13548). In 2025 OpenAI rolled back an update that made its model "overly flattering or agreeable". [OpenAI](https://openai.com/index/sycophancy-in-gpt-4o/).

Use AI to explain a setting, compare two baselines, or draft a change plan. Then check every change against the baseline's own documentation, test it on one device, and ask the AI directly what could break and what risk you are accepting. See [AI safety](ai-safety.md).

## Learn more

- [Device hardening](device-hardening.md) for the home and small business version
- [Tier 3: small business](tier-3-small-business.md) and [Tier 4: enterprise](tier-4-enterprise.md)
- [Careers](careers.md), if you want to do this for a living

See also: [sensitive data storage](sensitive-data-storage.md), [disaster recovery](disaster-recovery.md), and [zero trust networking](zero-trust.md).

Back to the [README](../README.md).
