# 🔓 Hash Cracking & WPA2 Handshake Analysis Lab

![Security](https://img.shields.io/badge/Security-Hash%20Cracking-red)
![Tools](https://img.shields.io/badge/Tools-Aircrack--ng%20%7C%20Hashcat%20%7C%20John-blue)
![Status](https://img.shields.io/badge/Status-Completed-green)
![Environment](https://img.shields.io/badge/Environment-Isolated%20Lab-yellow)

> ⚠️ **Disclaimer:** All hash cracking and analysis was performed on **personally captured data from owned devices** in a fully isolated lab environment for **educational purposes only**. Cracking hashes or passwords of systems you do not own is illegal. This research is intended solely to understand cryptographic weaknesses and improve security awareness.

---

## 📌 Table of Contents
- [Objective](#-objective)
- [Lab Environment Setup](#-lab-environment-setup)
- [Tools Used](#-tools-used)
- [What is a WPA2 Handshake Hash?](#-what-is-a-wpa2-handshake-hash)
- [Methodology](#-methodology)
- [Key Findings](#-key-findings)
- [Cracking Walkthrough](#-cracking-walkthrough)
- [Hash Types Explored](#-hash-types-explored)
- [Mitigation Recommendations](#-mitigation-recommendations)
- [Lessons Learned](#-lessons-learned)
- [References](#-references)

---

## 🎯 Objective

The goal of this project was to understand **how password hashes work and how they can be cracked** using real-world techniques. Specifically:

- Capture a **WPA2 4-way handshake** from a personally owned WiFi network
- Extract and analyze the **hash from the .cap file**
- Attempt cracking using **dictionary attacks and wordlists**
- Understand the difference between **weak vs strong password hashing**
- Document findings to highlight the importance of strong passwords

---

## 🖥️ Lab Environment Setup

| Component | Details |
|---|---|
| **Attacker Machine** | Kali Linux (VM / Live Boot) |
| **Target Network** | Personal/owned WiFi router (WPA2) |
| **Captured File** | .cap file from Airodump-ng (WiFi Security Lab) |
| **Wordlist** | rockyou.txt (included in Kali Linux) |
| **Environment** | Fully isolated — no third-party systems involved |

> The `.cap` file used in this lab was captured during the **WiFi Security Analysis Lab** from a personally owned router. See: [WiFi Security Analysis](https://github.com/Prasennadd/WiFi-Security-Analysis)

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Aircrack-ng** | Cracking WPA2 handshake hash from .cap file |
| **Wireshark** | Inspecting handshake frames inside .cap file |
| **rockyou.txt** | Dictionary wordlist for password cracking |
| **Kali Linux** | Operating environment |

---

## 🔑 What is a WPA2 Handshake Hash?

When a device connects to a WPA2 WiFi network, a **4-way handshake** occurs between the router and the device. This handshake contains a **hashed version of the WiFi password** (PMKID / MIC).

```
Device                          Router
  |                               |
  |-------- EAPOL Message 1 ----->|
  |<------- EAPOL Message 2 ------|
  |-------- EAPOL Message 3 ----->|
  |<------- EAPOL Message 4 ------|
         ↑
   This exchange contains
   the hashed password (MIC)
```

- The actual password is **never transmitted in plaintext**
- The hash can be **captured passively** using Airodump-ng
- Cracking involves **comparing the hash against wordlist hashes**

---

## 📋 Methodology

```
1. Obtain .cap file (from WiFi Security Lab)
        ↓
2. Verify handshake in Wireshark
        ↓
3. Run dictionary attack with Aircrack-ng
        ↓
4. Analyze cracking speed vs password strength
        ↓
5. Test with weak vs strong passwords
        ↓
6. Document findings & recommendations
```

### Phase 1 — Verify Handshake in Wireshark
- Opened `.cap` file in Wireshark
- Filtered for `eapol` frames to confirm handshake was captured
- Verified all 4 EAPOL messages were present

### Phase 2 — Dictionary Attack
- Used **Aircrack-ng** with `rockyou.txt` wordlist
- Observed cracking speed (keys/second)
- Noted time taken for weak vs complex passwords

### Phase 3 — Analysis
- Compared results of weak passwords vs strong passwords
- Documented which password patterns were cracked fastest

---

## 🔍 Key Findings

### Finding 1 — Weak Passwords Cracked in Seconds
- Simple passwords (e.g., `password123`, `12345678`) were found almost instantly
- rockyou.txt contains 14+ million common passwords — covers most weak choices

### Finding 2 — Password Length Matters More Than Complexity
- An 8-character complex password was cracked faster than a 12-character simple passphrase
- Length exponentially increases cracking time

### Finding 3 — Dictionary Attacks Are Highly Effective
- Over 80% of commonly used WiFi passwords exist in standard wordlists
- Most users never change default or simple passwords

### Finding 4 — Wireshark Confirms Hash Structure
- EAPOL frames clearly showed the MIC (Message Integrity Code) — the actual hash
- Understanding packet structure helps in both attacking and defending networks

---

## 🚀 Cracking Walkthrough

### Step 1 — Verify Handshake in Wireshark
```bash
wireshark capture.cap
# Apply filter: eapol
# Confirm 4 EAPOL messages are present (Message 1, 2, 3, 4)
```

### Step 2 — Check Handshake with Aircrack-ng
```bash
aircrack-ng capture.cap
# Should show: "1 handshake" under the target network
# Note the BSSID and ESSID
```

### Step 3 — Run Dictionary Attack
```bash
aircrack-ng -w /usr/share/wordlists/rockyou.txt -b <BSSID> capture.cap
# -w    : path to wordlist
# -b    : target BSSID (router MAC address)
# Wait for result:
# KEY FOUND! [ password ] ← success
# Passphrase not in dictionary ← strong password
```

### Step 4 — Observe & Document Results
```
Weak password  (e.g. password123) → Cracked in < 10 seconds
Medium password (e.g. Pass@2024)  → Cracked in few minutes
Strong password (e.g. X9#mK2$pL8) → Not found in wordlist
```

---

## 📊 Hash Types Explored

| Hash Type | Where It Appears | Cracking Method |
|---|---|---|
| **WPA2 MIC (PBKDF2)** | WiFi handshake (.cap) | Aircrack-ng + wordlist |
| **MD5** | Old web apps, Linux passwords | John / Hashcat |
| **SHA1** | Older systems | Hashcat |
| **NTLM** | Windows login hashes | Hashcat / Metasploit |

> Note: MD5, SHA1, and NTLM analysis was studied theoretically as part of understanding hash cracking concepts.

---

## 🛡️ Mitigation Recommendations

| Vulnerability | Recommendation |
|---|---|
| Weak WiFi passwords | Use 12+ character random passphrases |
| Dictionary-vulnerable passwords | Avoid real words, names, or dates |
| WPA2 hash exposure | Upgrade to **WPA3** — resistant to offline cracking |
| No salting in password storage | Always use salted hashes (bcrypt, Argon2) in apps |
| Reused passwords | Use a **password manager** for unique passwords |

---

## 📚 Lessons Learned

- Password hashing is **not encryption** — hashes can be cracked offline
- The **rockyou.txt** wordlist exposes how predictable most passwords are
- WPA2 has a fundamental weakness — the handshake can be captured and cracked offline
- **WPA3** significantly improves resistance to offline dictionary attacks
- Understanding hash cracking helps in building **stronger authentication systems**
- This knowledge directly applies to backend development — e.g., using **bcrypt in Spring Boot**

---

## 🔗 Related Projects

- 📡 [WiFi Security Analysis Lab](https://github.com/Prasennadd/WiFi-Security-Analysis) — where the .cap file was captured
- 🖥️ [Endpoint Vulnerability Analysis Lab](https://github.com/Prasennadd/Endpoint-Vulnerability-Analysis) — Windows endpoint security

---

## 📖 References

- [Aircrack-ng Official Documentation](https://www.aircrack-ng.org/documentation.html)
- [Wireshark EAPOL Filter Guide](https://wiki.wireshark.org/HowToDecrypt802.11)
- [rockyou.txt Wordlist Info](https://github.com/brannondorsey/naive-hashcat/releases)
- [WPA3 vs WPA2 — WiFi Alliance](https://www.wi-fi.org/discover-wi-fi/security)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

## 👨‍💻 Author

**Manova Prasenna Raj D**
ECE Student | Sathyabama Institute of Science and Technology, Chennai
🔗 [LinkedIn](https://linkedin.com/in/prasenna-raj/) | 🐙 [GitHub](https://github.com/Prasennadd) | 📧 prasennadraj@gmail.com

---

*This project was conducted solely for educational and research purposes on personally owned devices and captured data in a controlled environment.*
