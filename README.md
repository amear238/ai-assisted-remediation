# Self-Healing AI Infrastructure

**An AI monitoring agent that watches production infrastructure every 60 seconds, diagnoses its own failures with reasoning, fixes low-risk issues within a defined scope, and escalates anything higher-risk for human approval before it touches production.**

![production](https://img.shields.io/badge/production-90_days-2dd4bf?style=flat-square)
![detection](https://img.shields.io/badge/detection_window-60s-FFCC00?style=flat-square)
![control](https://img.shields.io/badge/control-bounded_autonomy_·_HITL-22c55e?style=flat-square)
![stack](https://img.shields.io/badge/stack-n8n_·_Docker_·_Gemini_·_SSH_·_Telegram-333?style=flat-square)

> A production case study by **Harbour Frameworks**. 90 days in production · zero manual maintenance · survived destructive stress testing.

---

## Results

| 90 days | 3 destructive tests | 60 seconds |
|:---:|:---:|:---:|
| Zero manual intervention for routine operations | Survived end-to-end with full self-recovery | Maximum detection window for any failure |

---

## The problem it solves

> *"We built it. Here's the invoice. Oh, and you'll need our maintenance contract to keep it running. And if you ever want to hire someone else? They'll tell you it has to be rebuilt from scratch."*

This is the unspoken default in technical contracting — the maintenance trap. Most freelancers won't say it out loud because their business model depends on it. This system was built to prove it's a design choice, not a requirement.

## What it does

An AI monitoring agent that watches a live automation environment — the server, the application, every API credential, and every integration — **every minute**. When it finds a problem, it asks Google Gemini to diagnose what's wrong and propose a fix with reasoning. Low-risk fixes inside a pre-approved scope, it handles on its own; anything touching a protected service or carrying higher risk, it sends to the admin over Telegram and **waits for approval before acting**.

- Monitors itself every 60 seconds
- Diagnoses its own failures using AI, with stated reasoning
- Fixes low-risk issues within scope on its own — escalates anything higher-risk for human approval before executing
- Ships with documentation any developer can pick up and extend
- Runs on infrastructure you fully own

---

## Architecture

A single closed loop running on self-hosted n8n. The AI Agent has real tools (HTTP health checks, SSH into the host) and memory of past issues; a human approval gate sits between diagnosis and any change to production.

```mermaid
flowchart LR
    A[Schedule Trigger<br/>every 60s] --> B[Collect system state]
    B --> C{{AI Agent · Google Gemini}}
    C -. tool .-> T1[HTTP health check]
    C -. tool .-> T2[SSH into host]
    C -. memory .-> M[(Prior issues)]
    C --> D{Issue<br/>detected?}
    D -- no --> A
    D -- yes --> E[Draft fix + reasoning]
    E --> F[Telegram · send &amp; wait for approval]
    F --> G{Approved?}
    G -- no --> A
    G -- yes --> H[Execute fix via SSH]
    H --> I[Confirm restored via Telegram]
    I --> A
```

| Component | Role |
|---|---|
| **Schedule Trigger** | Runs the diagnostic loop every 60 seconds — never sleeps |
| **AI Agent (Google Gemini)** | Diagnoses problems and proposes fixes with reasoning |
| **Simple Memory** | Retains past issues so the system learns over time |
| **HTTP Check Tool** | Probes application and endpoint health |
| **SSH tool** | Inspects the host and executes *approved* fixes |
| **Structured Output Parser** | Forces machine-checkable, well-formed decisions |
| **IF / Switch** | Routes on "issue found?" and "approved?" |
| **Telegram (send & wait)** | The human-in-the-loop approval channel |

**Stack:** n8n (self-hosted) · Docker · Google Gemini · SSH · Telegram · API integrations

---

## The safety model: AI with boundaries, not unlimited access

The agent has a defined permission scope, and it acts accordingly:

- **Within a low-risk, pre-approved scope** it fixes things on its own — restart a failed service, clear a stuck process, isolate a container that falls outside a protected boundary.
- **For anything touching a protected service, or any higher-risk change,** it stops and asks. It sends the issue, its proposed fix, and its reasoning to Telegram and waits for a yes/no before doing anything.

The AI is given *controlled authority, not unlimited access* — that's the line between an agent you can run in production and one you can't. No surprise changes to anything that matters; no 3 AM wake-ups.

A real escalation from the 90-day run — a protected-scope action, so the agent asked first (redacted):

```
WEBSITE STATUS:      false
MESSAGE:             The website is down and is serving a directory listing
                     instead of the expected page. Investigation: the 'website'
                     Docker container is stopped (exited). A Python process
                     (PID 7892) is occupying port 8090, which is blocking the
                     container from starting correctly.
NEEDS APPROVAL:      true
COMMANDS REQUESTED:  kill 7892; /usr/local/bin/docker start website

                     [ ✕ Decline ]     [ ✓ Approve ]
```

The agent diagnosed a stopped container **and** the specific process holding its port, then proposed the exact two-command recovery — and waited.

### The failsafe that isn't software

Two physical failsafes sit underneath the software — built on industrial control hardware (Siemens LOGO! / LOGO! Soft Comfort), from my machine-building background.

- **Power & network watchdog** — a physical actuator wired to the server's power button. Conditional logic checks that the machine has power and is on the network; if the check fails, the actuator presses the button and brings it back on. Recovery that doesn't depend on any software being alive to run it.
- **Physical AI kill switch** — the local LLM runs off an external drive. The code word "kill" in Telegram triggers a root-level eject for a clean unmount, then the LOGO! controller physically de-powers the drive bay. Even if a compromised host ignored the software step, the drive still loses power — a hardware cut the AI can't override, not a software command it might ignore.

Most AI freelancers can't build this. I came from machining and PLC control before AI.

---

## Proof: 90 days of adversarial stress testing

To prove the system was real, it was attacked on purpose:

1. **Killed the running scripts**
2. **Force-shut down Docker entirely**
3. **Severed the local network connection**

In every case the agent detected the failure, diagnosed the cause, proposed the recovery steps, executed them after approval, and restored full operation. **90 consecutive days. Zero manual intervention required for routine recovery.**

Adversarial testing is what separates *"I built a thing"* from *"I built a thing that recovers under attack."* Anyone can claim uptime. Almost no one can show three deliberate failures, each recovered clean.

---

## How I work with clients

A structured handoff from problem definition to stable operation — built so system knowledge, deployment control, and operating procedures stay portable.

| Phase | What happens |
|---|---|
| **1 — System Definition** | Map the workflow, constraints, risks, and target operating model before building |
| **2 — Build & Deployment** | Build the workflow, connect the infrastructure, document every moving part, deploy under your ownership |
| **3 — Stabilization Window** | Observe real usage, catch edge cases, harden against operational failure |
| **4 — Operational Ownership** | Hand off a system your team can run, extend, or keep managed — no vendor lock-in |

**You hire me once. You own the system. You're not chained to anyone.**

---

## Contact

If reliability, control, and portability matter to you more than a demo, this is the kind of system I build.

- **Upwork:** https://www.upwork.com/freelancers/~01aa427689eacf68eb
- **Email:** harbourframeworks@gmail.com
- **Walkthrough (Loom):** _link pending_

---

<sub>This repository documents a private production system. The live workflow and infrastructure are not published — it runs on owned hardware with real credentials. The architecture, safety model, and evidence reproduced here are faithful to the running system. Interactive deck: [view the slides](https://amear238.github.io/self-healing-ai-infrastructure/SLIDESHOW_BUILD/CASE_STUDY_01_Self_Healing_AI_Infrastructure_INTERACTIVE.html).</sub>
