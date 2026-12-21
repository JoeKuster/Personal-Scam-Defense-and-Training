# Home network, smart devices, and updates

![Update the router, separate smart devices, and keep everything patched.](../assets/headers/docs-home-network.svg)

Checked December 2026.

Every device on your home network can see, and be seen by, the others. A cheap camera that never gets an update sits next to the laptop you bank on. This page shows how to separate them, how to keep everything updated without it becoming a chore, and what to do with devices that can no longer be updated.

None of this replaces the [two rules](methodology.md#the-two-rules). Most losses come from a phone call or a message, not from a hacked light bulb. Do [Tier 0](tier-0-foundation.md) first. This page is for when the basics are done.

Not sure what a word means? See the [glossary](glossary.md).

For privacy, VPNs, and secure DNS, see [security versus privacy](security-vs-privacy.md).

## The idea: do not trust a device because of where it is

The old model was a castle wall: anything inside the home network was trusted. The current model is called **zero trust**. In plain words:

1. **Check every time.** Being on the home Wi-Fi proves nothing about a device or a person.
2. **Give the least access that does the job.** A smart plug needs the internet. It does not need to reach your laptop.
3. **Assume something will be broken into,** and arrange things so that one bad device cannot reach the rest.

Splitting a network into separate parts is called **segmentation**. It is the home version of fire doors.

## Start with the router (30 minutes, free)

The router is the front door of the home network. Every device sits behind it, and it is the device people update least. A free half hour here protects everything else.

**Keep it updated**

1. **Open the router's app or settings page** and find "firmware update" (firmware is the router's built-in software). Install whatever is offered.
2. **Turn on automatic updates** if the router has the setting. Many newer routers do.
3. **If it has no automatic updates, check by hand four times a year.** Put it in your calendar.
4. **Find its end-of-support date** on the maker's site. A router that no longer gets updates should be replaced, however well it still works. It cannot be quarantined, because it is the thing doing the quarantining.
5. **If your internet provider supplied the router,** ask them how it is updated and when they will replace it.
6. **Restart it now and then.** Some updates wait for a restart, and a restart clears some kinds of infection.

**Basic hardening**

