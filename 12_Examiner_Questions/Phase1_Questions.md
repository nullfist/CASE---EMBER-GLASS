# Case Operation Ember Glass — Investigation Phase 1

This document outlines the initial questions and tools required to begin the investigation based on the raw evidence generated in `cases6/Operation_Ember_Glass/`.

---

## 🛠️ Recommended DFIR Tools

To analyze the provided artifacts, you should leverage the following standard forensic suites and utilities:

### 1. Windows Event Logs & Registry
* **EvtxECmd** / **Chainsaw** / **Hayabusa** — For parsing and searching `Security_evtx_export.csv` and `Sysmon_evtx_export.csv`.
* **Registry Explorer** (Eric Zimmerman's tools) — For registry hive parsing.

### 2. Browser Forensics
* **Hindsight** / **BrowsingHistoryView** / **DB Browser for SQLite** — For analyzing the Chrome history CSV and SQLite-equivalent tables.

### 3. Network & CCTV Logs
* Text Editors (VS Code, Notepad++) / Python Scripts — For parsing, sorting, and correlating timestamps between `Router_Syslogs.txt` and `CCTV_Security_Logs.txt`.

---

## ❓ Senior Analyst's Investigative Questions

Analyze the files in folders `01_Incident_Report` through `11_OSINT` and provide answers to the following questions:

1. **Estimated Time of Death (TOD):** What is the estimated time window of death based on the Medical Examiner's autopsy findings?
2. **First Contact at Scene:** Who was the first person to discover the victim's body? What time did they call dispatch?
3. **The RDP Session:**
   - At what time did a Remote Desktop (RDP) session connect to the victim's laptop (`SIDDHARTH-PC`)?
   - What IP address initiated this connection?
   - What command-line processes were spawned immediately after this remote login?
4. **The Wi-Fi Logins:**
   - What is the MAC address of the unknown device (`UNKNOWN-DEVICE`) that connected to the apartment's Wi-Fi router on the night of the incident?
   - What was its exact connection time window?
5. **The Suspicious Browser Searches:** Which search engine queries made on the victim's browser indicate a plan to document financial fraud?
6. **The Blockchain Audit Trail:**
   - What cryptocurrency transactions occurred between 19:00 and 19:30 on June 14, 2026?
   - Which wallets were involved, and what does the victim's notes file suggest about their owners?
7. **The CCTV Discrepancy:**
   - Review the entry and exit timestamps of the two main visitors to Flat 7C on June 14, 2026.
   - What are the connection/disassociation times of the unknown device on the router, and which visitor's timeline do they align with?
8. **The Deletions:** What files were deleted on the victim's PC at 19:22:15, and under what user context?

---

## 📥 Expected Submission Format

Provide your answers in a structured format. Do not guess; base every answer strictly on the logs provided in the case folder. Once submitted, I will evaluate your findings and unlock Phase 2 (the next batch of digital and physical forensic artifacts).
