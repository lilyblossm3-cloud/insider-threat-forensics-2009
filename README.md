# 🔍 Insider Threat Forensics Investigation — 2009

> **Case:** Insider_Threat_01  
> **Analyst:** Sanchita Rani Roy  
> **Date:** 25 May 2026  
> **Status:** Preliminary Investigation  

---

## 📁 Repository Structure

```
insider-threat-forensics-2009/
│
├── 1_Evidence/          # Raw forensic image (.E01) — original USB evidence
├── 2_FTK_Outputs/       # FTK Imager acquisition report & hash verification
├── 3_Autopsy_Workspace/ # Autopsy case files, deleted file analysis, screenshots
└── 4_Report/            # Final investigation report (.docx and .pdf)
```

---

## 🧪 Case Summary

This repository documents a digital forensic investigation performed on a USB drive belonging to a suspect in an insider threat case. The evidence was acquired using **FTK Imager** and analyzed using **Autopsy 4.23.1**.

The investigation focused on recovering and analyzing **deleted files** from the file system, which revealed strong indicators of malicious activity.

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **FTK Imager** (AccessData) | Evidence acquisition — created bit-for-bit forensic image (.E01) |
| **Autopsy 4.23.1** | Forensic analysis — deleted file recovery and examination |

---

## 🔐 Evidence Integrity (Hash Verification)

The forensic image was verified using FTK Imager before and after acquisition to confirm the evidence was not tampered with.

| Hash Type | Value |
|-----------|-------|
| **MD5** | `e07f26954b23db1a44dfd28ecd717da9` |
| **SHA-1** | `5ac072fe65d67a9cc03e8003bdd4d609c1b79f64` |
| **Verify Result** | ✅ Match — evidence is untampered |
| **Bad Blocks** | ✅ None found |
| **Image File** | `terry-work-usb-2009-12-11.E01` |
| **Sector Count** | 4,096,000 |

> **Why hashing matters:** Hash values act as a digital fingerprint. If the MD5/SHA-1 computed at acquisition matches the stored hash, it legally proves the evidence was never modified — essential for court admissibility and chain of custody.

---

## 🚨 Key Findings

### 1. Keylogger Detected — CRITICAL
| Field | Detail |
|-------|--------|
| File | `xpadvancedkeylogger.exe` |
| Created | 2009-12-03 10:41:16 BDST |
| Last Accessed | 2009-12-07 01:00:00 BDST |
| Status | Deleted |

A keylogger silently records every keystroke — used to steal passwords and sensitive data. The file was deleted to hide evidence but was successfully recovered.

### 2. Obfuscated Executable
- `_54402.EXE` — deleted Windows executable with a randomized numeric name, a common malware evasion technique.

### 3. Suspicious File Cluster (Nov 20, 2009)
- Five numeric-named files (`_461531_`, `_604468_`, `_078421_`, `_452781_`, `_189812_`) created in rapid succession — consistent with malware dropping staging/marker files.

### 4. Temporary Index File Cluster (Nov 17, 2009)
- Multiple `tmp.0.cmpt.*` files created at the exact same timestamp — warrants further investigation.

---

## 📅 Incident Timeline

| Date & Time | Event |
|-------------|-------|
| 2009-11-17 14:35:14 | Bulk creation of `tmp.0.cmpt.*` index files |
| 2009-11-20 11:31:36 | `_54402.EXE` created and deleted |
| 2009-11-20 11:49–12:33 | Five numeric-named files created in rapid succession |
| 2009-12-03 10:41:16 | `xpadvancedkeylogger.exe` installed on USB |
| 2009-12-07 01:00:00 | Keylogger last accessed before deletion |

---

## 📄 Report

The full investigation report (with screenshots and analysis) is available in the `4_Report/` folder in both `.docx` and `.pdf` formats.

---

## ⚠️ Disclaimer

This investigation was conducted for **educational/training purposes** as part of a digital forensics course.

The evidence image used in this project is a **publicly available training dataset** from [Digital Corpora](https://digitalcorpora.org/) — a free repository of forensic corpora maintained for research and education. No real individuals were harmed or investigated. All findings are based on a simulated insider threat scenario provided by Digital Corpora.

> 📌 Original case source: **Digital Corpora — Insider Threat scenario**  
> 🔗 https://digitalcorpora.org/corpora/scenarios/

---

## 🎓 Learning Outcome

This project demonstrates:
- Proper forensic evidence acquisition using FTK Imager
- Hash verification for evidence integrity (MD5 + SHA-1)
- Deleted file recovery and analysis using Autopsy
- Identification of malware artifacts (keylogger, obfuscated executables)
- Professional forensic report writing
