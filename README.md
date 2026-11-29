# SENTINEL-OPS // SOC & AI Phishing Triage Simulator

An interactive, single-file browser simulation game designed for practicing Tier-1 Security Operations Center (SOC) alert triage and AI-crafted phishing email investigation under real-time SLA pressure.

---

## Overview

**SENTINEL-OPS** puts you in the seat of a SOC Analyst defending an enterprise network against modern social engineering and active intrusions. Styled with a phosphor-green hacker terminal aesthetic and toggleable CRT scanlines, the simulator runs completely offline in any modern web browser with zero external dependencies.

### Key Features
- **Zero-Dependency Single-File Architecture:** Pure HTML, CSS, and vanilla JavaScript—runs directly via GitHub Pages or locally without frameworks, CDNs, or backend servers.
- **Two Dedicated Game Modes:**
  1. **Phishing Lab:** Analyze AI-generated phishing lures vs. legitimate corporate emails using multi-tab forensic telemetry and a confidence-weighted 3-button decision system.
  2. **Alert Triage:** Investigate live SIEM alerts with countdown SLAs, Sysmon logs, process execution trees, and built-in enrichment tools.
- **Retro Terminal Aesthetic:** Deep phosphor-green display (`CRT: On/Off` toggle) and synthesized Web Audio API sound effects (`SFX: On/Off` toggle) with zero external audio files.

---

## Game Modes & Mechanics

### 1. Phishing Lab
Inspect incoming emails across three forensic tabs before the timer runs out:
- **Message:** Review sender display names, reply-to addresses, body copy, and embedded links.
- **Headers:** Inspect SMTP routing and authentication results (**SPF**, **DKIM**, and **DMARC** alignment).
- **Link & AI Check:** Analyze destination domains (typosquatting, reverse proxies), SSL/infrastructure notes, and LLM-generation indicators.

#### Confidence-Weighted Decision Matrix
| Decision | True Phishing Email | Legitimate Email | Streak Effect |
| :--- | :--- | :--- | :--- |
| **100% Phishing** | **+250 pts** (+ speed & streak multiplier) | **-150 pts** (False Positive penalty) | Increments on hit / Resets on miss |
| **100% Legitimate** | **-200 pts** (Breach penalty) | **+250 pts** (+ speed & streak multiplier) | Increments on hit / Resets on miss |
| **Just Guessing** | **+50 pts** (Safe hedge credit) | **+50 pts** (Safe hedge credit) | Preserves current streak |

- **Speed Bonus:** Submitting a confident, accurate verdict with more than 15 seconds remaining awards an extra **+50 pts**.
- **Streak Multiplier:** Consecutive accurate verdicts scale your score multiplier (`1.0x + 0.25x` per streak).

---

### 2. Alert Triage (SIEM Queue)
Monitor incoming security alerts categorized by severity (`CRIT`, `HIGH`, `MED`, `LOW`) and resolve them before their SLA timers expire:
- **Investigation Workspace:** Inspect MITRE ATT&CK mappings, parent-child process execution trees, affected host/user context, and raw Sysmon Event logs.
- **Built-in Enrichment Tools:**
  - **CyberChef-Lite Decoder:** Decode Base64, PowerShell UTF-16LE `-EncodedCommand` payloads, Hex strings, and URL encodings directly in the workspace.
  - **IOC Threat Intel & Change Board:** Cross-reference suspicious IPs/hashes and verify authorized IT change control windows (e.g., `CHG-8819`, `CHG-8824`).
- **Triage Actions:** **Isolate Host / Revise IAM** (`+300 pts` on true incidents) or **Dismiss (Authorized / FP)** (`+300 pts` on legitimate administrative activity).

---

## Scenario Coverage

### Phishing Lab Scenarios
- **Evilginx2 DocuSign AiTM:** Typosquatted reverse-proxy session harvesting (`d0cusign-auth.com`).
- **AI BEC Wire Fraud:** Executive impersonation targeting finance teams via lookalike domains.
- **HR PTO Credential Harvester:** Urgency-driven credential phishing portals.
- **QR Quishing & OAuth Lures:** Off-domain MFA resets and malicious OAuth app permission requests.
- **Legitimate Baseline Traffic:** Internal HR open enrollment notices, approved IT Change Control alerts, and signed GitHub Dependabot advisories.

### Alert Triage Scenarios
- **Encoded PowerShell Macro (`T1059.001`):** `winword.exe` spawning obfuscated PowerShell payloads.
- **Impossible Travel (`T1078`):** Concurrent executive logins from geographically impossible locations.
- **LSASS Credential Dumping (`T1003.001`):** Unauthorized memory access against `lsass.exe`.
- **Shadow IT P2P (`T1567`):** High-volume outbound torrent traffic on corporate workstations.
- **Authorized Activity (False Positives):** Scheduled Nessus vulnerability scans and signed Microsoft Intune maintenance scripts.

---

## Quick Start & Deployment

### Play Live via GitHub Pages
1. Fork or clone this repository (or ensure the main HTML file is named `index.html` in the root directory).
2. Navigate to **Settings → Pages** in your GitHub repository.
3. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
4. Open your published GitHub Pages URL (`https://<your-username>.github.io/<repo-name>/`) in any browser.

### Run Locally
1. Download `index.html` (or `soc_triage_simulator.html`).
2. Double-click the file to launch it directly in Chrome, Edge, Firefox, or Safari—no installation or local server required.

---

## Tech Stack
- **Frontend:** HTML5, CSS3 (Custom Phosphor-Green Terminal Theme & CRT Scanline Overlay)
- **Logic & Audio:** Vanilla JavaScript (ES6+), Web Audio API (Procedural 8-bit SFX Synthesizer)

---

## License
Open-source for educational, portfolio, and cybersecurity training use.
