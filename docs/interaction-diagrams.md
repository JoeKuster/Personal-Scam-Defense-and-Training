# Interaction diagrams

How the layers work together in everyday situations. "Helper" is the trusted helper. "User" is the protected user.

## 1. A scam link is tapped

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
    else Domain is brand new
        DNS-->>Browser: Address returned
        Browser->>Def: Page request checked
        Def-->>User: Warning page, site blocked
    end
    User->>Helper: Screenshot of the message and the warning
    Helper-->>User: Thanks, it was a scam. Delete it and forward it to 7726
```

## 2. The user wants a new app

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

```mermaid
sequenceDiagram
    autonumber
    actor Scammer
    actor User
    participant Device
    participant Helper
    Scammer->>User: "Your computer is infected, install this support tool"
    User->>User: Checks the one-page guide: only my helper connects
    User-->>Scammer: Hangs up
    Scammer->>Device: (If the user tries) install AnyDesk or similar
    Device-->>User: Blocked: not an approved app, no admin rights
    User->>Helper: "Someone called about a virus"
    Helper-->>User: That was a scam. You did the right thing
```

## 4. A real remote-assist session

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

```mermaid
flowchart TD
    A["Device health check passes"] --> B["Back up photos, contacts, messages,<br/>passwords and 2FA tokens"]
    B --> C["Capture the app inventory<br/>and sort it into the allow-list"]
    C --> D["Remove the Google and Samsung accounts<br/>to avoid factory reset protection locks"]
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

```mermaid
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
