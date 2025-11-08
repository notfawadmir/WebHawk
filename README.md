<div align="center">

# 🦅 WebHawk

### Advanced Web Security Scanner

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/notfawadmir/WebHawk?style=social)](https://github.com/notfawadmir/WebHawk/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/notfawadmir/WebHawk?style=social)](https://github.com/notfawadmir/WebHawk/network/members)

**A professional-grade CLI tool for discovering endpoints and testing web vulnerabilities**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Demo](#-demo) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Installation](#-installation)
- [Usage](#-usage)
- [Scan Types](#-scan-types)
- [Output Reports](#-output-reports)
- [Examples](#-examples)
- [Security Testing](#-security-testing)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [Legal Disclaimer](#%EF%B8%8F-legal-disclaimer)
- [License](#-license)
- [Contact](#-contact)

---

## 🎯 Overview

**WebHawk** is a sophisticated web security scanner designed for penetration testers, security researchers, and developers. It automates the discovery of web endpoints and performs comprehensive vulnerability assessments with professional-grade reporting.

Built with Python, WebHawk combines speed, accuracy, and ease of use to identify common web vulnerabilities before attackers do.

---

## ✨ Features

### 🔍 **Endpoint Discovery**
- Intelligent crawling of web applications
- Common path enumeration (admin panels, APIs, config files)
- JavaScript API endpoint extraction
- Hidden directory discovery
- Sitemap and robots.txt parsing

### 🛡️ **Vulnerability Detection**
- **Cross-Site Scripting (XSS)** - Reflected, Stored, and DOM-based
- **SQL Injection** - Error-based, Time-based, and Boolean-based
- **Local File Inclusion (LFI)** - Path traversal attacks
- **Open Redirect** - Unvalidated redirect detection
- **Command Injection** - OS command execution vulnerabilities
- **Template Injection** - Server-side template injection

### 🔐 **Security Header Analysis**
- Missing security headers detection
- HTTPS enforcement validation
- Clickjacking protection assessment
- XSS protection header analysis

### 📊 **Professional Reporting**
- **HTML Reports** - Beautiful, interactive web reports
- **JSON Reports** - Machine-readable structured data
- Severity-based vulnerability categorization
- Detailed evidence and remediation guidance
- Executive summary with metrics

### ⚡ **Performance**
- Multi-threaded scanning for speed
- Configurable timeout and concurrency
- Smart rate limiting to avoid detection
- Aggressive and standard scanning modes

---

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Quick Install

```bash
# Clone the repository
git clone https://github.com/notfawadmir/WebHawk.git

# Navigate to the directory
cd WebHawk

# Install dependencies
pip install -r requirements.txt

# Make executable (Linux/Mac)
chmod +x webhawk.py
```

### Dependencies

```bash
pip install requests
```

---

## 💻 Usage

### Basic Syntax

```bash
python webhawk.py -d <target_domain> [options]
```

### Command Line Options

| Option | Description | Default |
|--------|-------------|---------|
| `-d, --domain` | Target domain (required) | - |
| `-o, --output` | Report format: json, html, both | both |
| `-t, --timeout` | Request timeout in seconds | 10 |
| `--threads` | Number of concurrent threads | 10 |
| `--aggressive` | Enable aggressive scanning mode | False |
| `--output-dir` | Output directory for reports | . |

### Quick Start

```bash
# Basic scan
python webhawk.py -d example.com

# Scan with HTML report only
python webhawk.py -d https://example.com -o html

# Aggressive scan with custom threads
python webhawk.py -d example.com --aggressive --threads 20

# Scan with custom output directory
python webhawk.py -d example.com --output-dir ./reports
```

---

## 🎯 Scan Types

### 🟢 Standard Mode (Default)
- Balanced approach to vulnerability detection
- Tests common attack vectors
- Lower chance of WAF/IPS detection
- Recommended for initial assessments

```bash
python webhawk.py -d example.com
```

### 🔴 Aggressive Mode
- Comprehensive testing with extended payloads
- Command injection testing enabled
- Higher detection capabilities
- May trigger security systems

```bash
python webhawk.py -d example.com --aggressive
```

---

## 📄 Output Reports

### HTML Report
Beautiful, professional web-based report with:
- Executive summary dashboard
- Interactive vulnerability cards
- Color-coded severity indicators
- Detailed evidence and payloads
- Print-friendly design

### JSON Report
Machine-readable format including:
- Scan metadata and configuration
- Complete endpoint inventory
- Vulnerability details with evidence
- Security header analysis
- Structured for automation pipelines

### Report Files
Reports are automatically named and saved:
```
webhawk_report_<domain>_<timestamp>.html
webhawk_report_<domain>_<timestamp>.json
```

If files exist, auto-incrementing indices are added:
```
webhawk_report_example_com(1).html
webhawk_report_example_com(2).html
```

---

## 📚 Examples

### Example 1: Quick Security Assessment
```bash
python webhawk.py -d testsite.com -o html
```

### Example 2: Comprehensive Audit
```bash
python webhawk.py -d https://app.example.com \
  --aggressive \
  --threads 15 \
  --timeout 15 \
  --output-dir ./security_audits
```

### Example 3: API Security Testing
```bash
python webhawk.py -d api.example.com \
  -o json \
  --threads 20
```

### Example 4: Internal Network Scan
```bash
python webhawk.py -d http://192.168.1.100 \
  --aggressive \
  -t 5 \
  --output-dir ./internal_scans
```

---

## 🔬 Security Testing

WebHawk tests for the following vulnerability classes:

### Cross-Site Scripting (XSS)
- Reflected XSS in URL parameters
- DOM-based XSS detection
- Template injection (SSTI)
- Multiple encoding bypass techniques

### SQL Injection
- Error-based SQLi detection
- Time-based blind SQLi
- Boolean-based blind SQLi
- Union-based injection

### Path Traversal & LFI
- Directory traversal attacks
- Encoded path bypass attempts
- Windows and Unix system files
- Configuration file access

### Open Redirect
- URL parameter manipulation
- Common redirect patterns
- Protocol handler abuse
- Double-slash bypass techniques

### Command Injection
- OS command execution testing
- Shell metacharacter injection
- Output-based detection
- Multiple OS compatibility

---

## 📸 Screenshots

### Terminal Output
```
🦅 WebHawk v2.0 - Advanced Security Scanner
══════════════════════════════════════════════════════════

Target: https://example.com
Threads: 10 | Timeout: 10s | Mode: NORMAL
Scan ID: a3f7b2c9

[*] Phase 1: Endpoint Discovery
[*] Probing common paths...
[+] https://example.com/admin [200] (45231 bytes)
[+] https://example.com/api/v1 [200] (12043 bytes)

[*] Phase 2: Vulnerability Scanning
[!] XSS FOUND: https://example.com/search (param: q)
[!] SQLi FOUND: https://example.com/products (param: id)

══════════════════════════════════════════════════════════
                    SCAN COMPLETE
══════════════════════════════════════════════════════════

Summary:
  ├─ Scan Duration: 45.23s
  ├─ Endpoints: 23
  ├─ Vulnerabilities: 2
  │  ├─ Critical: 1
  │  └─ High: 1
  └─ Missing Security Headers: 5

[✓] HTML report: webhawk_report_example_com.html
[✓] JSON report: webhawk_report_example_com.json
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit your changes** (`git commit -m 'Add amazing feature'`)
4. **Push to the branch** (`git push origin feature/amazing-feature`)
5. **Open a Pull Request**

### Areas for Contribution
- New vulnerability detection modules
- Performance optimizations
- Additional output formats
- Documentation improvements
- Bug fixes and testing

---

## ⚖️ Legal Disclaimer

**IMPORTANT:** This tool is intended for **authorized security testing only**.

- ✅ Use on systems you own or have explicit permission to test
- ✅ Obtain written authorization before scanning
- ✅ Comply with all applicable laws and regulations
- ❌ Unauthorized access to computer systems is illegal
- ❌ The authors are not responsible for misuse

By using WebHawk, you agree to use it responsibly and legally. Unauthorized scanning may violate:
- Computer Fraud and Abuse Act (CFAA)
- Computer Misuse Act
- Other local and international laws

**Always get permission first!**

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📧 Contact

**Fawad Mir**

- 🐙 GitHub: [@notfawadmir](https://github.com/notfawadmir)
- 📧 Email: fawadmeer000@gmail.com
- 🔗 Repository: [WebHawk](https://github.com/notfawadmir/WebHawk)

---

<div align="center">

### ⭐ Star this repository if you find it helpful!

**Made with ❤️ by Fawad Mir**

[Report Bug](https://github.com/notfawadmir/WebHawk/issues) • [Request Feature](https://github.com/notfawadmir/WebHawk/issues)

</div>
