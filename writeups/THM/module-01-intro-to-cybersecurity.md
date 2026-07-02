# 🔐 TryHackMe — Introduction to Cyber Security

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=flat&logo=tryhackme&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-4CAF50?style=flat)
![Module](https://img.shields.io/badge/Module-Pre--Security-blue?style=flat)
![Date](https://img.shields.io/badge/Date-June_2026-lightgrey?style=flat)
![Free](https://img.shields.io/badge/Access-Free-brightgreen?style=flat)

---

## 📋 Room Info

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Path | Pre-Security |
| Module | Module 1 — Introduction to Cyber Security |
| Rooms Completed | Offensive Security Intro · Defensive Security Intro · Careers in Cyber |
| Difficulty | Easy |
| Date Completed | June 2026 |
| Access | ✅ Free |

---

## 📝 Summary

This module introduced the two main pillars of cybersecurity: offensive security (thinking like an attacker to find vulnerabilities) and defensive security (protecting systems and responding to threats). It also provided an overview of the main career paths available in the industry, helping me understand where I want to focus my learning journey.

---

## 💡 What I Learned

- The difference between offensive and defensive security and how both sides work together
- How ethical hackers use tools like `gobuster` to discover hidden pages on websites
- What a SOC (Security Operations Center) does and how analysts monitor threats
- Key concepts like SIEM, threat intelligence, and incident response in defensive security
- The main career roles in cybersecurity: Penetration Tester, SOC Analyst, Red Team, Malware Analyst, and Security Engineer

---

## ⌨️ Commands Used

> Used in the Offensive Security Intro room against the FakeBank simulation:

```bash
gobuster dir -u http://fakebank.com -w wordlist.txt
```

This command brute-forces directories on a website using a wordlist to discover hidden pages that aren't publicly linked. It helped me find a hidden `/bank-transfer` page that should not have been accessible to regular users.

---

## ❓ Questions & Answers

| Room | Question | Answer |
|---|---|---|
| Offensive Security Intro | What is the name of the folder that was hidden on the FakeBank website? | /bank-transfer |
| Offensive Security Intro | What was the amount of money you transferred to your account? | [Amount from the room] |
| Defensive Security Intro | What is the name of the team responsible for providing real-time analysis of security alerts? | Security Operations Center (SOC) |
| Careers in Cyber | What is the average salary of a Penetration Tester in the US? | [From the room] |

> ⚠️ Flags and specific challenge answers are not fully disclosed to respect TryHackMe's terms of service.

---

## 🔑 Key Takeaways

1. Offensive and defensive security are two sides of the same coin — you need to understand both to be effective in cybersecurity.
2. Tools like `gobuster` show how attackers find vulnerabilities that are invisible to the naked eye — hidden directories can be serious security risks.
3. Penetration Testing is the career path I want to pursue — this module confirmed my interest in the offensive side of security.

---

## ⭐ Difficulty Rating

**2/5** ⭐⭐ — Very beginner-friendly. No prior knowledge required. Great starting point to understand what cybersecurity actually is before diving into technical content.

---

## 🔗 References

- [TryHackMe Pre-Security Path](https://tryhackme.com/path/outline/presecurity)

---

*Part of my [Cybersecurity Learning Journey](https://github.com/Cesar219)*
