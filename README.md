<div align="center">

<img src="https://raw.githubusercontent.com/YoshikVPS/YoshikPing/main/photo_2026-02-07_07-40-29.jpg" width="220" style="border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.6);" alt="Yoshik Ping Official Logo" />

<br/><br/>

# ⚡️ Yoshik Ping v5.0 — Quantum Core

### Enterprise Cross-Border Network Telemetry & Deep Layer 4/7 Protocol Sentinel
**Serverless Monolithic GitHub Action • Microsoft Azure Edge Runners • Zero-File Dependency**

[![Release](https://img.shields.io/badge/Release-v5.0%20Quantum%20Core-blue?style=for-the-badge&logo=github)](https://github.com/YoshikVPS/YoshikPing/releases/latest)
[![Architecture](https://img.shields.io/badge/Architecture-Monolithic%20Single--File-success?style=for-the-badge&logo=yaml)](https://github.com/YoshikVPS/YoshikPing)
[![Engine](https://img.shields.io/badge/Engine-Python%203.10%20Inline-yellow?style=for-the-badge&logo=python)](https://python.org)
[![Cloud](https://img.shields.io/badge/Cloud-Azure%20Edge%20Runners-0078D4?style=for-the-badge&logo=microsoftazure)](https://github.com/YoshikVPS/YoshikPing/actions)
[![HTTP/3 Ready](https://img.shields.io/badge/HTTP%2F3-QUIC%20Enabled-8A2BE2?style=for-the-badge&logo=cloudflare)](#-protocol-inspection-matrix)
[![Telegram Channel](https://img.shields.io/badge/Telegram-@YoshikVPS-2CA5E0?style=for-the-badge&logo=telegram)](https://t.me/YoshikVPS)

<br/>

[![Fork Repository](https://img.shields.io/badge/⚡️_1--Click_Fork-Fork_Repo-orange?style=for-the-badge&logo=git&logoColor=white)](https://github.com/YoshikVPS/YoshikPing/fork)
[![Open Diagnostics](https://img.shields.io/badge/💬_Run_Diagnostics-Open_Issue-blueviolet?style=for-the-badge&logo=github)](https://github.com/YoshikVPS/YoshikPing/issues/new)
[![Download Latest ZIP](https://img.shields.io/badge/📦_Download_Release-Latest_ZIP-2ea44f?style=for-the-badge&logo=files&logoColor=white)](https://github.com/YoshikVPS/YoshikPing/releases/latest)

<br/>

🌐 **Language Selector:** **English (Current)** &nbsp;|&nbsp; **[🇮🇷 جهت مطالعه مستندات جامع به زبان فارسی کلیک کنید](README_FA.md)**

</div>

---

## 🏗 End-to-End Architectural Pipeline (v5.0 Quantum Flow)

The diagram below illustrates the end-to-end data lifecycle, from triggering ChatOps commands within Iran to high-precision edge cross-border probing and real-time multi-channel reporting:

```mermaid
flowchart LR
    subgraph Ingress ["1. Command Ingress"]
        direction TB
        A["🧑‍💻 Admin Operator<br/><b>Issue Comment ChatOps</b>"] -->|"GitHub Webhook"| B["🛡 Access Validator<br/><b>Secrets & Auth Gate</b>"]
    end

    subgraph CloudRunner ["2. Azure Cloud Edge Infrastructure"]
        direction TB
        B -->|"Authorized Execution"| C["☁️ Ubuntu Azure Runner<br/><b>Outside Iran Borders</b>"]
        C --> D["⚙️ Yoshik Quantum Engine<br/><b>Monolithic Inline Python</b>"]
    end

    subgraph Probing ["3. Deep Layer 4 & 7 Probes"]
        direction TB
        D --> P1["🔌 Layer 4: TCP<br/><b>3-Way Handshake</b>"]
        D --> P2["⚡️ Layer 4: UDP<br/><b>Active Datagram Check</b>"]
        D --> P3["🌐 Layer 7: HTTP/1.1<br/><b>Cleartext & TLS 1.3</b>"]
        D --> P4["🚀 Layer 7: HTTP/2<br/><b>ALPN Multiplexing</b>"]
        D --> P5["🛡 Layer 7: HTTP/3<br/><b>QUIC Initial Probe</b>"]
    end

    subgraph Destination ["4. Edge Targets & Borders"]
        direction TB
        P1 & P2 & P3 & P4 & P5 -->|"Cross-Border Telemetry"| E["🎯 Destination Targets<br/><b>IPs, CDNs & Edge Nodes</b>"]
        E -->|"Real RTT & Drop Rate"| F["📊 Quantum Telemetry Aggregator<br/><b>High-Precision Timers</b>"]
    end

    subgraph Egress ["5. Multi-Channel Egress"]
        direction TB
        F --> O1["💬 Issue Dashboard<br/><b>Comprehensive Markdown Table</b>"]
        F --> O2["📁 Repository Storage<br/><b>ping/*.txt Log Archive</b>"]
        F --> O3["📢 Telegram Dispatch<br/><b>Expandable Quote & TXT Doc</b>"]
    end

    Ingress --> CloudRunner
    CloudRunner --> Probing
    Probing --> Destination
    Destination --> Egress

    style Ingress fill:#1e1e2e,stroke:#cba6f7,stroke-width:2px,color:#fff
    style CloudRunner fill:#181825,stroke:#89b4fa,stroke-width:2px,color:#fff
    style Probing fill:#11111b,stroke:#f9e2af,stroke-width:2px,color:#fff
    style Destination fill:#181825,stroke:#f38ba8,stroke-width:2px,color:#fff
    style Egress fill:#1e1e2e,stroke:#a6e3a1,stroke-width:2px,color:#fff
```

---

## 🚀 Key Evolutionary Features in Version 5.0

- **Unified Monolithic Architecture (Zero-File Dependency):** The entire Python network engine is embedded directly inline inside the GitHub Actions workflow (`.github/workflows/yoshik_ping.yml`). No secondary scripts or loose repository files required.
- **True UDP Drop Detection (Zero False Positives):** Eradicated the legacy 2200ms socket timeout estimation bug. Inactive UDP targets are strictly tagged as `TIMEOUT` instead of falsely reporting 100% reachability.
- **Dual Timestamping with Tehran Timezone:** All outputs (Telegram, Issue comments, and repository logs) strictly distinguish between test start and completion:
  `🟢 Start Time: HH:MM:SS | 🔴 End Time: HH:MM:SS (Tehran Standard Time)`.
- **Smart Telegram Buffer & Truncation Guard:** Automatically adapts to Telegram’s 4096-character limit by grouping targets inside `<blockquote expandable>` at a safe ~3100 character threshold, gracefully slicing over-sized single targets and automatically attaching the complete raw `.txt` log file via `sendDocument`.
- **Socket Descriptor Leak Prevention:** All network probe sockets (`TCP`, `UDP`, `H2`, `H3`) are strictly closed via `try ... finally` blocks, preventing OS-level descriptor exhaustion (`Errno 24: Too many open files`) during continuous 59-minute stress sweeps.
- **Auto-Retrying Git Push:** Built-in 5-attempt retry loop with `git pull --rebase` prevents workflow race conditions and concurrency conflicts.

---

## 🔬 Protocol Inspection Matrix

| Protocol Token | Network Layer | Validation & Socket Handshake Methodology | Verified Healthy State (UP) | Identified Impairment (DOWN) |
| :---: | :---: | :--- | :--- | :--- |
| **`tcp`** | **Layer 4** | Full OS 3-Way Handshake (`SYN ➔ SYN/ACK ➔ ACK`) with precise timer | Socket connection established under 2.8s | Port closed, dropped SYN packets, or RST injection |
| **`udp`** | **Layer 4** | Active datagram exchange; validates real packet return (DNS on port 53) | Valid datagram reply received | **Zero False-Positive:** Drops tagged as TIMEOUT |
| **`http`** / **`http:h1`** | **Layer 7** | Cleartext HTTP request using standard GET method | Valid HTTP response headers received | Port closed, routing block, or connection reset |
| **`https`** / **`https:h1`** | **Layer 7** | TLS 1.3 Cryptographic Handshake & HTTP GET request | Valid SSL handshake & HTTP response code | SNI filtering, certificate spoofing, or timeout |
| **`https:h2`** | **Layer 7** | TLS negotiation with ALPN protocol extension matching `h2` | Multiplexed ALPN session verified | ALPN stripping, TLS block, or HTTP/2 unsupported |
| **`https:h3`** / **`http:h3`** | **Layer 7** | Crafted binary QUIC Initial Packet injected over UDP datagram | Valid QUIC cryptographic initial response | UDP blocking, QUIC protocol drop at border firewall |

> **📌 Protocol Syntax Hint:** Specify sub-protocols with a colon (`:`):
> ```text
> https:h1        -> TLS + HTTP/1.1
> https:h2        -> TLS + HTTP/2 ALPN
> https:h3        -> UDP + QUIC Handshake
> https:h1,h2,h3  -> Evaluates all modern web layers simultaneously
> ```

---

## 💬 ChatOps Command Reference

All operations are managed via GitHub Issue comments:

### 1. Cross-Border Deep Ping (`/ping`)

Monitors up to 1000+ targets simultaneously across various ports and protocols:

```text
/ping 1.1.1.1:443(tcp),53(udp) cloudflare.com:443(https:h1,h2,h3) (تایم)-2 @YoshikVPSBOT
```

- **Continuous Duration:** Use `(تایم)-<minutes>` (e.g. `(تایم)-5` for 5 minutes of continuous monitoring).
- **Pure IP Output for Scripts:** Append `-txt` to generate a plain IP-only list: `(تایم)-1-txt`.
- **Telegram Publishing:** Include `@YoshikVPSBOT` to dispatch the report to your Telegram channel.

### 2. Smart Release Archiver (`بایگانی`)

Compresses all source files into a timestamped ZIP release with deduplication guards:

```text
بایگانی @YoshikVPSBOT
```

### 3. Repository & Actions Maintenance

| Comment Command | Operational Behavior |
| :--- | :--- |
| **`اکشنز-پاک`** | Instantly purges historical workflow run logs to maintain a clean repository. |
| **`پاکسازی`** | Initiates a 2-step verification prompt (reply with "بله" within 60s) to clear the `ping/` archive. |

---

## ⚙️ 1-Minute Quick Start Guide

1. **Fork this repository:** Click the **Fork** button at the top right of this page.
2. **Enable Workflow Permissions:** Navigate to **Settings ➔ Actions ➔ General**, locate **Workflow permissions**, select **Read and write permissions**, and click **Save**.
3. **Configure Secrets:** Under **Settings ➔ Secrets and variables ➔ Actions**, add:

   | Secret Identifier | Requirement | Functional Purpose |
   | :--- | :---: | :--- |
   | `ADMIN_USERNAME` | Optional | Your GitHub handle to enforce strict command authorization. |
   | `TELEGRAM_BOT_TOKEN` | Required for Telegram | Bot API token generated via Telegram BotFather. |
   | `TELEGRAM_CHANNEL_ID` | Required for Telegram | Target Telegram Channel handle or ID (e.g. `@YoshikVPS`). |

4. **Launch Diagnostics:** Open a new **Issue** in your repository and post any of the ChatOps commands above.

---

```text
================================================================================
           📡 YOSHIK VPS CLOUD NETWORK TELEMETRY SENTINEL
================================================================================
```

| 👨‍💻 System Architect | 🌐 Organization | 🛡 Core License | ⚡️ Engine Status |
| :---: | :---: | :---: | :---: |
| [**YoshikVPS**](https://github.com/YoshikVPS) | **Yoshik VPS Network Lab** | **MIT Open Source** | **v5.0 Quantum Ready** |
