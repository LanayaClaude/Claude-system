# Security Overview

This document describes the **security architecture**, the **access-control flow**, and the **security testing program** for the system. It is intentionally generic — it contains no hostnames, addresses, credentials, account identifiers, or product/version details.

---

## 1. Security Architecture — Defense in Depth

The system is protected by five independent layers. An intruder must defeat each one in turn before reaching the application core; every layer is an independent control, so a single weakness does not lead to compromise.

| # | Layer | Representative controls | Status |
|---|-------|--------------------------|--------|
| 1 | **Network Perimeter** | Default-deny firewall · restricted ingress · intrusion prevention · management access on a private network only | Active |
| 2 | **Identity & Access** | Key-based authentication only · password sign-in disabled · administrative access gated behind a private VPN | Active |
| 3 | **Host Hardening** | Services run with least privilege · operating-system sandboxing · automated security patching | Active |
| 4 | **Data & Secrets** | Encrypted off-site backups · tightly restricted file permissions · rotated credentials · no plaintext secrets | Active |
| 5 | **Application Core** | Critical gateway isolated from the public internet · deterministic safety controls · input-injection protection · application-level sign-in | Active |

```mermaid
flowchart TB
  subgraph L1["1 · Network Perimeter"]
    subgraph L2["2 · Identity & Access"]
      subgraph L3["3 · Host Hardening"]
        subgraph L4["4 · Data & Secrets"]
          CORE["5 · Application Core<br/>(deterministic safety + injection protection)"]
        end
      end
    end
  end
```

---

## 2. Security Access Flow

Every inbound connection is filtered gate by gate. It proceeds only if it clears each control; otherwise it is stopped at that gate.

```mermaid
flowchart TD
  A([Inbound connection]) --> G1{On the trusted<br/>private network?}
  G1 -- No --> R1[/"Blocked — default-deny firewall<br/>server is not reachable"/]
  G1 -- Yes --> G2{Presents a valid<br/>cryptographic key?}
  G2 -- No --> R2[/"Rejected — no password<br/>sign-in exists"/]
  G2 -- Yes --> G3{Action allowed for a<br/>least-privilege service?}
  G3 -- No --> R3[/"Contained — OS sandbox<br/>blocks escalation"/]
  G3 -- Yes --> G4{Reaching the<br/>critical gateway?}
  G4 -- "Attempted" --> R4[/"Isolated — gateway answers<br/>locally only, never the network"/]
  G4 -- Authorised --> CORE([Protected core])
  CORE --> S["Deterministic safety controls<br/>+ input-injection protection"]
```

---

## 3. Security Testing & Assessment

Seven assessments were conducted across infrastructure, resilience, dependency, and application layers. Two findings were surfaced; both were remediated. None remain open.

| Summary | Count |
|---|---|
| Assessments conducted | **7** |
| Findings surfaced | **2** |
| Findings remediated | **2** |
| Findings still open | **0** |

| # | Assessment | Scope | Result | Status |
|---|------------|-------|--------|--------|
| 1 | **Firewall Attack Simulation** | Port scan from internal and remote vantage points | Only intended ports reachable; core gateway invisible | ✅ Clear |
| 2 | **Full Penetration Test** | External scan + authenticated host audit (authentication, intrusion prevention, exposed services, privilege escalation, secret permissions) | 1 medium finding (unauthenticated internal dashboard) → remediated | 🛠 Fixed |
| 3 | **Backup Restore Drill** | Decrypt and restore the most recent encrypted backup | Backup decrypts and restores cleanly | ✅ Clear |
| 4 | **Dependency Vulnerability Scan** | Audit of all third-party libraries for known CVEs | 6 CVEs found in the web-framework dependencies → patched; re-scan clean | 🛠 Fixed |
| 5 | **Secret-Exposure Scan** | Full source-history scan for leaked credentials | No secrets found; secret files never committed | ✅ Clear |
| 6 | **SQL Injection Audit** | Review of every dynamically built database query | All values parameterized; dynamic SQL uses only internal/whitelisted identifiers | ✅ Clear |
| 7 | **Stored-XSS Audit** | Review of untrusted data rendered in the UI | External content is HTML-escaped; other fields are internal | ✅ Clear |

```mermaid
flowchart LR
  T[Security Testing Program] --> I[Infrastructure]
  T --> R[Resilience]
  T --> D[Dependencies]
  T --> AP[Application]
  I --> I1[Firewall Attack Simulation ✅]
  I --> I2[Full Penetration Test 🛠]
  R --> R1[Backup Restore Drill ✅]
  D --> D1[Dependency CVE Scan 🛠]
  AP --> A1[Secret-Exposure Scan ✅]
  AP --> A2[SQL Injection Audit ✅]
  AP --> A3[Stored-XSS Audit ✅]
```

---

## 4. Remediations Applied

- **Authentication added** to the internal dashboard (closes the penetration-test finding).
- **Dependency CVEs patched** across the web-framework stack; a follow-up scan confirmed zero known vulnerabilities.
- **Backup files hardened** to owner-only permissions.

## 5. Outstanding (owner actions — not test findings)

- Enable **multi-factor authentication** on remote/administrative access.
- Apply the **scheduled operating-system maintenance updates**.
- Before any production / real-asset go-live: confirm **provider-account MFA** and a **least-privilege integration key**.

---

*This is a point-in-time summary of validated security controls. Security is continuous — assessments are intended to be re-run periodically to catch drift.*
