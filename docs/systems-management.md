# Systems management: Ansible and Azure Arc

![Push configuration changes to many machines at once, and what it costs.](../assets/headers/docs-systems-management.svg)

Once a helper looks after more than two or three computers, changing settings by hand stops scaling. Systems management tools let you describe a setting once and apply it everywhere, check that it stayed applied, and run a fix remotely. This page compares two popular choices, Ansible and Microsoft Azure Arc, with their costs, cautions, and a sensible way to use them for supported family members.

It is a Tier 2 to Tier 4 topic. If you only look after one or two family laptops, the [platform guides](platforms/README.md) and the [remote assist playbook](../playbooks/remote-assist.md) are enough.

Not sure what a word means? See the [glossary](glossary.md).

Checked December 2026. Prices and supported systems change, so check the linked pages before you rely on one.

## First: the right tool for the kind of device

| Device | Best fit | Why |
| --- | --- | --- |
| Family laptops, desktops, and phones | **Intune** (or Apple and Google's own family tools) | Microsoft says end-user machines "that may go offline for long periods of time shouldn't use Azure Arc", and points to Intune instead. [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/prerequisites). See [device hardening](device-hardening.md) and the [Microsoft tenant example](microsoft-tenant-example.md) |
| An always-on home server, mini PC, or file server | **Azure Arc** or **Ansible** | Arc supports Windows 10 and 11 "only when using those computers in a server-like environment": always on, powered, and online. [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/prerequisites) |
| Linux machines, Raspberry Pis, lab servers | **Ansible** | Agentless, free, and built around SSH |
| A mix of servers in a small business | Either, or both | See the comparison below |

Microsoft describes Arc as for servers "much like Microsoft Intune is for client endpoints." [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/cloud-native/overview).

## Ansible

Ansible is free, open-source automation (GPL-3.0 licensed). It has an "Agent-less architecture" that uses "SSH with existing OS credentials", "straightforward YAML syntax", and modules built for "Idempotence and predictability", meaning running the same playbook twice leaves the machine in the same state. [Ansible](https://docs.ansible.com/ansible/latest/getting_started/introduction.html), [license](https://github.com/ansible/ansible).

- **Windows targets** connect over WinRM, PowerShell remoting, or SSH. [Ansible on Windows](https://docs.ansible.com/ansible/latest/os_guide/intro_windows.html).
- **The control machine must be Linux or macOS.** Ansible says "Windows without WSL is not natively supported as a control node". WSL works for learning, but Ansible's Windows guide says it is not supported for production. [Installation guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html).
- **Secrets** go in Ansible Vault, which can "encrypt and manage sensitive data such as passwords". [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html).
- **Pull mode:** `ansible-pull` "pulls playbooks from a VCS repo and executes them on target host", so a machine can fetch its own settings from a Git repository on a schedule instead of waiting for you to connect. [ansible-pull](https://docs.ansible.com/ansible/latest/cli/ansible-pull.html).
- **Paid and free web interfaces:** Red Hat Ansible Automation Platform is the commercial product. [Red Hat](https://www.redhat.com/en/technologies/management/ansible). AWX is its free, open-source upstream, but AWX releases are paused during a rebuild, and the last one was in July 2024. [AWX](https://github.com/ansible/awx).

Getting started: [Ansible getting started](https://docs.ansible.com/ansible/latest/getting_started/index.html).

## Azure Arc

Azure Arc connects machines outside Azure (at home, in an office, in another cloud) to the Azure portal, so you can "manage Windows and Linux physical servers and virtual machines hosted outside of Azure". A small agent, the Azure Connected Machine agent, runs on each machine. [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/overview).

### What is free

The core of Arc costs nothing:

| Free feature | What it gives you | Source |
| --- | --- | --- |
| Inventory, tags, and Resource Graph | Every connected machine listed in one place, searchable | [Microsoft](https://learn.microsoft.com/azure/azure-arc/overview#pricing) |
| Azure role-based access control | Decide exactly who can do what to each machine | [Microsoft](https://learn.microsoft.com/azure/azure-arc/overview#pricing) |
| Azure Policy (ordinary policies) | Rules and reports across machines. "No charges for using Azure Policy on Azure resources" | [Azure Policy pricing](https://azure.microsoft.com/pricing/details/azure-policy/) |
| Run Command | Run a script on a machine from the portal. "Run command on Azure Arc-enabled servers is free to use". It is still in preview, and stored scripts cost extra | [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/run-command) |
| SSH through Arc | Connect "without requiring a public IP address or additional open ports" | [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/ssh-arc-overview) |
| Extensions framework | The way add-ons are installed. What each extension turns on may be billed | [Microsoft](https://learn.microsoft.com/azure/azure-arc/overview#pricing) |
| Hotpatch for Windows Server 2025 | Security updates without a restart, "now available at no extra cost" when Arc-enabled | [Microsoft](https://learn.microsoft.com/windows-server/get-started/enable-hotpatch-azure-arc-enabled-servers) |

### Where the bills come from

Microsoft is clear: "Any Azure service that is used on Azure Arc-enabled servers... will be charged". [Microsoft](https://learn.microsoft.com/azure/azure-arc/overview#pricing). Watch these:

| Paid service | How it is billed | Source |
| --- | --- | --- |
| Machine Configuration (settings applied and checked inside the machine) | $6 per server per month for any server with an assignment | [Azure Policy pricing](https://azure.microsoft.com/pricing/details/azure-policy/) |
| Azure Update Manager | Per server per month, for each day it is connected. Free with Defender for Servers Plan 2, extended security updates through Arc, or Windows Server Software Assurance | [Microsoft](https://learn.microsoft.com/azure/update-manager/update-manager-faq#pricing) |
| Log Analytics and Azure Monitor | Billed "for the amount of data you send to a Log Analytics workspace in GB". Change tracking needs a workspace too | [Microsoft](https://learn.microsoft.com/azure/azure-monitor/logs/cost-logs) |
| Microsoft Defender for Servers | Plan 1 or Plan 2, per server. Microsoft recommends turning it on for a whole subscription, so machines you connect later are covered, and billed, automatically | [Microsoft](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-servers-overview#deployment-scope) |
| Extended security updates for old Windows Server | Paid monthly | [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/cloud-native/licensing-cost-management) |
| Windows Server Management enabled by Arc | No extra cost beyond networking, storage, and log costs, but only for Windows Server with Software Assurance or pay-as-you-go licensing, and only after you attest to it | [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/windows-server-management-overview#billing) |

**Cost cautions:**

1. **Set a budget alert before you connect anything.** Note that budgets warn and do not stop spending: "Resources aren't affected, and your consumption isn't stopped". [Microsoft](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets).
2. **Read every "enable" button.** Plans turned on for a whole subscription apply to every machine in it, including ones you add later.
3. **Set a daily cap on Log Analytics** if you collect logs. [Microsoft](https://learn.microsoft.com/azure/azure-monitor/logs/best-practices-logs).
4. **Check the price calculator** for Update Manager and other per-server services. Published prices change.

### Security cautions

- **Arc gives Azure administrators full control of the machine.** The extension manager "runs as Local System on Windows and root on Linux", and Microsoft says to treat subscription administrators "as equivalent to a local administrator". The custom script extension "could be used by attackers to remotely execute commands". [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/security-overview).
- **Protect the Azure account** with phishing-resistant sign-in, few administrators, and the [emergency access accounts](disaster-recovery.md) from the recovery plan.
- **Lock the agent down to what you use.** Local settings "take precedence over any restrictions set in the cloud". For example, Microsoft shows how to turn off incoming remote connections and allow only named extensions: `azcmagent config set incomingconnections.enabled false` and `azcmagent config set extensions.allowlist "..."`. [Microsoft](https://learn.microsoft.com/azure/azure-arc/servers/security-overview).

Getting started: [connect a machine to Arc (quickstart)](https://learn.microsoft.com/azure/azure-arc/servers/learn/quick-enable-hybrid-vm), [Linux package install](https://learn.microsoft.com/azure/azure-arc/servers/quick-onboard-linux), and the [Arc Jumpstart](https://jumpstart.azure.com/) lab scenarios. Try it in a [learning lab](learning-labs.md) first.

## Ansible versus Arc

| | Ansible | Azure Arc |
| --- | --- | --- |
| Cost | Free. The paid platform is optional | Core free. Many useful services are per server or per GB |
| Agent | None. Needs SSH or WinRM access, and Python on Linux targets | An agent on every machine, running as SYSTEM or root |
| Reaching machines | You must be able to connect to each machine, or use `ansible-pull` | Machines connect out to Azure. No inbound ports |
| Where you work | A Linux or Mac control machine, and text files you can keep in Git | The Azure portal, command line, and policies |
| Strengths | Huge library of modules, works on almost anything including network gear, changes are reviewable in Git | One view of every machine, access control by person, built-in policy and patching services, works across networks without a VPN |
| Weaknesses | No central dashboard without a paid or self-run interface. You manage SSH keys and network access yourself | Costs can creep. Ties you to an Azure subscription. The agent is a powerful remote door if the Azure account is compromised. Not meant for laptops |
| Learning curve | YAML and SSH basics | Azure basics, roles, and pricing |

**The author's recommendation, as one example:** they work well together. Use Arc for inventory, access control, and reaching machines without open ports. Use Ansible playbooks, kept in Git, to describe the configuration. Use Intune for the laptops and phones.

## Using them for supported family members

1. **Ask first, and keep it their choice.** The [trusted-helper rule](methodology.md#the-two-rules) applies: they know what you manage and how to say no. Tell them what you can see and do.
2. **Laptops and phones go in Intune,** or the platform's own family tools, not Arc.
3. **An always-on machine at their home** (a small file server, a photo backup box, a Raspberry Pi running DNS filtering) suits Arc or Ansible.
4. **Open no ports on their router.** Arc connects out. For Ansible, reach the machine over a private network such as Tailscale, or use `ansible-pull` so the machine fetches its own settings. See [zero trust networking](zero-trust.md).
5. **Describe settings once, apply everywhere:** automatic updates on, the firewall on, standard user accounts, DNS filtering, the backup job. Check them monthly rather than fixing by memory.
6. **Keep secrets out of plain text.** Ansible Vault or Azure Key Vault, never a password in a playbook. See [sensitive data storage](sensitive-data-storage.md).
7. **Test every change on your own machine first,** then roll it out. A bad setting pushed to five homes is five house calls.
8. **Write down how to take it all off,** so they are never stuck with tools nobody maintains.

## Other free tools worth knowing

- **[Windows Admin Center](https://learn.microsoft.com/windows-server/manage/windows-admin-center/understand/faq):** a free web console for Windows Server and Windows PCs that "has no additional cost beyond Windows". Only the latest version is supported.
- **[Winget](home-network.md#winget-for-helpers-update-most-windows-programs-with-one-command):** updates most Windows programs, and works well inside an Ansible playbook or an Arc Run Command.

See also: [device hardening](device-hardening.md), [security baselines](security-baselines.md), [zero trust networking](zero-trust.md), [end-of-life devices](end-of-life.md), and the [remote assist playbook](../playbooks/remote-assist.md).

Back to the [README](../README.md).
