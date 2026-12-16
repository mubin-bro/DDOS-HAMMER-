gitv align="center">

# 🚀 Web Hammer v9.0

### Multi-Vector Load Testing & Penetration Testing Framework

[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/MubinBro/web-hammer/actions/workflows/ci.yml/badge.svg)](https://github.com/MubinBro/web-hammer/actions)
[![Version](https://img.shields.io/badge/version-9.0.0-orange.svg)](CHANGELOG.md)

**Developed by [MUBIN BRO](https://github.com/MubinBro)**

⚠️ **FOR AUTHORIZED TESTING ONLY** — Use only on systems you own or have
explicit written permission to test. See [LEGAL.md](docs/LEGAL.md).

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Vectors](#-vectors)
- [Architecture](#-architecture)
- [Configuration](#-configuration)
- [Safety & Legal](#-safety--legal)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Web Hammer** is a modular, multi-vector load testing and penetration
testing framework built for security researchers, QA engineers, and
CTF players.

It fires **10 attack vectors simultaneously** with an adaptive scheduler
that scales threads based on the target's real-time error rate.

### Who is this for?

- 🔐 **Security researchers** testing their own infrastructure
- 🧪 **QA engineers** doing capacity planning
- 🎯 **CTF players** practicing against local lab targets
- 📚 **Students** learning about DoS/DDoS defenses

---

## ✨ Features

| Feature | Description |
|---|---|
| **10 Vectors** | TCP · HTTP/1.1 · HTTPS · HTTP/2 · WebSocket · UDP · Conn-Exhaust · Slowloris · RUDY · Async |
| **Adaptive Scheduler** | Auto-ramps threads on success, backs off on error |
| **Live Stats** | Per-vector counters, PPS meter, bar graph |
| **Multi-Target** | Comma-separated hosts + ports |
| **Auto-Restart** | Crashes are caught; loop resumes |
| **Zero Dependencies** | Pure Python stdlib — no pip installs needed |
| **Docker Ready** | One command to spin up a lab |

---

## 📦 Installation

```bash
git clone https://github.com/mubin-bro/DDOS-HAMMER-.git
cd DDOS-HAMMER-
python3 --version   # must be 3.10+
