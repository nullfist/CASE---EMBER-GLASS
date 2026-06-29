# Case Operation Ember Glass — Master Investigation Phase 2 (Comprehensive Assessment)

This document contains a comprehensive set of investigative questions spanning all generated raw evidence artifacts for **Operation Ember Glass**. To successfully complete the case, you must analyze and cross-reference the logs across the entire directory structure.

---

## ❓ Master Phase 2 Investigative Questions

### 1. Timeline & Victim Profile
1. **Estimated TOD Window:** What is the estimated time window of death based on Henssge's nomogram, stomach contents, and rigor mortis?
2. **First Responder Details:** Who first discovered the body, what was their relation to the victim, and at what exact time did they call emergency services?
3. **Pre-Death Activity:** According to the victim's Google Location history and Wi-Fi logs, what time did the victim return home on the evening of June 14, 2026?

### 2. Network & Router Log Analysis
4. **Intruder Device Detection:** What is the MAC address, hostname, and allocated IP address of the unknown wireless client (`UNKNOWN-DEVICE`) that connected to the victim's Wi-Fi router on the night of the incident?
5. **Intruder Session Window:** What was the exact connection window (Association to Disassociation/DHCP release) for this unknown device?
6. **DNS Reconnaissance:** List the DNS queries made by the intruder IP (`192.168.1.45`) during their connection window. Which domains suggest they were targeting financial/crypto infrastructure and cloud backups?
7. **RDP Configuration:** What protocol/service event log entry on the router at `20:05:12` shows how the remote access connection was established to `SIDDHARTH-PC`?

### 3. Windows & Host Forensics
8. **RDP Authentication:**
   - At what time did a Remote Interactive (Logon Type 10) session logon successfully to `SIDDHARTH-PC`?
   - What IP address initiated this session?
   - How does this IP relate to the DHCP leases?
9. **Interactive System Lock:** At what time was the workstation manually locked, and does this suggest the local user was present or the session was terminated?
10. **Command Execution & File Access:**
    - What executable command-line arguments were captured by Sysmon/Security logs at `14:00:23` and `14:02:47`?
    - What files were targeted, and what was the destination drive (`F:\`)?
11. **Administrative Reconnaissance:** What administrative utilities (`whoami`, `ipconfig`, `net`) were run from the RDP session starting at `15:30:05`?
12. **PowerShell Archiving & Exfiltration:**
    - Detail the exact PowerShell command used to archive the financial documents folder.
    - Where was the archive file written locally, and where was it copied?
    - At what time did the user execute a command to clean up/delete the archive file from the local `C:\Temp` directory?
13. **Targeted Deletions:**
    - What files were deleted on the victim's PC at `19:22:15`?
    - Which process/executable was utilized to delete them?

### 4. Browser & OSINT Artifacts
14. **Fraud & Whistleblower Research:**
    - List the search terms the victim queried in Google Chrome between `18:30` and `18:34` on the evening of June 14, 2026.
    - What official government agency portal did the victim visit immediately after these searches?
    - What PDFs did the victim download during this browsing session?
15. **Crypto Wallet Tracing:**
    - What wallet address did the victim search on Etherscan at `19:10:05`?
    - What transaction hash did they review at `19:12:15`?
16. **Embezzlement Disclosures:** Based on the victim's Reddit posts as `u/tech_ninja_95`, what specific financial misconduct was he planning to report to the board on Monday, and what precautions did he take regarding the evidence?

### 5. Financial & Blockchain Ledgers
17. **Embezzlement Transaction:**
    - Identify the Ethereum transaction value, sender address, and receiver address at `19:12:15` on June 14, 2026.
    - Based on the victim's local notes file, who is the authorized controller of the origin wallet?
18. **Asset Securing:** What transaction occurred at `19:28:10` from the victim's wallet, and what was its destination?

### 6. CCTV & Physical Evidence Alignment
19. **Visitor 1 Timeline:**
    - Describe the appearance, entrance time, and exit time of the pedestrian in the dark hoodie (Visitor 1).
    - What item was this visitor carrying in their hand upon exiting?
20. **Visitor 2 Timeline:**
    - Identify the vehicle, entry time, and exit time of the second visitor, Vikram Sinha (Visitor 2).
21. **Device-to-Visitor Correlation:**
    - Compare the connection/disassociation window of the unknown device (`D4:3A:2C:99:A1:EE`) on the router to the physical timelines of Visitor 1 and Visitor 2.
    - Which visitor carried the device that connected to the local Wi-Fi?
22. **The Bluetooth Link:** What device did the victim's phone pair with via Bluetooth at `20:11:05`, and how does its MAC address relate to the network/router logs?
23. **Weapon Characterization:** What are the physical dimensions and type of the weapon estimated by the forensic pathologist? Does it match any item recovered from the crime scene?
24. **Luminol & Physical Traces:** What forensic trace was found on the second glass tumbler (`EV-2026-0614-0016`) in the kitchen sink, and what does this suggest about the suspect's clean-up actions?

---

## 📥 Submission Instructions

Provide a detailed write-up addressing each of the questions above. Use absolute file path references to justify your conclusions. I will review your submission and evaluate your performance.
