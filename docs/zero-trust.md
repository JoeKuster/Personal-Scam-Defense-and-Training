# Zero trust networking: a primer, and Cloudflare's free plan

![Check every request, open no ports, and start free with Cloudflare.](../assets/headers/docs-zero-trust.svg)

This page is for the person who wants to reach a home or small-office app from anywhere, without opening a hole in the router. It explains zero trust in plain words, then walks through Cloudflare's free plan as one way to start. It is a Tier 2 and Tier 3 topic: a family that only uses phones and cloud services does not need it.

Not sure what a word means? See the [glossary](glossary.md). The short version of the idea is on the [home network page](home-network.md#the-idea-do-not-trust-a-device-because-of-where-it-is).

Checked December 2026. Plans and limits change, so check the linked pages before you rely on a number.

## The idea in four lines

The US standard on zero trust, NIST SP 800-207, starts from one rule: "no implicit trust granted to assets or user accounts based solely on their physical or network location". [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final). Its tenets come down to this:

1. **Being on the network proves nothing.** "All communication is secured regardless of network location."
2. **Check every request,** before access, not once at the door. Authentication and authorization are "dynamic and strictly enforced before access".
3. **Give the least access that does the job,** "granted on a per-session basis".
4. **Look at the device as well as the person.** A known, healthy device counts for more than a password alone.

NIST wrote these for organizations. For a home, treat them as a design habit, not a rulebook.

The US CISA groups the work into five pillars: identity, devices, networks, applications and workloads, and data. [CISA Zero Trust Maturity Model 2.0 (PDF)](https://www.cisa.gov/sites/default/files/2023-04/zero_trust_maturity_model_v2_508.pdf).

| Old way | Zero trust way |
| --- | --- |
| Open a port on the router so you can reach the camera or the file server from outside | Nothing listens on the internet. A connector inside your network reaches out to a broker, and the broker checks you first |
| A VPN that puts you "inside", where everything is reachable | Access to one app at a time, for one person, for one session |
| A password is enough | Identity plus device, checked every time |

## What a small setup looks like

You do not need all five pillars to benefit. Most of the value for a home lab or a small office comes from three steps:

1. **Good identity.** Sign-in with two-step verification, ideally [passkeys](passkeys.md). This is where most attacks happen.
2. **No open inbound ports.** Close the port forwards on your router. See [router hardening](home-network.md).
3. **A sign-in check in front of each private app,** through a broker such as Cloudflare Access or Tailscale.

Device checks (is it ours, is it up to date) come next. For Microsoft 365 users, that is [Conditional Access](device-hardening.md).

## Getting started with Cloudflare's free plan

Cloudflare Zero Trust (also called Cloudflare One) has a free plan with a "50 user limit" and logs kept "up to 24 hours". It includes the access broker (Access), DNS and web filtering (Gateway), a device client, and a connector for your network (Tunnel). [Cloudflare plans](https://www.cloudflare.com/plans/zero-trust-services/), [account limits](https://developers.cloudflare.com/cloudflare-one/account-limits/).

Before you start, know two things:

- **Sign-up asks for payment details even on the free plan.** Cloudflare says "you will not be charged". [Cloudflare setup](https://developers.cloudflare.com/cloudflare-one/setup/).
- **Publishing an app needs a domain on Cloudflare.** "Before you publish an application through your tunnel, you must add a website to Cloudflare." [Cloudflare](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/). Free test tunnels exist without a domain, but Cloudflare says they are "for testing and development" only. [Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/).

### Step 1: filter DNS for your devices (Gateway)

Gateway lets you "control which websites and services your users can reach by inspecting their DNS queries". Turn on the security categories, such as malware, phishing, scam, and spyware. Point a router at your Gateway DNS address, or install the device client so it follows the device everywhere. [Gateway DNS policies](https://developers.cloudflare.com/cloudflare-one/policies/gateway/dns-policies/), [categories](https://developers.cloudflare.com/cloudflare-one/policies/gateway/domain-categories/).

If you only want filtering for a family, the account-free [1.1.1.1 for Families](https://one.one.one.one/family/) or [Quad9](https://www.quad9.net/) is simpler. See [free tools](free-tools.md).

### Step 2: connect an app without opening a port (Tunnel)

Install the small `cloudflared` connector on a computer inside your network. It "initiates an outbound connection through your firewall", so you can close every inbound port and it still works, even "without a publicly routable IP address". [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/).

### Step 3: put a sign-in check in front of it (Access)

**Do this before you share the link.** A tunnel with no Access rule is public. Cloudflare's own guide says: "Anyone on the Internet can now access the application at the specified hostname." [Cloudflare](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/).

1. Create an Access application for the hostname.
2. Add a rule that allows only named email addresses, or a group from your identity provider.
3. For sign-in, the simplest option is a one-time PIN sent to the person's email, "an alternative to integrating an identity provider". The PIN expires after 10 minutes. [One-time PIN](https://developers.cloudflare.com/cloudflare-one/identity/one-time-pin/). Better: connect Google, Microsoft Entra, or GitHub so two-step sign-in applies. [Identity providers](https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/).

### Step 4: enroll your devices (optional)

Install the Cloudflare One client (formerly called WARP), enter your team name, and sign in. [Cloudflare](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/manual-deployment/). Enrolled devices get Gateway filtering everywhere, and Access rules can require them. Cloudflare documents device posture checks. [Device posture](https://developers.cloudflare.com/cloudflare-one/identity/devices/). Which checks the free plan includes is not clearly listed, so test before you rely on one.

### What to watch

- **Cloudflare sees your traffic.** For proxied traffic, "TLS terminates at Cloudflare's global network", and Cloudflare makes a separate connection to your server. [Cloudflare](https://developers.cloudflare.com/dns/proxy-status/use-cases/). That is the trade for the protection. See [security versus privacy](security-vs-privacy.md).
- **The broker becomes the key to everything.** Protect the Cloudflare account itself with a passkey or a security key, and keep a second admin.
- **Logs on the free plan last a day.** That is enough to troubleshoot, not to investigate something you notice next week.
- **Keep the box running `cloudflared` patched,** and give it access only to the apps it publishes.

## Other options

| Option | Free tier | Notes |
| --- | --- | --- |
| [Tailscale](https://tailscale.com/pricing) | Personal plan: up to 6 users, unlimited devices | Built on WireGuard, and describes itself as "a Zero Trust identity-based connectivity platform". [Tailscale](https://tailscale.com/kb/1151/what-is-tailscale). The free plan is for personal, non-commercial use |
| [Microsoft Entra Private Access](https://learn.microsoft.com/entra/fundamentals/licensing) | None | Sold on its own or in the Microsoft Entra Suite, and needs Entra ID P1. A fit if you already run Microsoft 365. See the [Microsoft tenant example](microsoft-tenant-example.md) |

## Learn more

- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model)
- [Cloudflare: what is Zero Trust?](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/)
- Practice in a lab first: [learning labs](learning-labs.md).

See also: [home network](home-network.md), [device hardening](device-hardening.md), [encryption, keys, and your own PKI](encryption-and-pki.md), and [end-of-life software](end-of-life.md).

Back to the [README](../README.md).
