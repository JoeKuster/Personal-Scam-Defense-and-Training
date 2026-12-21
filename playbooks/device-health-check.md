# Playbook: device health check (go / no-go)

![Decide whether a device is safe to keep, fix, or replace.](../assets/headers/playbooks-device-health-check.svg)

Checked December 2026.

Run this before spending money on anything else. A device that no longer gets security updates stays exploitable whatever you put on top of it.

## Steps

**Android**

1. Settings > About phone: write down the model number.
2. Settings > About phone > Software information: write down the Android version and the security patch level. The security patch level is the date of the last security update. Menu names differ by phone maker. If you cannot find it, search Settings for "security update."
3. Look up the model on the maker's security update page (for Samsung: security.samsungmobile.com) and note whether it is still on a monthly, quarterly or biannual schedule.
4. Confirm the official app store is present and at least 4 GB of storage is free.

**iPhone and iPad:** Settings > General > About: note the iOS version, then check that the version still receives security updates.

**Windows:** Settings > System > About: note the edition and version, then check that version is still in support.

**Mac:** Apple menu > About This Mac: note the macOS version, then check that it still receives security updates.

**Where to check support dates:** type the device or system name into [endoflife.date](https://endoflife.date/). More maker pages are in [free tools](../docs/free-tools.md#check-whether-a-device-is-still-supported).

**Router and smart devices:** check these too. A router past its end-of-support date is replaced first. See [devices that no longer get updates](../docs/home-network.md#devices-that-no-longer-get-updates).

## Decision

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#11111f','primaryTextColor':'#e8e8f5','primaryBorderColor':'#5ab3ff','lineColor':'#9664ff','secondaryColor':'#1a1a2e','tertiaryColor':'#050510','edgeLabelBackground':'#11111f','clusterBkg':'#050510','clusterBorder':'#9664ff','titleColor':'#5ab3ff','fontFamily':'Inter, Segoe UI, system-ui, sans-serif'}}}%%
flowchart TD
    A["Device found"] --> B{"Still on the maker's<br/>security update list?"}
    B -- No --> X["No-go: replace or retire"]
    B -- Yes --> C{"Security patch<br/>older than 12 months?"}
    C -- Yes --> X
    C -- No --> D{"Patch 6 to 12 months old,<br/>or update support ends<br/>within 12 months?"}
    D -- Yes --> E["Go, with a replacement date<br/>in the budget"]
    D -- No --> F["Go"]
```

| Check | Go | No-go |
| --- | --- | --- |
| Update status | Still listed for security updates | Dropped from the list |
| Security patch level | Within the last 6 months | Older than 12 months |
| Android version (for managed mode) | 12 or later preferred; 10 is the minimum for Microsoft Defender and Intune fully managed | Below 10 |

A no-go result is not an emergency today. It means: plan a replacement, and until then do not use this device for banking or shopping. A refurbished phone that still gets updates is a low-cost option.

## For helpers: buying time on an old Android phone

These buy time while you budget for a replacement. None of them make an unpatched OS safe.

1. Tighten the app allow-list to essentials only. Most compromises arrive as apps, not OS exploits.
2. Keep the parts that still update current: Google Play system updates, WebView and the browser keep getting patched through the store.
3. Rely on filtering DNS and web protection to block malicious links before they reach the old OS.
4. Turn off NFC and nearby sharing, block USB data transfer, keep unknown sources and developer options blocked.
5. Keep banking and shopping on a patched computer instead of the old phone.
6. Set a minimum patch level in the compliance policy so the device shows as non-compliant, and set a hard replacement date.

## Choosing a replacement

- Prefer phones with long published update commitments. Recent Google Pixel models and many current Samsung models promise several years of OS and security updates. Check the exact window for the model you buy.
- A certified refurbished previous-generation model keeps most of that window for less money.
- Avoid custom operating systems for protected users. They are often not supported by device management and change the day-to-day experience.

Passed? Go on to [Tier 0](../docs/tier-0-foundation.md).
Back to the [README](../README.md).
