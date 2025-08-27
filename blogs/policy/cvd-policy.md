---
title: "Coordinated Vulnerability Disclosure Policy"
date: "2025-07-25T00:18:00+07:00"
version: "1.0.0"
---

### My Guiding Principles

I am dedicated to improving the security of open-source software through **Coordinated Vulnerability Disclosure (CVD)**. My goal is to work constructively with project maintainers to identify, remediate, and ultimately disclose vulnerabilities in a way that protects end-users. This document outlines the principles and timeline that guide my process.

---

### Disclosure Process

My approach is structured to be transparent and straightforward.

1.  **Private Contact:** I will first conduct a best-effort search to identify a private and appropriate security contact for the project. My search includes looking for `SECURITY.md` files, published security emails, or private reporting features on platforms like GitHub. I will not use public issue trackers for initial contact.

2.  **Detailed Reporting:** Once a contact is identified, I will submit a comprehensive report detailing my findings. This report will include a clear description of the vulnerability, its potential impact, and precise, step-by-step instructions for reproduction, supported by a proof-of-concept (PoC) where applicable.

3.  **Collaborative Remediation:** I will remain available to the project maintainers throughout the process to provide additional information, help validate the fix, and answer any questions to aid in a timely resolution.

---

### Disclosure Timeline & Policy

I adhere to a disclosure policy based on established industry standards, designed to provide maintainers adequate time while ensuring eventual transparency.

* **Standard 90-Day Disclosure:** My default timeline for disclosure is **90 days** from the date of the initial private report. If a patch is released before the deadline, I reserve the right to publish my findings sooner. For maintainers making clear progress, a **grace period** can be granted.

* **Unresponsive Projects (45-Day Disclosure):** If I cannot identify a security contact or if my attempts at contact receive no response, the disclosure timeline is shortened to **45 days** from the date of my first contact attempt.

* **Actively Exploited Vulnerabilities (7-Day Disclosure):** For critical vulnerabilities that I have reason to believe are being actively exploited, the disclosure timeline is significantly shortened to **7 days**.

If a deadline expires without a resolution or ongoing communication, I will proceed with public disclosure to inform the community of the associated risks.

---

### Public Release

The purpose of a public advisory is to contribute to the collective knowledge of the security community. A release may include a technical write-up, a request for a CVE identifier, and the supporting proof-of-concept code.

My objective is never to cause harm. It is to see vulnerabilities fixed and to ensure the broader community has the information needed to defend itself.