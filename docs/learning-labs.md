# Learning labs: free accounts, trials, and a home lab

![Free practice accounts, virtual machines, and a staged home lab.](../assets/headers/docs-learning-labs.svg)

This page is for people who want to learn security as a skill or a job. To protect a household you do not need it. Go to [Start here](start-here.md).

Reading about security settings only goes so far. The quickest way to understand a tool is to break it somewhere safe. This page lists free and low-cost places to practice, explains virtual machines, and sketches a home lab you can build in stages.

**The one rule:** practice on things you own, or on labs built for practice. Never test on an employer's systems, a family member's accounts, or anyone else's network without written permission. See [the one rule for red-team learning](careers.md#the-one-rule-for-red-team-learning).

**Keep lab and life apart.** Do not put real personal data, real passwords, or your real email into a lab. Use separate lab accounts.

**Checked December 2026.** Free plans and trial terms change often. Confirm on the provider's page.

Not sure what a word means? See the [glossary](glossary.md).

## Practice accounts and free plans

### Microsoft

| What | What you get | Cost and catch |
| --- | --- | --- |
| [Microsoft 365 Developer Program](https://learn.microsoft.com/office/developer-program/microsoft-365-developer-program) | A practice copy of Microsoft 365 for business (called a sandbox tenant) with 25 user licenses and sample data: Entra, Intune, Defender, and Purview to configure freely | Free, **but not open to everyone.** Microsoft currently limits the sandbox to Visual Studio Professional or Enterprise subscribers, certain partner program members, and organizations with Premier or Unified Support. Joining and checking takes a few minutes. Setup requires linking a billing account (the sandbox itself stays free), and a sandbox lasts up to 90 days before it may need to be rebuilt, so do not keep anything in it you cannot recreate |
| Microsoft 365 Business Premium trial | A real tenant with Entra ID P1, Conditional Access, Intune, and Defender for Business. The same plan as this guide's [worked example](microsoft-tenant-example.md) | Free for one month, then paid. Needs a payment card. Set a reminder to cancel |
| [Azure free account](https://azure.microsoft.com/free) | Credit for the first month, plus a set of always-free services. Enough to try Microsoft Sentinel and Defender for Cloud | Needs a payment card. Set a spending alert on day one |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/) | Free courses, some with built-in sandboxes that need no account of your own | Free |
| [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter) | Time-limited copies of Windows Server and Windows 11 Enterprise for lab virtual machines | Free for the evaluation period |
| [Zero Trust Assessment](https://learn.microsoft.com/security/zero-trust/assessment/overview) | A report on what a tenant's settings are missing. Run it against your sandbox, change a setting, and run it again | Free. It only reads settings |

### Other tools in this guide

| What | What you get | Cost and catch |
| --- | --- | --- |
| [Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/) | A free Zero Trust plan for small teams: put a sign-in check in front of a private app, and filter DNS for your devices | Free plan for up to 50 users |
| [Tailscale](https://tailscale.com/pricing) | A private network between your own devices, with access rules you can practice writing | Free personal plan |
| [Bitwarden](https://bitwarden.com/) and [1Password](https://1password.com/) | Password manager practice: vaults, sharing, passkeys, and emergency access | Bitwarden has a free plan. 1Password has a free trial |
| [pfSense](https://www.pfsense.org/download/) | A full firewall you can run as a virtual machine and practice rules on | Community edition is free |
| [Home Assistant](https://www.home-assistant.io/installation/) | A smart home hub. There is an [online demo](https://demo.home-assistant.io/) with nothing to install | Free |
| [Ubuntu](https://ubuntu.com/download) | A free operating system for lab servers and desktops | Free |
| [Wiz](https://www.wiz.io/demo) | A guided demo of a cloud security platform | Demo only. An enterprise product |
| [AWS Free Tier](https://aws.amazon.com/free/) and [Google Cloud free tier](https://cloud.google.com/free) | Cloud practice outside Microsoft | Need a payment card. Set a budget alert first |
| [Okta developer account](https://developer.okta.com/) | An identity service to practice single sign-on and sign-in policies | Free (the Integrator Free Plan) |
| [Ollama](https://ollama.com/) | Run an AI model on your own computer, to learn how assistants behave without sending data anywhere | Free. Needs a reasonably capable computer |

### Hands-on security practice

These are covered in [getting started in cybersecurity](careers.md): TryHackMe, Hack The Box Academy, PortSwigger Web Security Academy, picoCTF, and OverTheWire. All have free tiers or are free outright.

**Cloud trial safety:** a forgotten trial is the most common way a free lab becomes a bill. Use a card with a low limit, set a budget alert, put the cancel date in your calendar, and delete what you built when you finish.

## Virtual machines in plain words

A virtual machine (VM) is a whole pretend computer running in a window on your real one. It has its own operating system, its own disk (a single large file), and its own network connection.

Why that matters for learning:

- **You can break it.** Take a snapshot before an experiment and roll back in seconds afterward.
- **You can run systems you do not own,** such as a Windows Server or a Linux desktop, without buying hardware.
- **You can build a small network** of several machines on one computer.
- **You can keep risky things contained,** on a virtual network with no route to your real one.

A VM is not a perfect cage. Do not run real malware in a home lab, and do not treat a VM as proof that something is safe.

### Hyper-V and the alternatives

| Tool | Runs on | Cost | Notes |
| --- | --- | --- | --- |
| [Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v) | Windows 11 Pro, Enterprise, and Education. Windows Server | Included | Built in. Turn it on under "Turn Windows features on or off." Not available on Windows 11 Home |
| [VirtualBox](https://www.virtualbox.org/) | Windows, Mac (Intel and Apple silicon), Linux | Free | The usual choice on Windows Home |
| VMware Workstation Pro and Fusion Pro | Windows, Linux, Mac | Free for everyone since late 2024 | A polished alternative. The download needs a free Broadcom account |
| [UTM](https://mac.getutm.app/) | Mac, including Apple silicon | Free | The simplest choice on a recent Mac |
| [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) | A spare PC dedicated to the lab | Free | For a lab that stays on. Managed from a browser |

What the computer needs: 16 GB of memory is a workable start, 32 GB is comfortable, a solid-state drive with 200 GB free, and a processor from the last several years. Virtualization may need switching on in the computer's firmware settings.

### Hyper-V basics

1. **Turn on Hyper-V,** then restart.
2. **Create virtual switches** in Hyper-V Manager. This is the most important idea in the lab:
   - **External:** VMs appear on your real home network and reach the internet.
   - **Internal:** VMs can talk to each other and to your computer, and not to the internet.
   - **Private:** VMs can talk only to each other. Use this for anything risky.
3. **Create a VM:** Generation 2, 4 GB of memory, a 64 GB or larger disk, attached to a switch, with the installer file (an ISO) you downloaded. For a Windows 11 VM, also give it 2 virtual processors and turn on Trusted Platform Module under the VM's Security settings before you start it, or setup will refuse to install.
4. **Take a checkpoint** (Hyper-V's word for a snapshot) once it is installed and updated. That is your clean starting point.
5. **Turn it off when you are done.** A lab that runs all the time needs patching like any other computer.

## A home cybersecurity lab, in stages

This layout is loosely based on the author's own lab, kept general on purpose. Build one stage, use it for a while, then decide whether you want the next.

### Stage 1: one computer, free (a weekend)

- Hyper-V or VirtualBox on the computer you have.
- One Ubuntu VM to learn Linux.
- One Windows 11 evaluation VM to practice the settings in the [Windows guide](platforms/windows.md) without risking your own PC.
- A private virtual switch joining them.

What you learn: operating systems, updates, user accounts, and snapshots.

### Stage 2: a small network (a few weekends)

- A **pfSense VM** as the lab's own firewall, with one side on your home network and the other on an internal switch. Everything else sits behind it.
- Two or three internal switches standing in for separate networks: "trusted," "smart home," and "quarantine." Write the rules from [home network](home-network.md) and watch what gets blocked.
- A Windows Server evaluation VM to learn accounts and policy.
- A deliberately vulnerable practice target, such as [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), on a **private** switch with no internet.
- An attacker VM, such as [Kali Linux](https://www.kali.org/), on that same private switch, for the red-team exercises in the practice platforms.

What you learn: firewalls, segmentation, and what an attack looks like from both sides.

### Stage 3: see what is happening

- A log and detection tool collecting from your VMs. [Wazuh](https://wazuh.com/) and [Security Onion](https://securityonionsolutions.com/) are free. Microsoft Sentinel works from an Azure free account.
- Run a practice attack from Stage 2, then find it in the logs. This is the core of blue-team work.
- A filtering DNS server for the lab, so you can see what each device asks for.

What you learn: detection, investigation, and how noisy real networks are.

### Stage 4: identity and the cloud

- A practice Microsoft 365 tenant (the developer sandbox if you qualify, or a one-month trial).
- Join a lab Windows VM to it and manage it with Intune.
- Build one Conditional Access policy that requires phishing-resistant sign-in. See [passkeys](passkeys.md).
- Run the Zero Trust Assessment, fix three findings, and run it again.
- Put one lab web app behind a Cloudflare or Tailscale access rule, so it is reachable only after sign-in and never through an open port.

What you learn: the same identity and device controls used in [Tier 3](tier-3-small-business.md) and [Tier 4](tier-4-enterprise.md).

### Stage 5: optional extras

- A small always-on machine (a mini PC or an old desktop) running Proxmox, so the lab is not tied to your laptop.
- Home Assistant with a few sensors on their own network.
- A local AI model, to practice the cautions in [using AI tools safely](ai-safety.md) and to test the [advisor instructions](../prompts/build-your-own-advisor.md) against prompt injection.
- A backup of the lab, and a restore drill. See [backups](backups.md).

## Keep the lab from becoming a risk

- **Lab networks never reach your trusted home network.** Check this with a test, not an assumption.
- **Nothing in the lab is exposed to the internet.** No port forwards.
- **Vulnerable practice targets and attack tools stay on a private switch.**
- **Lab passwords are never reused** from real accounts, and real accounts are never signed in on lab machines.
- **Patch the lab,** or keep it switched off between sessions.
- **Evaluation copies expire.** Rebuild from a snapshot when they do.
- **Write down what you built.** A short diagram and a list of machines is a real skill, and the start of a portfolio.

## A plan from an AI assistant

```text
I want to build a home lab to learn cybersecurity. Ask me, one at a time, what computer I have (memory, storage, operating system), how many hours a week I have, and whether I am more interested in defending or attacking.
Then give me a first stage I can finish in one weekend using only free software, with a list of what to download from official sites.
Tell me how to keep the lab separate from my real home network, and how to check that it is.
Do not suggest buying hardware unless I ask.
```

Back to the [README](../README.md).
