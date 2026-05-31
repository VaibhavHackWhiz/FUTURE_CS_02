# 🔍 FUTURE_CS_02 — Phishing Email Detection & Awareness System

> **Cyber Security Internship Task 2 (2026) | Future Interns**  
> **Analyst:** Vaibhav Makeri

---

## 📋 Project Overview

This project contains a complete **Phishing Detection & Awareness Report** analyzing 5 real-world email samples. The report identifies phishing indicators, classifies risk levels, and provides actionable prevention guidelines for organizations and end users.

**Analysis Result:** 3 Phishing | 1 Suspicious | 1 Legitimate (80% of emails were malicious or suspicious)

---

## 📁 Repository Contents

```
FUTURE_CS_02/
│
├── README.md (this file)
├── Phishing_Detection_Awareness_Report.docx
├── Screenshots/
│   ├── sample_01_paypal_legitimate.png
│   ├── sample_02_university_suspicious.png
│   ├── sample_03_sharepoint_phishing.png
│   ├── sample_04_office365_phishing.png
│   └── sample_05_paypal_phishing.png
│
└── Email-Samples/
    └── (same 5 screenshots as Screenshots folder)
```

---

## 📊 Email Samples Analyzed

| # | Email Subject | Sender | Classification | Attack Type |
|---|---|---|---|---|
| 1 | PayPal Fund Hold Notification | intl.paypal.com | ✅ **LEGITIMATE** | N/A |
| 2 | University Password Expiry | MyUniversity (hidden domain) | ⚠️ **SUSPICIOUS** | Credential Harvesting |
| 3 | SharePoint Fax Notification | attack@attacker.example.com | 🔴 **PHISHING** | Malware Delivery |
| 4 | Office 365 Voicemail | target.example.com (spoofed) | 🔴 **PHISHING** | Vishing + Malware |
| 5 | PayPal Account Limited | paypal-accounts.com | 🔴 **PHISHING** | Credential Harvesting |

---

## 🛠️ Tools Used

| Tool | Purpose | Link |
|---|---|---|
| **Gmail / Email Client** | Viewing email headers and content | N/A |
| **Google Apps Header Analyzer** | Analyzing email routing and authentication | https://toolbox.googleapps.com/apps/messageheader/ |
| **MXToolbox** | Verifying SPF, DKIM, and domain reputation | https://mxtoolbox.com/EmailHeaders.aspx |
| **Browser DevTools** | Safely inspecting link URLs via hover | N/A |
| **VirusTotal** | Checking domain and URL reputation | https://www.virustotal.com |

---

## 🔍 Analysis Methodology

Each email was analyzed using a **6-step structured approach:**

1. **Sender Verification** — Check email domain vs. display name
2. **Header Analysis** — Examine SPF, DKIM, DMARC, and routing
3. **Link Inspection** — Hover over all URLs and verify destinations
4. **Content Analysis** — Identify urgency language, threats, typos, generic greetings
5. **Attachment Review** — Flag suspicious or unexpected file attachments
6. **Risk Classification** — Assign Phishing / Suspicious / Legitimate

---

## 🎯 Key Findings

### Common Phishing Tactics Identified:

1. **Brand Impersonation** — Using PayPal/Microsoft logos without legitimate origin
2. **Domain Spoofing** — Lookalike domains (paypal-accounts.com vs paypal.com)
3. **Header Manipulation** — Forged email headers to bypass security filters
4. **Urgency Creation** — "24 hours or account disabled" pressure tactics
5. **Credential Harvesting** — Fake login pages to steal usernames/passwords
6. **Malware Delivery** — Weaponized PDF attachments with trojans

### Red Flags Found:

🔴 Sender domain doesn't match company name  
🔴 Generic greetings ("Dear Customer") instead of real name  
🔴 Urgency and fear language ("suspended", "locked", "24 hours")  
🔴 Hover URL differs from displayed link text  
🔴 Spelling/grammar errors  
🔴 Unusual attachment requests  

---

## 📄 Report Contents

The comprehensive **Phishing_Detection_Awareness_Report.docx** includes:

✅ **Email Analysis (Sections 3.1–3.5)**
- Detailed analysis of all 5 email samples
- Header analysis (SPF, DKIM, DMARC status)
- Phishing indicators for each email
- Attack type explanation

✅ **Risk Classification**
- Summary classification table
- Justification for each classification
- Trust signals vs. red flags

✅ **Prevention Guidelines (Section 4)**
- Red flags vs. trust signals checklist
- Employee Do's and Don'ts table (14 guidelines)
- What to do if you clicked a phishing link
- Best defense strategies

✅ **Tools & Methodology (Section 2)**
- Complete tool list with links
- 6-step analysis approach
- SPF/DKIM/DMARC explanation

---

## 💡 Quick Reference: Do's and Don'ts

### ✅ DO:
- Hover over links before clicking to see real URL
- Verify sender email domain carefully (not just display name)
- Contact sender by phone if email seems suspicious
- Report to IT/Security team immediately
- Enable multi-factor authentication (MFA)
- Keep email and browser software updated

### ❌ DON'T:
- Click links in unsolicited emails
- Trust display names alone
- Download files from unknown senders
- Enter passwords via email links
- Re-use same password across services
- Ignore security warnings from email client

---

## ⚠️ If You Clicked a Phishing Link:

1. ❌ Do NOT enter any credentials
2. 🔌 Disconnect device from internet (if file downloaded)
3. 🔑 Change all critical passwords immediately (email first)
4. 🛡️ Enable MFA on all accounts
5. 📞 Report to IT/Security team
6. 🔍 Run antivirus/malware scan
7. 📊 Monitor bank statements for 90 days

---

## 📚 References

- [Google Apps Message Header Analyzer](https://toolbox.googleapps.com/apps/messageheader/)
- [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx)
- [Phishing Database (GitHub)](https://github.com/Phishing-Database/Phishing.Database)
- [Anti-Phishing Working Group (APWG)](https://apwg.org)
- [Future Interns Cyber Security Program](https://futureinterns.com)

---

## 🎓 Educational Use Only

All email samples were analyzed for **educational and awareness purposes only**. No malicious links were clicked, no files were executed, and no systems were compromised. This report is designed for corporate security training and employee awareness programs.

---

**Prepared by:** Vaibhav Makeri  
**Date:** May 2026  
**Task:** Future Interns Cyber Security Internship - Task 2

---

*This repository fulfills the requirements of Future Interns Cyber Security Task 2 (2026). For questions or improvements, please open an issue.*
