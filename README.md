<h1 align="center">Hi, I'm Advait Pathak</h1>

<h3 align="center">AI Security & Security Engineering • AppSec • DevSecOps<br/>B.E. CSE (Cyber Security) ’28 @ MSRIT, Bengaluru</h3>

<p align="center">
  <a href="https://github.com/patadv24">
    <img src="https://img.shields.io/badge/GitHub-patadv24-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
  <a href="https://www.agensi.io/skills/security-ioc-triage-ip-domain-hash">
    <img src="https://img.shields.io/badge/Agensi-Live%20Skill-0EA5E9?style=for-the-badge" alt="Agensi Skill">
  </a>
  <a href="https://www.linkedin.com/in/advait-pathak-725584459/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg" />
  <source media="(prefers-color-scheme: light)" srcset="light_mode.svg" />
  <img alt="patadv24's GitHub profile" src="dark_mode.svg" />
</picture>

---

## About Me

I'm a 3rd-year **CSE (Cyber Security)** student at **M.S. Ramaiah Institute of Technology (MSRIT), Bengaluru**.  
I learn by **building, breaking, and hardening real security software** — focused on **AI/MCP security tooling**, **shift-left DevSecOps**, and **application security**.

---

## Featured Projects

### [Security MCP Server (`v1.0.0`)](https://github.com/patadv24/MCP-Security-Server)
[![CI](https://github.com/patadv24/MCP-Security-Server/actions/workflows/ci.yml/badge.svg)](https://github.com/patadv24/MCP-Security-Server/actions/workflows/ci.yml)
[![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/patadv24/MCP-Security-Server/blob/master/LICENSE)

Python **Model Context Protocol (MCP)** server exposing standardized IOC triage tools (IPv4/IPv6, DNS, hashes, domains) with optional VirusTotal v3 enrichment.
- Privacy-first: blocks external lookups for non-routable/RFC 1918 IPs, supports `external_lookup=false`, and strips raw IOCs/URLs from logs.
- Hardened with TTL caching, configurable rate limiting, URL encoding, **52 offline `pytest` tests**, `ruff`, `pip-audit`, and a non-root `Dockerfile`.
- Published as a free agent skill on [**Agensi.io**](https://www.agensi.io/skills/security-ioc-triage-ip-domain-hash).

### [CVE Watchlist API — DevSecOps Pipeline (`v2.0.0`)](https://github.com/patadv24/cve-watchlist-api)
[![DevSecOps CI](https://github.com/patadv24/cve-watchlist-api/actions/workflows/devsecops.yml/badge.svg)](https://github.com/patadv24/cve-watchlist-api/actions/workflows/devsecops.yml)
[![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/patadv24/cve-watchlist-api/blob/main/LICENSE)

Java 17 / Spring Boot REST API taken through a full **DevSecOps & Kubernetes pipeline**.
- Automated **JUnit 5 / MockMvc** tests, **Gitleaks** secret scanning, **Semgrep** SAST, **Trivy** container/FS scanning (SARIF), and **Syft** CycloneDX SBOM generation.
- Multi-stage non-root `Dockerfile` + hardened Kubernetes Deployment (`readOnlyRootFilesystem`, dropped capabilities, `NetworkPolicy`, liveness/readiness probes).

### [Python Network Sniffer v2.0](https://github.com/patadv24/network-sniffer)
Multithreaded **Scapy** packet capture and DNS monitoring utility with producer-consumer queue processing, traffic filtering, live stats, and session logging.

---

## Tech Stack

- **Languages:** Python · Java · C · Bash
- **Security & DevSecOps:** Model Context Protocol (MCP) · Threat Intelligence / IOC Analysis · Trivy · Semgrep · Gitleaks · Syft (SBOM) · Scapy · Wireshark
- **Cloud / Delivery:** Docker · Kubernetes · GitHub Actions · Jenkins · Ansible · Maven · Linux · Git

---

## Currently Building
- Hardening **MCP/LLM agent tool boundaries** (prompt injection, tool poisoning, rug-pull detection)
- Shift-left **CI/CD security** & Kubernetes runtime hardening
- Open to **AI Security, AppSec, DevSecOps & Security Engineering internships** (Class of 2028)
