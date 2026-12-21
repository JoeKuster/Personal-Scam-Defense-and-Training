# Playbook: remote assist

![Help someone remotely without teaching them a scammer's moves.](../assets/headers/playbooks-remote-assist.svg)

Checked December 2026.

The protected user learns one rule: **only the trusted helper connects, only through the approved tool, and only after the user asked for help.** They never install anything, share their screen, or read out numbers from an app unless they called the helper first, on the helper's printed number. A text, an email, or an incoming call is never enough, even if it shows the helper's name or voice. See the [family verification pack](../docs/scenarios.md#family-verification-pack).

Prefer a tool where the user taps Accept on a named helper over a tool where the user reads out an ID and password. Reading out numbers is exactly what a cloned voice asks for. If your tool needs it, the numbers are read out only on a call the user started.

Removing a built-in remote tool is a help, not the control. Updates can bring it back, and screen sharing in a chat app or a meeting link needs no install at all. The rule is the control. Every option below is set up so the user approves each session.

## Options

| | TeamViewer (free) | RustDesk on a small cloud VM | RustDesk on a home lab VM |
| --- | --- | --- | --- |
| Cash cost per year | $0 (personal, non-commercial use only) | About $48 to $72 for the VM | $0 |
| Setup effort | Lowest | Low: one VM, a firewall, two services | Medium: DMZ network segment, port forwards, dynamic DNS |
| Exposes the helper's home network | No | No | Yes, inbound ports |
| Works during a home internet outage | Yes | Yes | No |
| Who controls the infrastructure | The vendor | The helper | The helper |
| Android control | Limited on the free tier; prove full control in a dry run | Yes (user approves each session) | Yes |
| Scam-confusion risk | Higher: scammers often name well-known remote tools, and this is one of them | Low | Low |
| Can be limited to the helper only | Check your plan. Prove it in the dry run | Yes: the client talks only to the helper's server | Yes |

Intune Remote Help is not an option for personal phones: on Android it supports only dedicated (kiosk) devices.

Other tools that can fill the same role (Quick Assist, Chrome Remote Desktop, Apple screen sharing, and commercial tools) are listed in [alternatives](../docs/alternatives.md#the-jobs-and-who-can-do-them). Whatever you choose, the rule is the same: the user starts every session, and nothing allows unattended access.

**For a small business:** commercial use of TeamViewer's free tier is not allowed, so use a paid plan, a self-hosted tool, or Quick Assist for occasional help. Microsoft's Intune Remote Help is a paid add-on aimed at managed company devices. [TeamViewer](https://www.teamviewer.com/en-us/legal/product-descriptions/teamviewer-remote/), [Microsoft](https://learn.microsoft.com/intune/remote-help/).

**Selection rule:** choose a tool that can be limited to accept connections only from the helper's account or the helper's server. If your tool or plan cannot do that, pick another tool.

## Option A: TeamViewer free tier

1. The helper uses a TeamViewer account with 2FA, only from personal devices. The free tier is for personal, non-commercial use.
2. Android: approve TeamViewer QuickSupport in the managed store. Grant screen capture and accessibility (or the maker's add-on it asks for) so the helper can control, not just view.
3. Windows: install TeamViewer with easy access and unattended passwords turned off, so the user reads out the ID and one-time password each session. If available on your tier, restrict incoming connections to the helper's account.
4. Teach the rule with the TeamViewer twist: the user opens TeamViewer only when the helper asks. Anyone else asking them to open it is a scammer.
5. Move off TeamViewer if it flags commercial use, Android control is view-only, or a scammer tries the TeamViewer angle.

## Option B: self-hosted RustDesk

1. **One single-purpose host** runs both the ID server (hbbs) and the relay (hbbr). A small cloud Linux VM keeps the helper's home network off the internet and keeps working during home outages.
2. **Open only what is needed:** TCP 21115 to 21117 and UDP 21116. Keep 21118 and 21119 closed unless you use the web client, and never expose 21114. Restrict sources in the cloud firewall where you can.
3. **Pin every client to the server's public key,** and confirm a client without the key is refused.
4. **Client settings for the protected user:** accept sessions by click only, no permanent password, no unattended access, direct IP access off, LAN discovery off, TCP tunneling off, remote restart off, file transfer off unless needed. On Android, the user approves screen capture at the start of every session.
5. **Operations:** patch the OS and RustDesk within days of a release, ship logs somewhere you will look at them, and onboard the host to your endpoint protection if you can.
6. **Avoid** running the relay on a security-critical host (for example a VPN or zero-trust connector), and avoid putting a VPN client on the phone just for remote assist: Android allows one VPN at a time, and Defender web protection already uses it.

Because every client is pinned to your server, a stranger using the public service cannot reach the protected user's device. Pinning does not stop a scammer talking the user into a different tool or a screen share, so the rule still matters.

**Back up the server's key pair** (the id_ed25519 files that hbbs creates) somewhere offline and encrypted. Every client is pinned to that public key: if the server is rebuilt with a new key, every client must be updated by hand.

RustDesk sessions are end-to-end encrypted, so the relay cannot read the traffic. RustDesk Server Pro adds an audit log, access control, 2FA and centralized settings for a yearly fee, which is usually more than a family needs.

## Every session

See [interaction diagram 4](../docs/interaction-diagrams.md#4-a-real-remote-assist-session). End every session when the job is done, and tell the user what you changed.

- Never open a bank app or read out a code during a session. The helper will never ask for either.
- Screen sharing inside a chat or video app is remote access too. The trusted-helper rule covers it.

Back to the [README](../README.md).
