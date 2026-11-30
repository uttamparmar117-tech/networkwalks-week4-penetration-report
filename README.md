# 🔐 Penetration Testing Report

### Cybersecurity | Networkwalks | Week 4 Project

**Created by:** Uttam Parmar  
**Program:** Networkwalks  
**Batch:** B084  
**Date:** 30 November 2026

---

## 📌 About the Project

This project focuses on performing a security assessment of Mediroza General Hospital as part of the Networkwalks Week 4 Cybersecurity Program.

The project covers reconnaissance, subdomain enumeration, directory discovery, database error analysis, password protection checks, and security reporting.

## 🛠️ Tools & Technologies Used

- Kali Linux
- WHOIS
- Dmitry
- Subfinder
- Dirsearch
- WhatWeb
- DNS Lookup
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- Web Browser

## 🎯 Activities Performed

1. **Reconnaissance**
   - Collected publicly available domain information.
   - Performed WHOIS and DNS lookup.
   - Identified subdomains using Subfinder.

2. **Subdomain Enumeration**
   - Identified publicly discoverable subdomain information.

3. **Directory Enumeration**
   - Used Dirsearch to discover web directories.
   - Observed an index-style directory listing at `/old/`.

4. **Patient Portal Error Analysis**
   - Observed a MySQLi syntax warning.
   - Identified potential database error information disclosure.

5. **Password Protection Check**
   - Reviewed password-checking tool results for PDF files.
   - Sensitive information was excluded from the report.

## 📸 Project Screenshots

Screenshots of the assessment are available in the `screenshots` folder.

## 📊 Key Findings

| Finding | Risk Level |
|---|---|
| Directory Listing Exposure | High* |
| Database Error Disclosure | Medium |
| PDF Password Protection | Medium* |
| Subdomain Information Disclosure | Informational |

*Risk levels are conditional and require validation by the system owner.*

## 📄 Detailed Project Report

The complete penetration testing report is available here:

[📥 View Full Project Report](reports/Uttam_Parmar_Penetration_Testing_Report_30_Nov_2026_LAYOUT_MATCH.pdf)

## 💡 Recommendations

- Disable directory listing on web servers.
- Hide detailed database errors.
- Use prepared SQL statements.
- Apply strong document passwords and encryption.
- Regularly review public subdomains.
- Protect sensitive patient and staff information.

## 👨‍💻 About Me

**Uttam Parmar**

Cybersecurity Enthusiast | BSc IT Student

Interested in Cybersecurity, Ethical Hacking, Network Security and Penetration Testing.

🔗 **LinkedIn:**  
https://www.linkedin.com/in/uttam-parmar-695ba141b/

🔗 **GitHub:**  
https://github.com/

---

### ⚠️ Disclaimer

This project is intended for educational and research purposes. Security testing must only be performed on systems with explicit written authorization.

The supplied evidence does not establish a successful SQL injection, login bypass, or unauthorized access to patient records.
