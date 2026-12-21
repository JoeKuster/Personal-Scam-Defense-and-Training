# Getting started in cybersecurity

![Blue team and red team paths, training worth the time, and a certificate tier list.](../assets/headers/docs-careers.svg)

Checked December 2026.

This page is for people who want to learn security as a skill or a job. To protect a household you do not need it. Go to [Start here](start-here.md).

If helping your family stay safe made you curious about doing this for a living, this page is a starting map: the two main sides of the field, what to learn first, which training is worth paying for, and which certificates employers ask for.

**Checked on 20 December 2026.** Prices, exam versions, and names change several times a year. Confirm on the provider's own site before you pay for anything.

**An honest note on "hiring data."** Good public numbers exist for only a handful of certificates. This page shows those numbers, says where they come from, and marks everything else as judgment. Treat the tier list as a reasoned opinion with some data under it, not as a measurement.

Not sure what a word means? See the [glossary](glossary.md).

## Blue team and red team

| | Blue team (defense) | Red team (offense) |
| --- | --- | --- |
| The job | Watch for attacks, investigate alerts, respond to incidents, harden systems | Attack systems **with written permission** to find weaknesses before criminals do |
| Entry roles | Security operations center (SOC) analyst, IT support with security duties, junior incident responder, vulnerability analyst | Junior penetration tester, application security tester. Rarely a first job |
| Later roles | Incident responder, threat hunter, detection engineer, security engineer, cloud security, security architect | Penetration tester, red team operator, exploit developer |
| Size of the job market | Large. Most security jobs are defensive | Small. A few percent of the field |
| What it takes | Networking, operating systems, logs, patience, clear writing | All of the blue-team basics, plus programming and deep technical curiosity |

Two more sides worth knowing:

- **Governance, risk, and compliance (GRC):** policy, audits, and risk. Less technical, well paid at senior levels, and a common route for people coming from law, finance, or audit.
- **Purple team:** attackers and defenders working together. Not a starting role.

**Most people who end up on the red team started on the blue team or in general IT.** Knowing how systems are built and defended is what makes someone useful at breaking them.

### The one rule for red-team learning

Only test systems you own, or systems you have **written permission** to test. Scanning or breaking into anything else is a crime in most countries, including under the US Computer Fraud and Abuse Act and the UK Computer Misuse Act, even if you meant no harm. Use the practice labs below. They exist so you can learn legally.

## The entry-level reality

Read this before spending money.

