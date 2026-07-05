# Website Privacy & Security Audit Tool

A comprehensive web application built using **Python** and **Flask** to analyze websites for privacy compliance and security vulnerabilities. The system performs automated website audits, evaluates compliance with modern privacy standards, detects security issues, and generates detailed PDF reports.

---

# Overview

The Website Privacy & Security Audit Tool enables users to scan websites and assess their privacy and security posture. It evaluates compliance with regulations such as GDPR and CCPA, analyzes cookies and trackers, verifies SSL/TLS configurations, checks security headers, and provides actionable recommendations through a professional audit report.

---

# Features

- User Authentication System
- Website Privacy Analysis
- GDPR Compliance Checker
- CCPA Compliance Checker
- Cookie Analysis
- Cookie Consent Detection
- Tracker Detection
- Data Collection Analysis
- Form Security Analysis
- SQL Injection Detection
- HTTPS Verification
- SSL/TLS Certificate Validation
- Security Headers Analysis
- Mixed Content Detection
- PDF Audit Report Generation
- User Audit History
- Premium User Support
- Secure Payment Information Storage
- AES & RSA Encryption
- SHA-256 Password Hashing
- Token-Based Authentication

---

# Technologies Used

### Backend
- Python
- Flask
- SQLite
- Selenium
- Requests
- BeautifulSoup
- Cryptography
- Flask-Login

### Frontend
- HTML
- CSS
- JavaScript
- Tailwind CSS

### Security
- AES Encryption
- RSA Encryption
- SHA-256 Hashing
- SSL/TLS Validation
- Token-Based Authentication

---

# Project Structure

```text
WebsitePrivacySecurityAuditTool/
│
├── app/
├── templates/
├── static/
├── reports/
├── database/
├── models/
├── scanners/
├── utils/
├── run.py
└── requirements.txt
```

---

# Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/website-privacy-security-audit-tool.git
cd website-privacy-security-audit-tool
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Usage

Run the application

```bash
python run.py
```

Open your browser

```text
http://127.0.0.1:5000
```

Then:

- Register an account
- Enter a website URL
- Start the security scan
- View the generated audit report
- Download the PDF report (Premium Users)

---