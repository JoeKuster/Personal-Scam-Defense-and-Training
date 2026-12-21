# Smart TVs and streaming devices: what watches you back

![Ways to watch, ranked by what they collect and how they can be attacked.](../assets/headers/docs-smart-tvs-and-streaming.svg)

A smart TV is a computer with a large screen, an internet connection, and a business model built partly on watching what you watch. It is also one of the least-updated computers in most homes. This page ranks the common ways to watch streaming services by privacy and security, and explains why every one of them belongs on its own network.

Not sure what a word means? See the [glossary](glossary.md).

**If you only do one thing:** move the TV and every streaming box to the guest network, then turn off the setting that tracks what is on screen (see [turn off the tracking](#turn-off-the-tracking)). Both are free.

Checked December 2026. Menus, policies, and court cases change, so check the linked sources before you rely on a detail.

## Why an untrusted device on your network matters

Any device on your home network can usually see, and try to talk to, every other device on it: your laptop, your phone, your backup drive, your printer. A smart TV, a cheap camera, or a no-name streaming box is a device you cannot inspect and often cannot update. If it is taken over, or arrives already infected, it becomes the attacker's foothold inside your home.

What that looks like in practice:

- **A way in.** In 2024, researchers found flaws in LG's TV software that could give an attacker full control of a TV on the same network, and found more than 91,000 TVs reachable from the internet. LG released a fix. A TV that never installed it is still open. [Bitdefender](https://www.bitdefender.com/en-gb/blog/labs/vulnerabilities-identified-in-lg-webos).
- **Infected before you open the box.** In June 2025 the FBI warned that streaming boxes, digital picture frames, projectors, and similar devices were being sold with malware already installed, and used by criminals to route their traffic through people's homes. [FBI notice](https://www.ic3.gov/PSA/2025/PSA250605).
- **A base for attacking the rest of the house.** Reporting in January 2026 described a botnet of more than two million devices, mostly unofficial TV boxes, that spreads to other devices on the same home network. [Krebs on Security](https://krebsonsecurity.com/2026/01/the-kimwolf-botnet-is-stalking-your-local-network/).
- **Your connection used for crime.** When criminals route traffic through your TV box, the fraud or attack appears to come from your address.

The fix is the same for all of them: do not let these devices share a network with the things you care about. See [why they belong on their own network](#why-they-belong-on-their-own-network).

## What a TV collects

| What | How it works | What to know |
| --- | --- | --- |
| **What is on screen (ACR)** | Automatic content recognition takes frequent samples of the picture or sound and matches them against a library, to work out what you are watching | It is used to target adverts and is sold as audience data. On many TVs it also covers what arrives over HDMI: a cable box, a game console, or a laptop used as a second screen |
| **App and viewing history** | The TV's own system records which apps you open and what you search for | Collected by the platform owner even with ACR off |
| **Advertising ID** | A number that ties your viewing to advert profiles | Can usually be reset or limited in settings |
| **Voice** | Remotes and some TVs have microphones for voice search | Some TVs have an always-listening microphone with a physical switch. Check the manual for your model |
| **Camera** | Built-in cameras are now uncommon | If yours has one, cover or disable it when not in use. See [a note on cameras](#a-note-on-cameras) |
| **Other devices** | A TV on your network can see what else is on it | One more reason for a separate network |

How serious is the on-screen tracking? Three things are on the record:

- In 2017 the TV maker Vizio paid $2.2 million to settle US Federal Trade Commission charges that 11 million TVs captured viewing "second-by-second" without consent, including from cable boxes, streaming devices, and antennas, and that the data was sold. [FTC](https://www.ftc.gov/news-events/news/press-releases/2017/02/vizio-pay-22-million-ftc-state-new-jersey-settle-charges-it-collected-viewing-histories-11-million).
- In December 2025 the Texas Attorney General sued Sony, Samsung, LG, Hisense, and TCL over this tracking. Samsung and LG have since reached agreements with the state. The other cases appeared to be open at the time of writing. [Texas Attorney General](https://www.texasattorneygeneral.gov/news/releases/attorney-general-paxton-sues-five-major-tv-companies-including-some-ties-ccp-spying-texans).
- A 2024 academic study of Samsung and LG TVs found the tracking ran even when the TV was used only as a screen for another device. A larger 2026 study of twelve TVs found that turning the setting off worked fully on some brands, and that on others some tracking-like traffic continued. [2024 study](https://arxiv.org/abs/2409.06203), [2026 study](https://watchingthewatchers.github.io/watchingthewatchers/).

So: turning the setting off is worth doing, and it is not a guarantee. The only complete answer is a TV that is not online.

### A note on cameras

A TV camera being turned on by an attacker is not a theory. At the Black Hat security conference in 2013, researchers from iSEC Partners showed that flaws in the web browser and apps on Samsung's 2012 smart TVs let them take full control of the TV and switch on its built-in camera, with nothing on screen to show it was recording. Samsung fixed the flaws with a software update before the talk. [SlashGear report](https://www.slashgear.com/samsung-smart-tv-a-spy-in-the-living-room-as-webcam-hack-revealed-02292655/), [Black Hat 2013 talk listing](https://blackhat.com/us-13/briefings.html#Grattafiori).

Three things follow. It needed a TV with a real camera, which few TVs have today. It was fixed, but only on TVs that installed the update. And the way in was an ordinary app: as one of the researchers put it, a flaw in any app was a flaw in the whole TV. If your TV has a camera, cover it or push it back into the frame when you are not using it.

### A note on light sensors

Most TVs have a small sensor that measures room brightness to adjust the picture. In 2024, researchers at MIT showed that a light sensor on a tablet could be used to slowly build up blurry images of a hand touching the screen. It took minutes per image, needed software on the device controlling both the screen and the sensor, and showed only what was right at the screen. [MIT News](https://news.mit.edu/2024/study-smart-devices-ambient-light-sensors-pose-imaging-privacy-risk-0129).

That is a real finding and a fair reason for caution. It is not a webcam. No attack of this kind has been shown on a television or seen in real use. The honest summary: sensors can leak more than their makers intended, apps cannot be asked permission to use this one, and a TV that is not on your network cannot send anything it senses to anyone.

## The author's own practice

> I never connect a smart TV to Wi-Fi. The TV is a screen. Everything I watch comes through a separate device where I can opt out of monitoring, and which has no access to the sensors built into the TV.
>
> The author

This is a personal preference, not a rule. It costs the price of a streaming box, and you lose the TV's own updates, which matter much less once it is offline. If you want the TV online, the steps below get you most of the benefit.

## The tier list: ways to watch, ranked

This ranking is a judgment, based on the sources on this page. It weighs what is collected, how much you can turn off, how well the device is updated, and what an attacker could do with it. Your own ranking may differ if you care more about cost, convenience, or one particular company.

| Tier | How you watch | What is collected | Security concerns | Make it better |
| --- | --- | --- | --- | --- |
| **S** | **Antenna into a TV that is not online** | Nothing. A classic broadcast has no path back to the broadcaster | None from the network. The TV is not on it | Keep the TV offline. A newer broadcast standard (NextGen TV, or ATSC 3.0) can send data back if the TV is connected |
| **A** | **Apple TV box, TV kept offline** | Apple records viewing and searches in its own TV app. Apps must ask before tracking you across other apps ([Apple](https://support.apple.com/en-us/102420)) | One company's ecosystem | Turn off "Allow Apps to Ask to Track". Review each app's own privacy settings |
| **B** | **Game console (Xbox, PlayStation), TV kept offline** | Account activity and usage data. Xbox splits this into required data and optional data you can switch off | A valuable account, so protect it with two-step sign-in | Turn off optional data and personalized adverts |
| **B** | **Certified Google TV or Android TV box from a known maker (Google TV Streamer, Nvidia Shield)** | Viewing, searches, and an advertising ID, inside Google's advertising business | Certified by Google | Limit advert personalization in your Google account. Install apps only from the official store |
| **C** | **Roku player or Amazon Fire TV stick** | Heavy tracking of what you open and watch, used for adverts | From known makers and updated. Roku had about 591,000 accounts broken into in 2024 by criminals reusing stolen passwords | Use a unique password and two-step sign-in. Turn off personalized adverts in the privacy menu |
| **C** | **Cable or satellite box** | The provider sees everything you watch, and may use it for targeted adverts | The provider manages updates. In the US, federal law limits what cable operators may collect and share without consent | Use the provider's privacy page to opt out of targeted advertising |
| **D** | **Smart TV's built-in apps, tracking turned off, on the guest network** | App use and an advertising ID still go to the TV maker. On some brands, some tracking may continue after you opt out | Update support runs out, often long before the screen does. Flaws like the LG ones above | Install updates. Keep it on the guest network. Recheck the privacy settings after each update |
| **E** | **Smart TV with default settings, on your main network** | Everything in the table above, including what is on screen from other devices on many brands | The same flaws, with a clear path to your computers and phones | Move down this list: at minimum, guest network and tracking off |
| **F** | **No-name Android boxes and "fully loaded" free-content boxes** | Unknown, and uncontrolled. Assume everything | Malware installed at the factory or during setup. Google has described more than ten million such devices in one botnet. They attack the rest of your network and route criminals' traffic through your home | Do not buy one. If you own one, unplug it and reset the passwords of accounts you used on it |

Sources for the rankings: [Common Sense Media privacy ratings](https://about.commonsensemedia.org/press-room/press-releases/new-analysis-from-common-sense-media-assesses-consumer-privacy-policies-and-practices-of-top-streaming) (2021: Apple TV passed, Fire TV and Roku were given warnings), [Mozilla on Roku](https://www.mozillafoundation.org/en/privacynotincluded/roku-streaming-sticks), [Roku on the 2024 account break-ins](https://www.roku.com/blog/protecting-your-roku-account), [Xbox on required and optional data](https://news.xbox.com/en-us/2020/09/15/improve-transparency-and-choice-your-console-data/), [NRDC on console energy use](https://www.nrdc.org/bio/noah-horowitz/latest-game-consoles-environmental-winners-or-losers), [US cable privacy law](https://www.law.cornell.edu/uscode/text/47/551), [Google on the BadBox 2.0 botnet](https://blog.google/innovation-and-ai/technology/safety-security/google-taking-legal-action-against-the-badbox-20-botnet/).

Three things this list does not say:

- **A streaming box does not stop tracking.** It moves the tracking from the TV maker to the box maker, and gives you better controls. Netflix and every other service still know what you watch on them.
- **A box only helps if the TV is offline, or its tracking is off.** A connected smart TV can still recognize what the box is showing.
- **Tier S is not practical for most people.** It is the baseline that shows what "no data" looks like.

## Turn off the tracking

Menu names change with every software update. Look for these words, and if you cannot find them, search the maker's support site for your model and "viewing data" or "ACR".

| Maker | Where to look |
| --- | --- |
| Roku TV | Settings > Privacy > Smart TV experience > turn off "Use info from TV inputs". Adverts are under Settings > Privacy > Advertising. [Roku user guide](https://image.roku.com/c3VwcG9ydC1B/Roku-TV-User-Guide-14-0-en-US.pdf) |
| Samsung | Settings > Support > Terms & Privacy > Privacy Choices > turn off "Viewing Information Services". Interest-based adverts and voice are separate switches. [Samsung on ACR](https://www.samsung.com/us/support/answer/ANS10010616/), [path via Malwarebytes](https://www.malwarebytes.com/blog/news/2026/03/samsung-tvs-stop-spying-on-viewers-in-texas-heres-how-to-disable-acr-anywhere) |
| LG | Settings > All Settings > General > System > Additional Settings > turn off "Live Plus". Then under User Agreements, untick Viewing Information, Voice Information, and interest-based adverts. [Tom's Guide](https://www.tomsguide.com/tvs/your-tv-is-watching-you-how-to-turn-off-data-collection-on-lg-samsung-roku-and-more) |
| Vizio | All Settings > Privacy & Legal > turn off "Viewing Data". This does not stop separate "Activity Data". [Vizio viewing data policy](https://www.vizio.com/en/terms/privacy-policy/viewing-data-privacy-policy) |
| Amazon Fire TV | Settings > Preferences > Privacy Settings: turn off Device Usage Data, Collect App Usage Data, and Interest-based Ads. [Amazon privacy settings FAQ](https://www.amazon.com/gp/help/customer/display.html?nodeId=GQFYXZHZB2H629WN) |
| Others | Look under Privacy, Terms, or Support for "viewing data", "interactive TV", "content recognition", or "interest-based adverts" |

The Roku, Samsung, Vizio, and Fire TV paths come from the makers' own pages (Samsung's path from a news report). The LG path comes from a news report. None was checked on a TV for this guide, and paths differ between model years.

While you are there:

1. Turn off personalized or interest-based adverts, and reset the advertising ID.
2. Turn off the always-listening microphone if you do not use it. Some TVs have a physical switch.
3. Decline any optional "terms" you skipped past during setup. Many TVs let you revisit them.
4. Turn on automatic updates if the TV stays online.

## Why they belong on their own network

A guest network, or a separate smart home network, gives these devices the internet and nothing else. A TV on it cannot reach your laptop, your phone, or your backup drive. This is the single change that limits the damage from everything on this page.

Official advice says the same:

- US CISA: "connect any smart home and other IOT devices to your Guest Wi-Fi", which "will prevent these devices from discovering other devices on your home network". [CISA](https://www.cisa.gov/audiences/high-risk-communities/projectupskill/module5).
- The US National Security Agency's home network guide advises separate networks for your main devices, guests, and smart devices. [NSA guide (PDF)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICS_FOR_SECURING_YOUR_HOME_NETWORK.PDF).

How to do it, from easiest to most thorough:

1. **Guest network (10 minutes, free).** Put the TV, streaming boxes, and consoles on it. See [Level 1: use the guest network](home-network.md#level-1-use-the-guest-network-10-minutes-free). Casting from a phone may stop working unless the phone joins the guest network too.
2. **A smart home network with rules (an afternoon).** See [Level 2](home-network.md#level-2-several-separate-networks-an-afternoon).
3. **Block what you are not comfortable with.** A filtering DNS service, or a firewall rule, can block known tracking and advertising addresses for that network. This is useful and incomplete: a 2020 study found that common blocklists missed a good share of smart TV tracking, and that blocking can break some apps ([Varmarken and others](https://arxiv.org/abs/1911.03447)). Treat it as a second layer, not the fix.
4. **Leave the TV off the network.** If a streaming box does everything you need, do not give the TV your Wi-Fi password at all. If it already has it, use "forget network" in the TV's settings.

## Buying checklist

- Buy streaming devices from a known maker, from a known shop. Avoid boxes sold as "unlocked", "jailbroken", or with "free channels".
- If setup asks you to turn off a safety feature such as Google Play Protect, stop and return it.
- Check how long the maker promises updates. Samsung has promised up to seven years of Tizen system upgrades on its 2024 AI TVs ([Samsung](https://news.samsung.com/us/ifa-2024-samsung-showcases-power-of-ai-products-create-connected-world-for-all/)), and LG offers five years of webOS feature upgrades on recent models ([LG](https://www.lg.com/global/newsroom/news/media-entertainment-solution/more-lg-smart-tv-owners-set-to-enjoy-the-latest-webos-upgrade-making-their-tvs-feel-brand-new/)). Feature upgrades are not the same as a promise of security fixes. Many makers publish nothing.
- Prefer a TV with a physical microphone switch, or no always-listening microphone.
- Some makers earn more from adverts and viewing data than from the TVs. In early 2024 Vizio reported a gross loss on its devices and $88.3 million gross profit from its advertising and data business in the same quarter. [Vizio results filed with the SEC](https://www.sec.gov/Archives/edgar/data/1835591/000183559124000030/exhibit991-q12024.htm).
- Plan to treat the TV as a screen. The streaming box is cheap to replace when its updates stop. The TV is not.

## For helpers

- Do this for a relative in one visit: guest network, tracking off, updates on, a unique password and two-step sign-in on the streaming account.
- Add TVs and boxes to the [device inventory](../templates/device-inventory.csv), with the date their updates end.
- If you find a no-name box, replace it. Do not try to clean it.
- Check the streaming accounts for devices you do not recognize, and sign them out.

## For a small business

- A TV in a waiting room or meeting room is still a computer on your network. Put it on the guest network, never on the one with the tills or the files.
- Screens used for presentations can track what is shown on them. Turn the tracking off, or keep the screen offline and connect by cable.
- Do not sign a shared TV in to a personal or company account you would mind losing.

## Learn more

- [FBI: home internet connected devices facilitate criminal activity](https://www.ic3.gov/PSA/2025/PSA250605)
- [Consumer Reports: how to turn off smart TV snooping features](https://www.consumerreports.org/electronics/privacy/how-to-turn-off-smart-tv-snooping-features-a4840102036/)
- [Northeastern University: Watching the Watchers (2026 study)](https://watchingthewatchers.github.io/watchingthewatchers/)
- [CISA: secure your home network](https://www.cisa.gov/audiences/high-risk-communities/projectupskill/module5)

See also: [home network, smart devices, and updates](home-network.md), [physical security and smart home tools](physical-security.md), [security versus privacy](security-vs-privacy.md), and [myths and marketing tricks](myths.md).

Back to the [README](../README.md).