- **The pay is good once you are in.** The US Bureau of Labor Statistics lists information security analysts at a median of about $129,000 a year, with fast projected growth. See the [BLS outlook](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm).
- **Getting the first job is hard.** "Millions of unfilled jobs" headlines describe demand for experienced people. In the 2026 ISC2 workforce study, 25 percent of respondents reported layoffs and 38 percent reported hiring freezes, and budget was cited slightly ahead of talent as the cause of shortages. ISC2 no longer publishes a single "workforce gap" number. See the [ISC2 2026 study](https://www.isc2.org/insights/2026/12/2026-isc2-cybersecurity-workforce-study).
- **Entry-level postings are a small share.** Independent analyses put them at roughly 6 to 14 percent of security job adverts.
- **AI is changing the first rung.** In the same ISC2 study, 69 percent said entry-level roles now need more advanced skills. About half (51 percent) said AI is removing on-the-job learning opportunities for newcomers, and the same share said AI has created entry-level opportunities that did not exist before.
- **Security is often a second job in IT, not a first.** Help desk, system administration, and networking roles are the usual feeders. They pay less at the start and teach what security work rests on.
- **Certificates open doors. They do not get you through them.** In one April 2026 sample of about 2,700 US security job adverts, three in four named no certificate at all, and about 7 percent strictly required one. See [the analysis](https://programs.com/resources/cybersecurity-certification-demand). Hiring managers increasingly use hands-on skills tests.

None of this means "do not try." It means: learn cheaply, build proof you can show, and be wary of anyone selling a shortcut.

## A first 90 days, for free

1. **Learn how computers talk.** Networking basics: addresses, DNS, ports, HTTP. [Professor Messer's free Network+ videos](https://www.professormesser.com/) or [Cisco Networking Academy](https://www.netacad.com/).
2. **Get comfortable in Linux and the command line.** [OverTheWire: Bandit](https://overthewire.org/wargames/) teaches it as a game.
3. **Learn one scripting language.** Python is the usual choice.
4. **Try both sides** on a guided platform: [TryHackMe](https://tryhackme.com/) has free beginner paths for defense and offense.
5. **Do one capture-the-flag event (a contest of security puzzles).** [picoCTF](https://picoctf.org/) is free and built for beginners.
6. **Map the roles.** The [NICCS Cyber Career Pathways Tool](https://niccs.cisa.gov/tools/cyber-career-pathways-tool) shows real job roles and what each needs.
7. **Write up what you learn.** A short public write-up of each lab is the start of a portfolio.
8. **Meet people.** Local [BSides](https://bsides.org/) conferences are cheap and welcoming. [WiCyS](https://www.wicys.org/) supports women in the field.

To practice on your own equipment, see [learning labs and a home lab](learning-labs.md).

After 90 days you will know which side you enjoy, and you will have spent nothing.

## Free training worth your time

| Resource | Best for | Notes |
| --- | --- | --- |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Web application attacks and defenses | Free, and widely respected. The best free red-team resource |
| [picoCTF](https://picoctf.org/) | First challenges | Free, from Carnegie Mellon |
| [OverTheWire](https://overthewire.org/wargames/) | Linux and command line | Free, supported by donations |
| [Professor Messer](https://www.professormesser.com/) | A+, Network+, and Security+ study | Videos are free. Notes and practice exams are paid |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | Microsoft security tools and exam preparation | Free |
| [CISA Learning](https://niccs.cisa.gov/training/cisa-learning) | Broad catalog from the US government | Free |
| [Cisco Networking Academy](https://www.netacad.com/) | Networking and introductory security | Many free courses |
| [TryHackMe](https://tryhackme.com/) free tier | Guided labs for beginners | Free tier, with a paid upgrade |
| The reports in [public threat reports](threat-reports.md) | Understanding what attackers really do | Free, and good interview preparation |

Two free offers that have ended, in case you see old advice: SANS Cyber Aces was retired in 2023, and the ISC2 free CC exam offer closed to new enrollment in May 2026.

## Paid training: what is worth considering

| Option | Rough cost | Worth it when |
| --- | --- | --- |
| [TryHackMe](https://tryhackme.com/) premium | Low monthly fee | You have used up the free tier and are still going. Good value |
| [Hack The Box Academy](https://academy.hackthebox.com/) | Low monthly fee, more for annual plans with exam vouchers | You want deeper, harder labs on either side |
| TCM Security Academy | About $30 a month | Practical penetration testing basics at a low price |
| [Antisyphon pay-what-you-can](https://www.antisyphontraining.com/pay-what-you-can/) | You choose | Live classes from working practitioners. Excellent value |
| Blue-team lab platforms (Blue Team Labs Online, CyberDefenders, and others) | Varies | Hands-on investigation practice for SOC roles |
| [OffSec](https://www.offsec.com/pricing/) courses | About $1,750 for a course and one exam attempt, more for a yearly plan | You are committed to penetration testing and ready for a hard exam |
| SANS courses | Several thousand dollars each | **Your employer pays.** Otherwise look at the [SANS Work Study program](https://www.sans.org/work-study-program/), which cuts the cost to about $2,500 |
| A degree (community college, an online university, or a program at a school designated a Center of Academic Excellence) | Varies widely | You need a degree for the employers you want, such as government. Some online degrees include several certificate vouchers in tuition |
| US CyberCorps Scholarship for Service | Free tuition in return for government service | You are a US student willing to work in government afterward. Funding has been uncertain, so check the current status |
| Bootcamps | Often $10,000 to $20,000 | Rarely. See the caution below |

**A caution on bootcamps.** Some are good. Many charge university-level prices for material available free or for a few hundred dollars, and some carry a university's name while being run by an outside company. In October 2026, reporting documented a university-branded bootcamp that left students in debt, where at least one partner university had never collected job placement data. See the [Hechinger Report](https://hechingerreport.org/a-university-branded-boot-camp-promised-tech-jobs-it-delivered-only-debt/). Before paying, ask for audited job placement figures, who actually teaches, and what you would hold at the end. A "job guarantee" is a sales line.

## Certificates: what the data says

![Bar chart of US job adverts naming each certificate: CISSP about 82,000, Security+ about 70,000, CISA about 52,000, CISM about 44,000, GIAC about 41,000](../assets/chart-cert-demand.svg)

The best public source is [CyberSeek](https://www.cyberseek.org/heatmap.html), which counts US job adverts that name each certificate. The latest figures available (May 2024 to April 2025, as reported by secondary sources) are:

| Certificate | US job adverts naming it | Who it is for |
| --- | --- | --- |
| CISSP | About 82,000 | Experienced staff. Needs five years of work experience |
| CompTIA Security+ | About 70,000 | Beginners. No prerequisite |
| CISA | About 52,000 | Auditors |
| CISM | About 44,000 | Security managers |
| GIAC (all GIAC certificates together) | About 41,000 | Technical specialists |

For every other certificate on this page, no reliable public count was found. A second, smaller sample (about 2,700 adverts in April 2026) suggests this order among the rest: CEH, CCSP, GCIH, CRISC, OSCP, GCIA, each named in roughly 2 to 4 percent of adverts.

One more piece of hard evidence: the US Department of Defense publishes a list (known as DoD 8140) of certificates that qualify people for its cyber work roles. Being on that list matters a great deal for US government and contractor jobs. Security+ qualifies for more roles than almost any other entry certificate.

## The tier list (opinion, with some data)

Ranked by one question: **how much does this help you get hired, for what it costs?** It is not a ranking of how much you will learn.

The "basis" column says how much weight to give each placement. **Data** means advert counts support it. **List** means it is on the DoD list but has no advert count. **Judgment** means it reflects practitioner reputation and this guide's opinion.

| Tier | Certificate | Side | About | Basis |
| --- | --- | --- | --- | --- |
| **S** | CompTIA Security+ | Both | The standard first certificate. About $440. No prerequisite. Qualifies for many DoD roles | Data |
| **S** | CISSP | Both, management | The most requested security certificate. About $750 and five years of experience, so it is a mid-career goal, not a starter | Data |
| **A** | CISM | GRC, management | The management counterpart. Needs experience | Data |
| **A** | CISA | Audit | The audit standard. Needs experience | Data |
| **A** | GIAC certificates (GSEC, GCIH, GCIA, GCFA, GPEN) | Both | Strong and respected. About $1,000 for the exam alone, and far more with the course. A tier when an employer pays. C tier out of your own pocket | Data for GIAC as a group |
| **A** | OSCP | Red | The hands-on exam most penetration testing jobs look for. About $1,750 and hard. Few adverts name it because few jobs are offensive | Judgment, with a small data point |
| **B** | CompTIA CySA+ | Blue | A sensible second step for SOC work. On the DoD list | List |
| **B** | CCSP | Cloud | Requested for cloud security roles. Needs experience | Small data point |
| **B** | Microsoft SC-200 | Blue | Valuable where the employer runs Microsoft security tools, which many do. Low cost, free yearly renewal | Judgment |
| **B** | A cloud provider's security certificate (AWS, Microsoft, Google) | Both | Worth it for the cloud your target employers use | Judgment |
| **B** | Cisco CCNA, CompTIA Network+ | Foundation | Networking is the base of everything. On the DoD list | List |
| **B** | CEH | Red, by name | Real demand from HR filters and government lists. Practitioners widely criticize its multiple-choice format, and it costs about $1,000 or more. Get it if a job you want requires it | Small data point, plus judgment |
| **B** | CompTIA PenTest+ | Red | A cheaper offensive certificate that is on the DoD list | List |
| **B** | Practical lab certificates: PNPT, Hack The Box CPTS and CDSA, BTL1 | Both | Good hands-on exams at fair prices. They prove skill. Many HR filters do not know them yet | Judgment |
| **C** | CompTIA A+ | IT support | Useful for a first help desk job. Not a security certificate | List |
| **C** | ISC2 CC, Google Cybersecurity Certificate, Microsoft SC-900 | Entry | Fine introductions. Low weight with employers on their own | Judgment |
| **C** | eJPT, PJPT | Red, entry | Good confidence builders. Little weight in hiring | Judgment |
| **C** | SSCP, Splunk Core Certified User | Blue | Niche. Useful in specific workplaces | Judgment |
| **D** | A fourth and fifth entry-level certificate | Any | After Security+ and one more, extra entry certificates add little. Build projects | Judgment |
| **D** | A vendor's product certificate for a tool no employer near you uses | Any | Check job adverts first | Judgment |
| **F** | A "certificate of completion" from an expensive course, presented as a credential | Any | It certifies attendance. Employers know the difference | Judgment |
| **F** | Certificates from bodies no employer has heard of, and "master hacker" bundles | Any | Search job adverts for the name. If nothing comes up, it is worth nothing | Judgment |
| **F** | Exam "dumps" (leaked questions) | Any | Cheating. It gets certificates revoked, and it shows in the interview | Judgment |

Things that shift a placement:

- **Aiming at US government or defense work?** Anything on the DoD list moves up a tier.
- **Paying yourself?** Expensive certificates move down a tier. Cheap ones with real labs move up.
- **Outside the United States?** All of this data is from US adverts. Check adverts in your own country.

Recent changes that old advice gets wrong: Microsoft retired its AZ-500 exam on 31 August 2026, with SC-500 as the replacement. CompTIA released a new Security+ version (SY0-801) in November 2026, with the older SY0-701 available until mid-2027, and raised prices in June 2026. Always check which exam version is current before buying study material.

## A sensible path for each side

**Blue team**

1. Free basics from the 90-day plan above.
2. Security+ (S tier, and it clears many HR filters).
3. An IT or SOC role, even a junior one. Experience now counts for more than a third certificate.
4. Hands-on practice on a blue-team lab platform. Learn to read logs and to use one detection tool well.
5. Then choose by workplace: CySA+, SC-200, or a cloud security certificate. Ask the employer to pay for GIAC.
6. CISSP when you have the years.

**Red team**

1. The same basics, and take them further: networking, Linux, Windows, and scripting.
2. PortSwigger's Web Security Academy, start to finish. It is free.
3. Lab platforms, with write-ups you publish.
4. Security+ if you need the HR filter, then a practical certificate (PNPT or CPTS) on the way to OSCP.
5. Expect to work in IT or defense first. Bug bounty programs let you practice legally on real targets, with the owner's published permission.

**Either side:** a small home lab, a public record of what you have built or solved, and the ability to explain a finding in plain words to someone who is not technical. That last skill is rare and valued.

## Scams aimed at people starting out

People changing careers are targeted like everyone else, and they are also sold to.

- **Fake job offers** that arrive by text or chat, skip the interview, or ask you to buy equipment or pay for "training" or a background check. See the [buying, selling, and jobs pack](scenarios.md#buying-selling-and-jobs-pack).
- **"Guaranteed job" courses.** No trainer controls who gets hired.
- **Income promises** such as "six figures in six months with no experience." A few people manage it. It is not a plan.
- **Unpaid "internships" that charge a fee,** and paid "mentorships" from people with no verifiable work history.
- **Fear-based selling.** The training market uses the same pressure tactics as the product market: countdown timers, "last seats," and inflated job-shortage figures. See [selling fear, and the feeling of security](myths.md#selling-fear-and-the-feeling-of-security).

The test from the rest of this guide applies here too: slow down, check through a source that is not selling to you, and ask how you would know it worked.

## What this page could not verify

- Advert counts for most certificates. Only the five in the data table have solid public numbers, and those are from 2024 to 2025.
- The DoD list was read through secondary sources, because the official site blocked automated access.
- Several prices came from resellers or older pages. All prices here are approximate.
- No reliable public salary data was found for first-year SOC analysts or junior penetration testers specifically.

## Use AI to plan your path

```text
I want to start a career in cybersecurity. Ask me six questions, one at a time, about my background, my budget, how many hours a week I have, whether I prefer defending or attacking, and where I live.
Then give me a 90-day plan that uses free resources first.
Recommend at most one certificate, and tell me which job adverts in my area ask for it. If you cannot check job adverts, say so and tell me how to check myself.
Be honest about how hard the entry-level job market is. Do not promise an outcome.
```

See also: [using AI tools safely](ai-safety.md) and [software I like](software-i-like.md).

Back to the [README](../README.md).