| Do this | Why |
| --- | --- |
| Change the router's admin password to a long, unique one, saved in your password manager | The default is printed in manuals and known to attackers. This is not the Wi-Fi password |
| Set Wi-Fi security to WPA3 (the newest lock for Wi-Fi), or WPA2 if a device cannot connect. Never WEP or "open" | Older settings can be broken in minutes |
| Set a long Wi-Fi password, and change it if many people have had it | Anyone with it is inside your network |
| Turn off remote management (also called remote administration, or web access from WAN, meaning from the internet) | The settings page should be reachable only from inside your home |
| Turn off WPS, the push-button or PIN pairing feature | The PIN method is easy to break |
| Turn off UPnP unless something you need depends on it | It lets any device open a door from the internet without asking |
| Remove any port forwarding rules you do not recognize (a port forward lets the internet reach one device in your home) | Each one is a door from the internet to a device |
| Turn on the guest network for visitors and smart devices | See Level 1 below |
| Set a filtering DNS service on the router | Every device on the Wi-Fi is then covered. See [free tools](free-tools.md#filtering-dns-blocks-scam-sites-in-every-app) |
| Look at the list of connected devices and name the ones you know | An unknown device stands out once the rest are named |
| Save a copy of the router's settings after you finish | Recovery after a reset takes minutes, not an evening |
| Keep the router somewhere visitors cannot reach it | A reset button undoes all of the above |

If the router's settings page is confusing, search the maker's own support site for the model number. Do not follow a link from a search advert, and do not call a support number from a search result.

## Level 1: use the guest network (10 minutes, free)

Almost every home router has a "guest network" setting. It creates a second Wi-Fi name whose devices can reach the internet and cannot reach your main devices.

1. Open your router's app or settings page.
2. Turn on the guest network. Give it its own long password.
3. Look for a setting called "client isolation," "AP isolation," or "allow guests to see each other." Turn isolation on.
4. Move every smart device to it: TVs, speakers, cameras, plugs, bulbs, thermostats, robot vacuums, game consoles, and anything you cannot update yourself.
   Why TVs in particular: see [smart TVs and streaming devices](smart-tvs-and-streaming.md#why-an-untrusted-device-on-your-network-matters).
5. Keep phones, computers, and tablets on the main network.

That is most of the benefit for almost no effort.

**What may stop working.** Casting from a phone to a TV, printing, speaker groups, and smart home hubs (including Home Assistant and Matter controllers) rely on devices finding each other. With client isolation on, a hub cannot reach its own devices, so keep a hub and the devices it controls on one network with isolation off for that network. Most smart devices also need your phone on the same network during first setup. Game consoles may show a strict NAT type or lose party chat with UPnP off; turn UPnP back on for that reason alone if you need it. If that breaks, either join your phone to the guest network for a moment, or leave the printer or TV on the main network and accept that trade.

## Level 2: several separate networks (an afternoon)

![A home router with five separate networks: trusted, work, smart home, guest, and quarantine. Only the trusted network may reach the others](../assets/diagram-home-networks.svg)

Many current routers and mesh systems offer a dedicated "IoT network" as well as a guest network. A small firewall gives full control. A sensible layout:

| Network | What goes on it | May reach the internet | May reach the trusted network |
| --- | --- | --- | --- |
| **Trusted** | Your phones, computers, tablets, and a backup drive | Yes | It is the trusted network |
| **Work** | An employer's laptop | Yes | No |
| **Smart home (IoT)** | TVs, speakers, cameras, plugs, thermostats, hubs | Yes, or only what each device needs | No |
| **Guest** | Visitors' devices | Yes | No |
| **Quarantine** | Devices that no longer get updates, and anything you do not trust | No, or as little as possible | No |

The rules that matter:

- **Trusted may start a connection to the smart home network.** The smart home network may not start one back. That lets your phone control the lights while a compromised light cannot probe your laptop.
- **Block by default, then allow what is needed.** Start with everything closed between networks and open single paths on purpose.
- **Children's devices** can have their own network with filtering and time limits.
- **Write the layout down.** A one-page note of which device is on which network saves hours later. The [device inventory template](../templates/device-inventory.csv) has a place for it.

Tools that do this at home: routers and mesh systems with a built-in IoT network, or a firewall such as [pfSense](https://www.pfsense.org/) or OPNsense with a switch and access points that support VLANs (the technical name for separate networks on shared equipment). See [software I like](software-i-like.md) for what the author uses.

This level takes patience. If it sounds like too much, Level 1 is a perfectly good place to stop.

## Devices that no longer get updates

Every device has an end-of-support date, after which its maker stops fixing security flaws. After that date, known flaws stay open for good. For every option, from extended updates to air gapping, see [end-of-life software and devices](end-of-life.md).

1. **Find the date.** The maker's support page lists it. [endoflife.date](https://endoflife.date/) collects dates for many products in one place.
2. **Replace it if it holds or touches anything important.** A phone, a computer, a router, or anything used for email or banking should not be used past its end date. For a Windows 10 PC, see the [Windows guide](platforms/windows.md).
3. **If you keep it, quarantine it.** Put it on the guest or quarantine network. Sign out of your accounts on it. Remove saved passwords and payment cards.
4. **Cut its internet access if it works without it.** An old printer, a music player, or a retro game console often does. Do this only for devices that are truly past their end date. A device that still gets updates needs the internet to fetch them, so put it on the smart home or guest network instead.
5. **The router is the exception that cannot be quarantined.** An out-of-date router protects nothing behind it. Replace it first.
6. **Wipe a device before you sell, give away, or recycle it.**

Before buying a new smart device, check how long the maker promises updates. A device with no stated update period should be assumed to have none. In the US, the FCC's [Cyber Trust Mark](https://www.fcc.gov/CyberTrustMark) label is planned, but as of December 2026 no labeled products were on sale, so do not wait for it.

## Keeping everything updated without the chore

Many attacks use flaws that already had a fix available: the US CISA keeps a catalog of flaws known to be exploited, and lists one only "when there is a clear action for the affected organization to take", usually an update. [CISA](https://www.cisa.gov/known-exploited-vulnerabilities). Updating is the single most effective technical habit, and it can be mostly automatic.

**1. Make a list once.** Walk round the house and write down everything that connects: computers, phones, tablets, the router, TVs, speakers, cameras, doorbells, printers, consoles, watches, the car. Use the [device inventory template](../templates/device-inventory.csv). You cannot update what you forgot you own.

**2. Turn on automatic updates everywhere.**

| Device | Where |
| --- | --- |
| Windows | Settings > Windows Update. Under Advanced options, also turn on "Receive updates for other Microsoft products" |
| Mac | System Settings > General > Software Update > Automatic Updates. Turn on every switch |
| iPhone and iPad | Settings > General > Software Update > Automatic Updates |
| Android | Settings > System > Software update, and the Play Store's auto-update for apps |
| Linux | Turn on automatic security updates (on Ubuntu, "unattended-upgrades" is on by default) |
| Browsers | They update themselves. Restart the browser when it shows an update badge |
| Router | Look for "automatic firmware update" in its app. Many newer routers have it |
| Smart devices | In each device's app, turn on automatic updates where offered |

**3. Update the apps as well as the system.** Apps from the Microsoft Store, the Mac App Store, and phone app stores update themselves. Programs installed from websites often do not. On Windows, a free updater such as [Patch My PC Home Updater](https://patchmypc.com/product/home-updater/) or the built-in `winget upgrade --all` command updates most of them in one step. On a Mac, prefer App Store versions where they exist.

**4. Set a monthly 15-minute round.** Pick a date. Restart every computer and phone (many updates wait for a restart). Open the router app and the main smart home apps and accept any updates. Check that last night's backup ran.

**5. Remove what you do not use.** Every app, browser add-on, and gadget is one more thing to update. Uninstalling is the cheapest patch there is.

**6. Check end dates once a year** and plan replacements, starting with the router and the oldest phone.

**When a flaw makes the news:** you do not need to follow security news. If you want one reliable signal, the US government's [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) lists flaws that are known to have been used in real attacks. If a product you own is on it, update that day.

**For helpers:** a family's devices are easier to keep current when you can see them. [Tier 2](tier-2-managed-family.md) and above cover remote help and managed updates.

**For a small business:** updates should be enforced and reported, not left to each person. Device management (such as Microsoft Intune) installs system updates on a schedule. A third-party patching tool covers the other programs. A vulnerability scanner shows what is still missing, ranked by risk. Fix what is exposed to the internet first, then what is being actively exploited, then the rest. See [Tier 3](tier-3-small-business.md).

### Winget for helpers: update most Windows programs with one command

Winget is the Windows Package Manager. It is free, made by Microsoft, and already on Windows 11 and up-to-date Windows 10. It knows thousands of common programs (browsers, PDF readers, video players, chat apps) and can update them all in one go. For a helper who looks after several family PCs, it turns an hour of clicking into two commands.

1. Right-click the Start button and choose **Terminal (Admin)**.
2. See what is out of date, without changing anything:

   ```text
   winget upgrade
   ```

3. Read the list. Then update everything on it:

   ```text
   winget upgrade --all
   ```

4. Restart the PC when it finishes.

Useful extras:

| Command | What it does |
| --- | --- |
| `winget upgrade --id Mozilla.Firefox` | Updates one program, by the ID shown in the list |
| `winget upgrade --all --include-unknown` | Also updates programs whose installed version winget cannot read |
| `winget upgrade --all --accept-package-agreements --accept-source-agreements` | Skips the license prompts, for a round you have done before |
| `winget pin add --id Some.Program` | Holds one program back, for when a new version breaks something |
| `winget list` | Shows everything installed, which is a quick inventory |
| `winget export -o apps.json` | Saves the list of installed programs. `winget import -i apps.json` reinstalls them on a new PC |

What to know before you rely on it:

- **Preview first.** Run `winget upgrade` on its own and read the list before you add `--all`.
- **It does not cover everything.** Windows itself, drivers, and programs winget does not recognize still update their own way. Keep Windows Update on.
- **Programs may close** while they update. Save work first, and do not run it in the middle of someone's video call.
- **Try it on your own PC first,** then on a relative's.
- **Do it with the person, not behind their back.** Run it while you are visiting, or in a remote session they started with you. See the [trusted-helper rule](methodology.md#the-two-rules).
- **Type the commands yourself.** Never paste a winget command, or any command, that a web page, pop-up, or caller gave you. See [fake CAPTCHA pages](scenarios.md#fake-captcha-and-paste-this-command-pages).

Prefer buttons to commands? [Patch My PC Home Updater](https://patchmypc.com/product/home-updater/) does a similar job with a window and tick boxes.

Read more: [Microsoft: the winget upgrade command](https://learn.microsoft.com/windows/package-manager/winget/upgrade).

## Smart home safety basics

TVs and streaming boxes get their own page: [smart TVs and streaming devices](smart-tvs-and-streaming.md), with a ranked list of ways to watch and the settings to turn off.

- **Change the default password** on every device and on the router, and use a unique one for each device's account.
- **Turn on two-step sign-in** for camera, doorbell, and lock accounts. A stolen camera account shows a thief when you are out.
- **Prefer devices that work locally.** A device that keeps working without the maker's cloud is less exposed, and does not die when the company closes. Devices using the [Matter](https://csa-iot.org/all-solutions/matter/) standard and hubs such as [Home Assistant](https://www.home-assistant.io/) support this.
- **Never open a port on your router** so a camera or hub can be reached from outside. To reach home devices while away, use the maker's app or a private network tool. See [software I like](software-i-like.md).
- **Turn off features you do not use,** such as remote access, UPnP on the router, and microphones on devices where you never use voice.
- **Buy from makers that publish update promises.** The cheapest unbranded camera is often the most expensive mistake.

## Learn more

- [NSA: best practices for securing your home network](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICS_FOR_SECURING_YOUR_HOME_NETWORK.PDF)
- [UK NCSC: smart devices in the home](https://www.ncsc.gov.uk/guidance/smart-devices-in-the-home)
- [CISA: Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)
- [NIST: Zero Trust Architecture (SP 800-207)](https://csrc.nist.gov/pubs/sp/800/207/final)
- [Microsoft: Zero Trust guidance center](https://learn.microsoft.com/security/zero-trust/zero-trust-overview) and [securing networks with Zero Trust](https://learn.microsoft.com/security/zero-trust/deploy/networks)
- [Microsoft: Zero Trust Assessment](https://learn.microsoft.com/security/zero-trust/assessment/overview), a free tool that checks a Microsoft 365 tenant's settings. It is a community project maintained by Microsoft staff, not a supported product
- [Cloudflare: what is Zero Trust?](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/) and [what is network segmentation?](https://www.cloudflare.com/learning/access-management/what-is-network-segmentation/)

A prompt to plan your own layout:

```text
Help me plan my home network. Ask me, one question at a time, what router I have, and what devices are in the house.
Then sort my devices into trusted, smart home, guest, and quarantine groups, and tell me the simplest way to separate them with the router I already own.
Tell me which devices are probably past their end-of-support date and how I can check.
Do not tell me to buy anything unless I ask.
```

See also: [backups](backups.md), [hardening devices](device-hardening.md), and [physical security](physical-security.md).

Back to the [README](../README.md).
