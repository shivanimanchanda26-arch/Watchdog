 # 🐕 WATCHDOG
### AI Agent Security Inspection Platform

> *"Your AI agents are working 24/7. Are you sure they're still working for YOU?"*

## The Problem
80% of companies have AI agents running in production with zero security oversight. When agents go rogue, nobody notices until it's too late.

## The Solution
WATCHDOG is the world's first continuous AI agent security monitor. It watches every agent, scores their trustworthiness, and maps how they communicate with each other to detect threats in real time.

## 🚨 Two Unique Features Nobody Else Has

### 1. Behavioral Drift Detection
Tracks how agent behavior changes over time. The moment something feels off — you get an alert.

### 2. A2A Threat Communication Map
Visually maps which agents talk to which other agents. Highlights dangerous communication paths in real time.

## 🛡️ What WATCHDOG Checks
- Prompt Injection attacks
- Data Leakage detection
- Authentication security
- Input Validation
- Rate Limiting abuse
- Privilege Escalation
- Network Exposure
- OWASP/NIST Compliance

## 🏗️ Tech Stack
- **Backend:** Python + FastAPI
- **Frontend:** React.js
- **Database:** PostgreSQL
- **ML Engine:** Scikit-learn + Isolation Forest
- **Cloud Scanner:** Boto3 (AWS)
- **Network:** Scapy
- **IaC:** Terraform
- **CI/CD:** GitHub Actions
- **Container:** Docker

## 📊 Trust Score System
| Score | Status | Meaning |
|-------|--------|---------|
| 850+ | 🟢 Safe | Clean as a whistle |
| 700+ | 🟡 Watch | Slightly suspicious |
| 500+ | 🟠 Alert | Needs attention |
| 300+ | 🔴 Danger | Intervention required |
| 0-299 | 💀 Critical | Shut it down NOW |

## 🚀 Getting Started
```bash
git clone https://github.com/shivanimanchanda26-arch/watchdog.git
cd watchdog
docker-compose up
```

## 📁 Project Structure
