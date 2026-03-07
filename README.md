# Reconnaissance & Attack Surface Mapping

**Cyberster Red Team Internship – Week 01**  
**Author:** Juraij Sadaqat  
**Instructor:** Umar Niaz  
**Target Domain:** vulnweb.com  
**Submission Date:** 08‑02‑2026  

---

## 🧠 Project Overview

This project focused on performing **passive reconnaissance, OSINT intelligence gathering, subdomain enumeration, and attack surface mapping** of the target domain **vulnweb.com**.  
The goal was to understand how publicly available information can expand an organization’s attack surface and assist in Red Team assessments. :contentReference[oaicite:1]{index=1}

---

## 🛠 Tools Used
- Subfinder  
- Assetfinder  
- OWASP Amass  
- DNSDumpster  
- WhatWeb  
- Wappalyzer  
- Whois  
- Nslookup  
- HttpProbe  
- Gowitness :contentReference[oaicite:2]{index=2}

---

## 🔍 Key Findings

- Multiple subdomains were discovered, including:
  - `testphp.vulnweb.com`
  - `testasp.vulnweb.com`
  - `rest.vulnweb.com`
  - `testhtml5.vulnweb.com`
- Technology stack identified (e.g., Nginx, cloud hosting)
- Active web applications and test environments were mapped
- Publicly accessible information increased the visible attack surface :contentReference[oaicite:3]{index=3}

---

## 📘 Learning Outcome

- Passive OSINT can reveal critical infrastructure details  
- Combining multiple tools improves asset discovery accuracy  
- Understanding attack surface mapping is essential for any Red Team or penetration testing workflow :contentReference[oaicite:4]{index=4}

---

## 📄 Report

The **complete technical report (PDF)** is included in this repository:

👉 [Reconnaissance & Attack Surface Mapping Report.pdf](./Reconnaissance%20&%20Attack%20Surface%20Mapping%20Report.pdf) :contentReference[oaicite:5]{index=5}

---

## ⚠️ Disclaimer

This project was conducted for **educational purposes** during the Cyberster Red Team Internship. The target domain **vulnweb.com** is an intentionally vulnerable training environment and should not be used for unauthorized testing on live systems. :contentReference[oaicite:6]{index=6}
