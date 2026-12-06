# 🛡️ RDP Brute-Force Detection — Wazuh SIEM Home Lab

>demonstrating end-to-end log collection and alerting: a Windows endpoint forwarding security events to Wazuh, validated against a simulated RDP brute-force attack.

---

## 📐 Lab Architecture

| Role | Hostname | IP Address | Credentials |
|---|---|---|---|
| 🖥️ Host (RDP client) | `senpai` | `192.168.56.1` | `senpai\3bood` |
| 🎯 Victim VM (Windows) | `windows` | `192.168.56.102` | `vboxuser` / `1234` |
| 🗡️ Attacker VM (Kali) | `kali` | `192.168.56.101` | `kali` |
| 📊 SIEM | Wazuh Server | — | — |

All three VMs sit on the same VirtualBox host-only network, isolated from the home network.

```
┌─────────────┐        ┌──────────────┐        ┌─────────────┐
│  Kali Linux │ ──────▶│   Windows    │───────▶│    Wazuh    │
│  (attacker) │  RDP   │   (victim)   │  logs  │   (SIEM)    │
│ .56.101     │        │   .56.102    │        │             │
└─────────────┘        └──────────────┘        └─────────────┘
       ▲                                               │
       │                                               ▼
  hydra brute-force                          alerts & events viewed
                                              from host browser
```

---

## 🎯 Objective

Prove that:
1. Windows security events reach Wazuh reliably.
2. A legitimate RDP login (success + failure) is correctly logged.
3. An RDP brute-force attack is both **detectable** and produces a **visible defensive effect** (account lockout).

---

## 🪜 Test Plan

| # | Step |
|---|---|
| 1 | Add the Windows VM as a Wazuh agent |
| 2 | Confirm log ingestion is working |
| 3 | Manually test RDP login (failed + successful) and verify events |
| 4 | Confirm RDP port is reachable from Kali (`nmap`) |
| 5 | Simulate an RDP brute-force attack using Hydra |
| 6 | Confirm the brute-force is logged and alerted on in Wazuh |

---

## 1️⃣ Deploying the Wazuh Agent

**Path:** `Endpoints → Deploy new agent`

Filled in the Windows VM's details and let the agent install and register.

![Agent deployed and connected](screenshots/284-agent-connected.png)

✅ **Result:** agent shows as **Active** in the Wazuh dashboard.

---

## 2️⃣ Confirming Log Ingestion

**Path:** `Threat Hunting → Events`

Raw events from the Windows VM are visible and flowing into Wazuh.

![Events arriving from Windows VM](screenshots/285-events-flowing.png)

✅ **Result:** telemetry pipeline (Windows → Wazuh) confirmed working.

---

## 3️⃣ Manual RDP Login Test

From the host (`senpai\3bood`, `192.168.56.1`):

```
Win + R → mstsc → 192.168.56.102 → Connect
```

![RDP connection prompt](screenshots/286-rdp-prompt.png)

Attempted **3 wrong passwords**, then **1 correct one**, to generate both failure and success events.

![Login attempts from the host](screenshots/287-login-attempts.png)

**Resulting events in Wazuh:**

![Logon events captured](screenshots/288-logon-events.png)

Expanding a failed-logon event shows the full detail — source host, target account, logon type:

![Expanded failed logon event](screenshots/289-expanded-event.png)

And the successful logon looks like this:

![Successful logon event](screenshots/290-successful-logon.png)

✅ **Result:** both failed and successful RDP logons are correctly captured, with source and account detail intact.

---

## 4️⃣ Confirming RDP Is Reachable (from Kali)

Before attacking, confirmed the port was actually open from the attacker's perspective:

```bash
nmap -p 3389 192.168.56.102
```

---

## 5️⃣ Simulating the Brute-Force Attack

From Kali, against the victim's `vboxuser` account:

```bash
hydra -l vboxuser -P /usr/share/wordlists/rockyou.txt -t 1 -W 2 rdp://192.168.56.102
```

This generated a rapid series of failed logon attempts, all sourced from the Kali VM:

![Multiple failed logon attempts from Kali](screenshots/295-bruteforce-events.png)

Expanding one of the events confirms the source is the attacker machine, not the host:

![Expanded brute-force event showing Kali as source](screenshots/296-expanded-attacker-event.png)

---

## 6️⃣ Confirming Defensive Effect — Account Lockout

Attempting to log back in from the legitimate host (`senpai\3bood`) after the brute-force run:

![Account locked out after brute-force](screenshots/293-account-locked.png)

🔒 **Result:** `vboxuser` is now locked out. Windows' account-lockout policy kicked in as a direct result of Kali's repeated failed attempts — a real, observable defensive side-effect of the attack, not just a log entry.

---

## ✅ Summary of Findings

| Test | Outcome |
|---|---|
| Agent deployment | ✅ Connected and active |
| Log ingestion | ✅ Events flowing from Windows → Wazuh |
| Manual RDP login (success/fail) | ✅ Both logged with full source/account detail |
| RDP port reachability (nmap) | ✅ Open and reachable from Kali |
| Hydra brute-force simulation | ✅ Every attempt logged, source correctly attributed to Kali |
| Account lockout | ✅ Triggered as a result of the attack, confirming the policy is active |

---

## 🧰 Tools Used

`VirtualBox` · `Wazuh` · `Windows 11 (Evaluation)` · `Kali Linux` · `Hydra` · `rockyou.txt`
