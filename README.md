# Web Security Write-ups

Sanitized lab notes and vulnerability breakdowns from authorized practice platforms (TryHackMe, PortSwigger Web Security Academy, and OverTheWire). All testing is strictly educational and within authorized scope.

## Lab Index

| # | Platform | Room / Topic | Status | Notes |
| :- | :--- | :--- | :--- | :--- |
| 01 | TryHackMe | Offensive Security Intro | Completed | `dirb` enumeration & unprotected admin transfer flow |
| 02 | TryHackMe | Defensive Security Intro | Completed | Alert triage, IP `32.122.195.63` block & containment |
| 03 | TryHackMe | Careers in Cyber Security | Completed | Roles, non-degree entry paths, critical infra impact & careers quiz |

| 04 | TryHackMe | [Room 4 Name] | Planned | Pending screenshots/notes |
| 05 | TryHackMe | [Room 5 Name] | Planned | Pending screenshots/notes |

---

## Completed Write-ups

### 01. Offensive Security Intro — TryHackMe
- **Difficulty:** Easy
- **Summary:** Simulated banking app (`http://fakebank.thm/`) par hidden endpoint discovery aur access control testing.
- **Root Cause:** Sensitive transfer flow (`/bank-transfer`) sirf hidden URL ke bharose tha, bina strong auth/authorization checks ke.
- **Key Command:** `dirb http://fakebank.thm` (discovered `/images` and `/bank-transfer`).
- **Fix:** Server-side authentication + RBAC enforce karein; security through obscurity par depend na karein.

### 02. Defensive Security Intro — TryHackMe
- **Difficulty:** Easy
- **Summary:** Security Hub dashboard par alert triage, investigation, aur attacker containment.
- **Findings:** Source IP `32.122.195.63` ne `/backup`, `/login`, aur `/admin` try kiya (0 successful entries).
- **Response:** IP block, rate-limiting/slowdown, aur protection enable karke `THM{threat_stopped}` verify kiya.
- **Key Takeaway:** Defenders "hack back" nahi karte—monitor, isolate, block, aur harden karte hain.

### 03. Careers in Cyber Security — TryHackMe
- **Difficulty:** Intro / Guided (Tasks 1–6, 100% completed)
- **Summary:** Cybersecurity roles, compensation expectations, critical infrastructure protection, aur careers quiz ka overview.
- **Key Takeaways:**
  - Mandatory CS degree ke bina bhi skills, practice, aur certifications se entry possible hai.
  - Critical sectors (hospitals, banks, power grids, factories) ko defend karna real-world impact rakhta hai.
  - Apne mindset ke hisaab se role choose karke careers quiz complete kiya.
