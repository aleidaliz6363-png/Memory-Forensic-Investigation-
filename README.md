# Memory-Forensic-Investigation-
Digital Forensics and Incident Response 
**Course:** Digital Forensics and Incident Response  
**Program:** Cybersecurity Professional Bootcamp — University of Michigan  
**Author:** Aleidaliz Ramirez Perez  
**Date:** February 17, 2026  

---

## 📋 Overview

This project documents a full digital forensics investigation of a volatile memory image (`Emperor.vmem`) conducted as part of a hands-on incident response lab. Using the **Volatility Framework**, a suspicious PowerShell process was identified, plaintext credentials were carved from memory, and a hidden encrypted archive was decrypted and analyzed. The investigation concluded with the recovery of a cryptographic flag, confirming a complete and defensible forensic workflow.

**Skills demonstrated:**
- Volatile memory acquisition and analysis with Volatility Framework
- OS profile identification from memory images
- Process tree analysis and anomaly detection
- Memory dumping and string extraction
- Credential recovery from process memory
- Encrypted archive decryption (7-Zip)
- File obfuscation detection (DOCX masquerading as ZIP)
- Cryptographic hash generation (MD5) for evidence verification
- Chain of custody documentation

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Volatility Framework (`vol.py`) | Memory image analysis and process inspection |
| `strings` + `grep` | Extracting readable text from binary memory dumps |
| 7-Zip (`7z`) | Decrypting and extracting password-protected archives |
| `md5sum` | Generating cryptographic hash for final flag verification |
| Linux CLI (Ubuntu) | Environment for all forensic commands |

---

## 🎯 Objectives

- Identify the correct memory profile for the target Windows system
- Detect anomalous processes using process tree analysis
- Carve plaintext credentials from a suspicious PowerShell process memory dump
- Decrypt a password-protected archive and investigate its contents
- Identify file obfuscation techniques used to hide malicious artifacts
- Recover and verify the final flag using cryptographic hashing

---

## 🔬 Step-by-Step Investigation

### Step 1 — Identify the Memory Profile

```bash
vol.py -f Emperor.vmem imageinfo
```

**Result:** Profile identified as `Win10x64_17134`

> 💡 The memory profile must match the target OS version and architecture. Using the wrong profile will produce incorrect or empty results. All subsequent commands use this profile.

---

### Step 2 — List Running Processes

```bash
vol.py -f Emperor.vmem --profile=Win10x64_17134 pstree
```

**Finding:** A `powershell.exe` instance was identified in the process tree and flagged for further investigation due to its frequent use in automated credential harvesting and "living-off-the-land" (LotL) attacks.

> 💡 Reviewing parent-child process relationships in `pstree` is critical — a PowerShell process spawned by an unexpected parent (e.g., a Word document or browser) is a major red flag.

---

### Step 3 — Dump PowerShell's Memory

```bash
vol.py -f Emperor.vmem --profile=Win10x64_17134 memdump -p 5496 --dump-dir .
```

> Replace `5496` with the actual PID identified in Step 2. This creates a file named `5496.dmp` in the current directory.

---

### Step 4 — Search for Credentials and Artifacts

```bash
strings 5496.dmp | grep -i "password\|gift\|7z"
```

**Outcome:** A plaintext password and references to a `gift.7z` archive were recovered directly from the process memory space.

> 💡 Plaintext credentials in memory are a classic indicator of credential harvesting activity. This technique exploits the fact that PowerShell often holds decrypted secrets in memory during execution.

---

### Step 5 — Decrypt and Extract the Archive

```bash
7z x gift.7z
```

Entered the recovered password when prompted.

**Result:** Extracted a file named `suspicious.docx`

---

### Step 6 — Identify File Obfuscation

```bash
mv suspicious.docx suspicious.zip
```

> 💡 The `.docx` extension was a deliberate obfuscation technique. DOCX files are ZIP containers — renaming the file reveals its true internal structure for deeper inspection.

---

### Step 7 — List the Archive Contents

```bash
7z l suspicious.zip
```

**Finding:** `secrets.txt` was located hidden within the internal folder structure of the archive.

---

### Step 8 — Extract the Hidden File

```bash
7z e suspicious.zip secrets.txt
```

> If the file is inside a subfolder, specify the full internal path shown in Step 7.

---

### Step 9 — Generate the Flag

```bash
md5sum secrets.txt
```

**Final Flag (MD5):** `0f235385d25ade312a2d151a2cc43865`

The MD5 hash serves as cryptographic verification of the recovered evidence, confirming the integrity of the file and completing the chain of custody.

---

## 📄 Executive Summary

This forensic investigation of `Emperor.vmem` successfully identified indicators of unauthorized credential theft and potential data exfiltration. The Volatility Framework was used to profile the memory image, triage running processes, and isolate a suspicious PowerShell process. Memory carving and string analysis recovered plaintext credentials, which were used to decrypt an obfuscated archive. A hidden text file was extracted and verified through cryptographic hashing, confirming a complete and defensible forensic workflow.

---

## 📊 Artifact Analysis Summary

| Phase | Action | Observation |
|-------|--------|-------------|
| Image Identification | `vol.py imageinfo` | Profile: `Win10x64_17134` |
| Process Triage | `pstree` | Suspicious `powershell.exe` flagged |
| Memory Carving | `memdump` + `strings` + `grep` | Plaintext password and `gift.7z` reference recovered |
| Archive Decryption | `7z x gift.7z` | Extracted `suspicious.docx` |
| Obfuscation Detection | Renamed `.docx` → `.zip` | Revealed hidden container structure |
| Deep Inspection | `7z l suspicious.zip` | Located `secrets.txt` inside archive |
| Evidence Extraction | `7z e suspicious.zip secrets.txt` | Successfully isolated target file |
| Flag Verification | `md5sum secrets.txt` | `0f235385d25ade312a2d151a2cc43865` |

---

## 🔐 Security Recommendations

Based on the findings of this investigation, the following defensive measures are recommended:

- **Implement PowerShell Script Block Logging** — captures commands executed in PowerShell in real time, enabling detection of malicious activity before credentials reach memory
- **Enable PowerShell Constrained Language Mode** — limits the capabilities available to attackers using PowerShell as a LotL tool
- **Monitor for file-type masquerading** — detect when files with document extensions (`.docx`, `.pdf`) are accessed or renamed to container formats (`.zip`, `.7z`)
- **Deploy endpoint memory protection** — tools such as Windows Defender Credential Guard prevent plaintext credentials from being stored in accessible memory regions
- **Establish baseline process trees** — anomalous parent-child relationships (e.g., Office spawning PowerShell) should trigger immediate investigation alerts

---

## 📚 Commands Quick Reference

```bash
# Identify memory profile
vol.py -f Emperor.vmem imageinfo

# List running processes
vol.py -f Emperor.vmem --profile=Win10x64_17134 pstree

# Dump process memory
vol.py -f Emperor.vmem --profile=Win10x64_17134 memdump -p [PID] --dump-dir .

# Search memory dump for credentials
strings [PID].dmp | grep -i "password\|gift\|7z"

# Decrypt archive
7z x gift.7z

# Rename obfuscated file
mv suspicious.docx suspicious.zip

# List archive contents
7z l suspicious.zip

# Extract hidden file
7z e suspicious.zip secrets.txt

# Generate MD5 hash for verification
md5sum secrets.txt
```

---

## 👩‍💻 Author

**Aleidaliz Ramirez Perez**  
Cybersecurity Professional Bootcamp — University of Michigan  
[LinkedIn](https://linkedin.com/in/aleidaliz-ramirez-perez) | [GitHub](https://github.com/aleidaliz)
