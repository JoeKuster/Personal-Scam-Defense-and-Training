# Interaction diagrams

![Step-by-step pictures of how each layer stops a scam.](../assets/headers/docs-interaction-diagrams.svg)

Checked December 2026.

How the layers work together in everyday situations. "Helper" is the trusted helper. "User" is the protected user.

Product names in these diagrams come from the Microsoft worked example. Other platforms use other names. See [alternatives](alternatives.md#translating-the-worked-example).

## 1. A scam link is tapped

In words: a scam text arrives, and the user taps the link anyway. Filtering DNS may block the address. If not, web protection may show a warning. If neither knows the site yet, the fake page loads, but the password manager does not offer to fill it, so the user stops. The user sends the helper a screenshot. The helper confirms it was a scam and asks the user to report it (forward to 7726 where the carrier supports it, see [reporting](reporting.md)) and delete it.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Msg as Messaging app
    participant Browser
    participant DNS as Filtering DNS
    participant Def as Defender web protection
    participant Helper
    Msg->>User: "Your package is held, pay the fee here"
    Msg-->>User: Scam warning shown (if message protection catches it)
    User->>Browser: Taps the link anyway
    Browser->>DNS: Look up the scam domain
    alt Domain is on a block list
        DNS-->>Browser: Blocked
        Browser-->>User: Block page instead of the scam site
    else Web protection knows the site
        DNS-->>Browser: Address returned
        Browser->>Def: Page request checked
        Def-->>User: Warning page, site blocked
    else Neither filter knows the site yet
        Browser-->>User: The fake page loads
        User->>User: Password manager does not offer to fill, so the user stops
    end
    User->>Helper: Screenshot of the message and the warning
    Helper-->>User: Thanks, it was a scam. Forward it to 7726, then delete it
```

## 2. The user wants a new app

In words: the app is not in the managed store, so the user asks the helper. The helper checks the publisher, reviews, permissions, and ads. A safe app is approved in Intune and appears in the store. A risky one is declined with a safer option.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Store as Managed app store
    participant Helper
    participant MDM as Intune
    User->>Store: Looks for the app
    Store-->>User: Not listed (approved apps only)
    User->>Helper: Can I get this app?
    Helper->>Helper: Check publisher, reviews, permissions, ads
    alt Safe and useful
        Helper->>MDM: Approve in Managed Google Play, sync, assign as Available
        MDM-->>Store: App appears
        Store-->>User: App installs
    else Risky
        Helper-->>User: Not this one, here is a safer option
    end
```

## 3. Someone calls about a "virus"

In words: a caller says the computer is infected and asks the user to install a support tool. The user remembers that only the helper connects, and hangs up. If the user tries to install the tool anyway, the device blocks it because it is not an approved app and the user is not an administrator. The user tells the helper, who confirms it was a scam.

```mermaid
sequenceDiagram
    autonumber
    actor Scammer
    actor User
    participant Device
    participant Helper
    Scammer->>User: "Your computer is infected, install this support tool"
    User->>User: Checks the one-page guide: only my helper connects
    alt User follows the rule
        User-->>Scammer: Hangs up
    else User tries to install the tool
        User->>Device: Tries to install a remote tool
        Device-->>User: Blocked: not an approved app, no admin rights
        User-->>Scammer: Hangs up
    end
    User->>Helper: "Someone called about a virus"
    Helper-->>User: That was a scam. You did the right thing
```

## 4. A real remote-assist session

In words: the user contacts the helper first. The helper asks the user to open the approved remote tool. The user reads out the session ID and one-time code, allows screen sharing, and watches while the helper fixes the problem and ends the session. There is no permanent password and no unattended access.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Tool as Approved remote tool
    actor Helper
    User->>Helper: Texts or calls first: I need help
    Helper-->>User: Please open the remote tool
    User->>Tool: Opens it, reads the session ID and one-time code to the helper
    Helper->>Tool: Connects with the ID and code
    Tool-->>User: Asks permission to share the screen
    User->>Tool: Allows
    Helper->>Tool: Fixes the problem while the user watches
    Helper->>Tool: Ends the session
    Note over User,Helper: No permanent password, no unattended access
```

## 5. Enrolling a phone in managed mode

In words, in order: pass the device health check; back up everything; record the apps; prove accounts work without this phone and remove its accounts; factory reset; scan the enrollment QR code; the helper signs in and sets the PIN with the user; required apps install; add the user's account and restore data; run the tests. If any test fails, fix it and test again before handing the phone back and revoking the enrollment token.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#11111f','primaryTextColor':'#e8e8f5','primaryBorderColor':'#5ab3ff','lineColor':'#9664ff','secondaryColor':'#1a1a2e','tertiaryColor':'#050510','edgeLabelBackground':'#11111f','clusterBkg':'#050510','clusterBorder':'#9664ff','titleColor':'#5ab3ff','fontFamily':'Inter, Segoe UI, system-ui, sans-serif'}}}%%
flowchart TD
    A["Device health check passes"] --> B["Back up photos, contacts, messages,<br/>passwords and authenticator codes"]
    B --> C["Capture the app inventory<br/>and sort it into the allow-list"]
    C --> D["Prove account sign-in works without this phone,<br/>then remove the Google and maker accounts"]
    D --> E["Factory reset"]
    E --> F["Scan the enrollment QR code<br/>at the welcome screen"]
    F --> G["Helper signs in with the background account,<br/>registers MFA, sets the PIN with the user"]
    G --> H["Required apps install, Defender onboards"]
    H --> I["Add the user's Google account,<br/>restore photos, contacts and messages"]
    I --> J["Run the verification tests"]
    J --> K{"All pass?"}
    K -- Yes --> L["Hand back the phone,<br/>revoke the enrollment token"]
    K -- No --> M["Fix and retest before handing back"]
    M --> J
```

## 6. How the layers stack on one device

In words: the people layer (the trusted-helper rule, training, the printed guide) sits on top of the app layer (approved apps, one safe browser, a password manager), the network layer (filtering DNS, web protection), and the device and account layers below them. Each layer catches some of what the others miss.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#11111f','primaryTextColor':'#e8e8f5','primaryBorderColor':'#5ab3ff','lineColor':'#9664ff','secondaryColor':'#1a1a2e','tertiaryColor':'#050510','edgeLabelBackground':'#11111f','clusterBkg':'#050510','clusterBorder':'#9664ff','titleColor':'#5ab3ff','fontFamily':'Inter, Segoe UI, system-ui, sans-serif'}}}%%
flowchart TB
    subgraph People["People layer"]
        R1["Trusted-helper rule"]
        R2["Monthly training"]
        R3["Printed one-page guide"]
    end
    subgraph Apps["App layer"]
        A1["Approved apps only"]
        A2["One safe browser"]
        A3["Password manager"]
    end
    subgraph Net["Network layer"]
        N1["Filtering DNS"]
        N2["Defender web and network protection"]
    end
    subgraph Device["Device layer"]
        D1["Supported OS with updates"]
        D2["Screen lock and encryption"]
        D3["Remote lock and wipe"]
    end
    subgraph Identity["Identity layer"]
        I1["MFA on key accounts"]
        I2["Account recovery set"]
    end
    People --> Apps --> Net --> Device --> Identity
```

Back to the [README](../README.md).
