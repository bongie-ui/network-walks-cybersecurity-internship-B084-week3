# 🔐 Week 3 – Password Cracking (John the Ripper & Networkwalks Tools)

**Network Walks Cybersecurity Internship – Batch B084**

> **Penetration Testing Report – Password Cracking Phase (offline hash recovery of password‑protected PDFs)**

| Field | Details |
|---|---|
| **Pentester** | Bonginkosi Fuyana |
| **Program / Batch** | Cybersecurity & Ethical Hacking Internship – B084, Networkwalks |
| **Report date** | 30 November 2026 |
| **Testing date** | 30 November 2026 |
| **Modules covered** | W3-PM1 – Password cracking with JTR (John & Johnny) · W3-PM2 – Password cracking with the Networkwalks Hash Calculator & Password Cracker |
| **Targets** | Networkwalks lab files only: `My Locked PDF1.pdf` and `My-Locked-PDF1.pdf` (encrypted CTF lab PDFs supplied by Networkwalks) |
| **Permission secured** | ✅ Yes – lab files provided by Networkwalks for this exercise, cracked on my own machine |
| **Previous weeks** | [Week 1 – Lab setup](https://github.com/bongie-ui/network-walks-cybersecurity-internship-B084-week1-) · [Week 2 – Footprinting & scanning](https://github.com/bongie-ui/network-walks-cybersecurity-internship-B084-week2) |

---

## 📑 Table of Contents

1. [Liability Disclaimer](#1-liability-disclaimer)
2. [Introduction](#2-introduction)
3. [Lab Environment](#3-lab-environment)
4. [Tools Used](#4-tools-used)
5. [Background – Hashing vs Encryption](#5-background--hashing-vs-encryption)
6. [Activities Performed](#6-activities-performed)
   - [6.1 Password cracking with JTR – John & Johnny (W3-PM1)](#61-password-cracking-with-jtr--john--johnny-w3-pm1)
   - [6.2 Password cracking with Networkwalks tools (W3-PM2)](#62-password-cracking-with-networkwalks-tools-w3-pm2)
7. [Summary of Findings](#7-summary-of-findings)
8. [Risk Analysis / Impact](#8-risk-analysis--impact)
9. [Recommendations](#9-recommendations)
10. [Challenges & Lessons Learned](#10-challenges--lessons-learned)
11. [Conclusion](#11-conclusion)
12. [Evidence Index](#12-evidence-index)

---

## 1. Liability Disclaimer

I performed these activities only on lab files that Networkwalks supplied to me for this exercise, cracked on a machine that I own. Everything in this repository is for education and research only. Password cracking against any file, account or system that you do not own or have written permission to test is illegal in most countries, even when nothing is damaged. Do not use anything here to break the law. The instructor, the author and Networkwalks are not responsible for what anyone else does with this knowledge. Misuse can lead to criminal charges, heavy fines, loss of employment and a permanent record.

## 2. Introduction

This report covers my Week 3 work at the Networkwalks internship. Week 3 moves from reconnaissance (Week 2) into **offline password cracking** – recovering the password of a protected file by pulling out its stored hash and running that hash against a wordlist until a word matches.

I completed both essential modules:

1. **W3-PM1 – JTR.** I used **John the Ripper (John)** and its graphical front‑end **Johnny** to crack the password of an encrypted PDF on Windows.
2. **W3-PM2 – Networkwalks tools.** I used the browser‑based **Networkwalks Hash Calculator** and **Password Cracker** to do the same thing without installing anything.

Both modules follow the same two‑step idea that every password‑cracking tool uses:

> **Step 1 – Extract the hash** from the locked file (a `$pdf$…` string in `pdf2john`/`hashcat` format).
> **Step 2 – Attack the hash** with a dictionary (wordlist) until a candidate password produces a match.

For every step I give the exact tool, what I did, a screenshot as evidence, and a short note on why it matters from an attacker's and a defender's point of view.

## 3. Lab Environment

| Item | Value |
|---|---|
| Host machine | Windows 11 laptop |
| Cracking tool (CLI) | John the Ripper – Jumbo 1.9.0 (Windows build) |
| Cracking tool (GUI) | Johnny 2.2 (graphical front‑end for John the Ripper) |
| Hash extractor | `pdf2john` (used internally by both the online extractor and the Networkwalks Hash Calculator) |
| Online tools | Networkwalks [Hash Calculator](https://networkwalks.com/hash-calculator/) · Networkwalks [Password Cracker](https://networkwalks.com/password-cracker/) |
| Browser | Microsoft Edge |
| Wordlist | Built‑in dictionary (100 common passwords) for the Networkwalks cracker · John's default/wordlist mode for JTR |

## 4. Tools Used

| # | Tool | Purpose |
|---|---|---|
| 1 | **John the Ripper (John)** | Command‑line password cracker; recovers passwords from hashes of many types (incl. PDF). |
| 2 | **Johnny** | Point‑and‑click GUI for John the Ripper, so the attack can be run without typing commands. |
| 3 | **pdf2john** | Reads an encrypted PDF and outputs its crackable `$pdf$…` hash. |
| 4 | **Networkwalks Hash Calculator** | Browser tool that parses a locked PDF locally and extracts the `$pdf$…` hash (also does MD5/SHA‑1/256/384/512). |
| 5 | **Networkwalks Password Cracker** | Browser tool that runs a dictionary attack against the extracted `$pdf$…` hash – same idea as John the Ripper. |
| 6 | **onlinehashcrack.com – PDF hash extractor** | Alternative web extractor used to pull the PDF hash for the JTR module. |

## 5. Background – Hashing vs Encryption

A quick but important distinction that this week is built on:

- **Encryption is a two‑way function.** What is encrypted can be decrypted again with the correct key.
- **Hashing is a one‑way function.** It scrambles input into a fixed “message digest” that cannot be reversed back into the original text.

A password is never stored in plain text – it is stored as a hash. Because hashing cannot be reversed, an attacker cannot “decrypt” the password. Instead they **guess**: hash each candidate word from a wordlist and compare it to the stored hash. When two hashes match, the guessed word is the password. This is exactly what John the Ripper and the Networkwalks Password Cracker do, and it is why **short and common passwords fall in seconds while long, random ones effectively never do**.

---

## 6. Activities Performed

### 6.1 Password cracking with JTR – John & Johnny (W3-PM1)

**Target:** `My Locked PDF1.pdf` (encrypted Networkwalks lab PDF)

**What I did**

1. Installed John the Ripper (Jumbo 1.9.0) and the Johnny GUI on Windows and pointed Johnny's *Settings → John the Ripper executable* at `john.exe` in the `run` folder.
2. Extracted the PDF's hash with a `pdf2john`‑based extractor and saved it to `hash1.txt`:

   ```
   $pdf$4*4*128*-1028*1*16*ca7f72f11459cba469f1005a8765ed51*32*f32d8fa1bfbe2648226dffc39f7909ea0021446990b9e4114071a4d9104984c1*32*9322f50c29569712067a775264635e4954ccb1b99e209d664984054ffad30a6a
   ```
3. In Johnny: **Open password file (PASSWD format)** → selected `hash1.txt` → **Start new attack**.
4. John recovered the password almost instantly.

**Result**

| Item | Value |
|---|---|
| Hash format detected | `PDF` |
| Progress | `100% (1/1: 1 cracked, 0 left)` |
| **Recovered password** | **`good-luck`** |
| Flag captured after opening the PDF | `nw{cybersecurity_flag_captured_2608}` |

I then opened `My Locked PDF1.pdf`, entered `good-luck`, and the file unlocked to reveal the Week 3 flag.

**Evidence:** [`01-johnny-cracked-good-luck.png`](evidence/screenshots/01-johnny-cracked-good-luck.png) · [`02-jtr-pdf-password-prompt.png`](evidence/screenshots/02-jtr-pdf-password-prompt.png) · [`03-jtr-pdf-unlocked-flag.png`](evidence/screenshots/03-jtr-pdf-unlocked-flag.png) · hash: [`hash1-jtr-pm1.txt`](evidence/raw-output/hash1-jtr-pm1.txt)

**Why it matters:** Johnny shows how approachable offline cracking is – no commands, one wordlist, and a weak password (`good-luck`, a dictionary word with a dash) is gone in under a second. The same tool and workflow apply to leaked password databases, ZIP/Office files and OS hashes.

---

### 6.2 Password cracking with Networkwalks tools (W3-PM2)

**Target:** `My-Locked-PDF1.pdf` (encrypted Networkwalks lab PDF)

**What I did**

1. Opened the **Networkwalks Hash Calculator** → *PDF* tab → dropped in `My-Locked-PDF1.pdf`. The tool parsed the file **locally in the browser** (nothing uploaded) and reported it as encrypted (Revision R4, Version V4, 128‑bit key), giving the crackable hash:

   ```
   $pdf$4*4*128*-1060*1*16*55d1a5c14175da449753199e44971d32*32*777fd021a7f3c5ae598c0c6495c7f76e...*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
   ```
2. Copied the full `$pdf$…` hash and pasted it into the **Networkwalks Password Cracker**, using the built‑in 100‑password wordlist.
3. Clicked **Start cracking** and watched it try words (`service`, `canada`, `hockey`, `killer`, `qwertyuiop`, `111222`, …).

**Result**

| Item | Value |
|---|---|
| Words tried before match | 91 / 100 (`91%`) |
| **Recovered password** | **`password1`** |
| Flag captured after opening the PDF | `nw{networkwalks_flag1_jtr_270521_1}` |

I opened `My-Locked-PDF1.pdf` with `password1` and it unlocked to reveal its flag.

**Evidence:** [`04-nw-hash-calculator.png`](evidence/screenshots/04-nw-hash-calculator.png) · [`05-nw-password-cracker-match.png`](evidence/screenshots/05-nw-password-cracker-match.png) · [`06-nw-tools-pdf-unlocked-flag.png`](evidence/screenshots/06-nw-tools-pdf-unlocked-flag.png) · hash: [`hash2-nwtools-pm2.txt`](evidence/raw-output/hash2-nwtools-pm2.txt)

**Why it matters:** This proves you don't even need a cracking suite installed – two web pages reproduce the exact `pdf2john` + dictionary attack of John the Ripper. `password1` is on every common‑password list, so it was found in a 100‑word run. The Hash Calculator parsing the file locally (no upload) is also the correct, privacy‑respecting way to handle a sensitive file.

---

## 7. Summary of Findings

| # | Module | Target PDF | Tool | Hash type | Password | Time to crack | Severity |
|---|---|---|---|---|---|---|---|
| F-01 | W3-PM1 | `My Locked PDF1.pdf` | John the Ripper / Johnny | `$pdf$` (PDF R4/V4, 128‑bit) | `good-luck` | < 1 second | 🔴 High (weak password) |
| F-02 | W3-PM2 | `My-Locked-PDF1.pdf` | Networkwalks Hash Calculator + Password Cracker | `$pdf$` (PDF R4/V4, 128‑bit) | `password1` | 91 guesses (seconds) | 🔴 High (weak password) |

**Key takeaway:** Both PDFs used genuine 128‑bit PDF encryption, yet both passwords fell almost immediately. The encryption strength was irrelevant – the **passwords** were weak. A dictionary word and a top‑10 common password offer no real protection.

## 8. Risk Analysis / Impact

- **Weak passwords defeat strong encryption.** The files were encrypted with 128‑bit AES, but a weak password (`password1`, `good-luck`) means the protection is only as strong as a single wordlist lookup.
- **Offline attacks are unlimited.** Once an attacker has the file (or a stolen hash), cracking happens on their own hardware – no lockouts, no rate limits, no alerts. They can try millions of guesses per second.
- **Low barrier to entry.** As shown, the attack needs either a free GUI (Johnny) or just two web pages – no deep skill required.
- **Reuse amplifies the damage.** A password like `password1` recovered from one file is immediately tried against the owner's email, cloud and other documents (credential stuffing). Over 24 billion stolen username/password pairs already circulate on the dark web.

## 9. Recommendations

1. **Use long passphrases, not words.** Aim for 12+ characters mixing upper/lower case, numbers and symbols. A strong 12‑character password can take years to crack; an 8‑character lowercase one falls in minutes.
2. **Never use dictionary words or common passwords** (`password1`, `123456`, `qwerty`, names, `good-luck`). They are the first entries in every wordlist.
3. **Unique password per file/account** so one crack doesn't unlock everything.
4. **Add a second layer** – multi‑factor authentication on accounts, and a password manager to generate and store strong, unique passwords.
5. **For truly sensitive documents**, prefer strong encryption with a high‑entropy passphrase, and avoid emailing the password alongside the file.

## 10. Challenges & Lessons Learned

- **Hash formatting matters.** The hash must start cleanly with `$pdf$…`; stray characters (e.g. a leading `b'`) must be removed or John won't parse it.
- **Pointing Johnny at `john.exe`** in the correct `run` folder is the one setup step beginners miss – until it's set, Johnny reports *“No valid John The Ripper executable detected”*.
- **Same attack, different wrappers.** John/Johnny and the Networkwalks web tools produced identical results on equivalent files, which made the underlying *extract‑hash → dictionary‑attack* process very clear.
- **Hashing ≠ encryption.** Reinforced that stored passwords are hashed (one‑way) and that “cracking” is guessing‑and‑comparing, not reversing.

## 11. Conclusion

In Week 3 I completed both essential password‑cracking modules. Using **John the Ripper / Johnny** I recovered `good-luck` from `My Locked PDF1.pdf`, and using the **Networkwalks Hash Calculator and Password Cracker** I recovered `password1` from `My-Locked-PDF1.pdf` – capturing a flag from each. The exercise showed, hands‑on, that strong file encryption is undermined entirely by weak passwords, and reinforced why long, unique passphrases are essential.

## 12. Evidence Index

| File | Module | Shows |
|---|---|---|
| [`evidence/screenshots/01-johnny-cracked-good-luck.png`](evidence/screenshots/01-johnny-cracked-good-luck.png) | PM1 | Johnny: 100% cracked, password `good-luck`, format PDF |
| [`evidence/screenshots/02-jtr-pdf-password-prompt.png`](evidence/screenshots/02-jtr-pdf-password-prompt.png) | PM1 | Entering `good-luck` into the locked PDF |
| [`evidence/screenshots/03-jtr-pdf-unlocked-flag.png`](evidence/screenshots/03-jtr-pdf-unlocked-flag.png) | PM1 | PDF unlocked – flag `nw{cybersecurity_flag_captured_2608}` |
| [`evidence/screenshots/04-nw-hash-calculator.png`](evidence/screenshots/04-nw-hash-calculator.png) | PM2 | Networkwalks Hash Calculator extracting the `$pdf$…` hash |
| [`evidence/screenshots/05-nw-password-cracker-match.png`](evidence/screenshots/05-nw-password-cracker-match.png) | PM2 | Networkwalks Password Cracker: `MATCH password1` |
| [`evidence/screenshots/06-nw-tools-pdf-unlocked-flag.png`](evidence/screenshots/06-nw-tools-pdf-unlocked-flag.png) | PM2 | PDF unlocked – flag `nw{networkwalks_flag1_jtr_270521_1}` |
| [`evidence/raw-output/hash1-jtr-pm1.txt`](evidence/raw-output/hash1-jtr-pm1.txt) | PM1 | Extracted `$pdf$` hash cracked by John the Ripper |
| [`evidence/raw-output/hash2-nwtools-pm2.txt`](evidence/raw-output/hash2-nwtools-pm2.txt) | PM2 | Extracted `$pdf$` hash cracked by the Networkwalks tools |

---

> _Week 3 of the Networkwalks B084 Cybersecurity & Ethical Hacking Internship. For educational use only._
