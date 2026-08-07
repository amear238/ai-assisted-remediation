# Self-Healing AI Infrastructure

**A monitoring agent that watches production infrastructure every 60 seconds, diagnoses failures with stated reasoning, fixes low-risk problems inside a defined scope, and stops for human approval before it touches anything that matters.**

![production](https://img.shields.io/badge/production-90_days-2dd4bf?style=flat-square)
![detection](https://img.shields.io/badge/detection_window-60s_max-FFCC00?style=flat-square)
![control](https://img.shields.io/badge/control-bounded_autonomy_·_HITL-22c55e?style=flat-square)
![stress tests](https://img.shields.io/badge/destructive_tests-3_·_survived-a855f7?style=flat-square)

> A production case study by **Harbour Frameworks**. 90 days in production · three deliberate attempts to break it · nothing high-risk executes without a human yes.

---

## Results

| 90 days | 3 destructive tests | 60 seconds |
|:---:|:---:|:---:|
| Zero manual intervention for routine operations | All three detected and diagnosed — recovered in scope, or escalated to a human | Maximum detection window for any failure |

---

## The problem it solves

> *"We built it. Here's the invoice. Oh, and you'll need our maintenance contract to keep it running. And if you ever want to hire someone else? They'll tell you it has to be rebuilt from scratch."*

This is the unspoken default in technical contracting — the maintenance trap. Most freelancers won't say it out loud because their business model depends on it. This system was built to prove it's a design choice, not a requirement.

## What it does

It watches a live automation environment — the server, the application, every API credential, every integration — **every minute**. When it finds a problem it diagnoses the root cause with stated reasoning and proposes an exact fix. Low-risk fixes inside a pre-approved scope, it applies on its own. Anything touching a protected service, or carrying higher risk, it sends to the admin over Telegram and **waits for approval before acting**.

---

## The pattern: a closed loop with a gate in it

Self-healing is six steps. Whether it survives contact with production comes down to one of them — where the gate sits, and what is allowed through it without a human.

**detect → diagnose → propose → GATE → execute → verify**

```mermaid
flowchart LR
    A[Scheduled check<br/>every 60s] --> B[Collect system state]
    B --> C{{Reasoning model}}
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

What each step has to get right, and what most builds get wrong:

- **Detect** on a fixed interval, not on an alert you hope fires. A failure that never emits an event is the failure that takes the weekend. Here the loop runs every 60 seconds, so 60 seconds is the *maximum* time any failure can sit undetected.
- **Diagnose** to a root cause you can read. "The site is down" is a monitor. "The container is stopped and PID 7892 is holding its port" is a diagnosis, and only one of those can be acted on.
- **Propose** an exact remediation — the specific commands — not a notification that hands the problem back to you.
- **Gate.** The scope boundary is the whole design. Inside it the agent acts; outside it, it stops and asks. Getting this line in the right place is what separates an agent you can leave running from one you can't.
- **Execute** through the same tools a human would use, so every action is auditable after the fact.
- **Verify** and report in plain language, so the system's state is legible without digging through logs.

None of that is specific to one automation platform. The loop, the scope boundary, and the escalation contract are the engineering. The orchestrator underneath is an implementation choice — and the exact stack this one runs on is named in full under [Implementation](#implementation) below.

---

## The safety model: AI with boundaries, not unlimited access

The agent has a defined permission scope, and it acts accordingly:

- **Within a low-risk, pre-approved scope** it fixes things on its own — restart a failed service, clear a stuck process, isolate a container that falls outside a protected boundary.
- **For anything touching a protected service, or any higher-risk change,** it stops and asks. It sends the issue, its proposed fix, and its reasoning to Telegram and waits for a yes/no before doing anything.

Controlled authority, not unlimited access. That's the line between an agent you can run in production and one you can't. No surprise changes to anything that matters; no 3 AM wake-ups.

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

It diagnosed a stopped container **and** the specific process holding its port, proposed the exact two-command recovery — and waited.

### The failsafe that isn't software

Two physical failsafes sit underneath the software, built on industrial control hardware (Siemens LOGO! / LOGO! Soft Comfort).

- **Power & network watchdog** — a physical actuator wired to the server's power button. Conditional logic checks that the machine has power and is on the network; if the check fails, the actuator presses the button and brings it back on. Recovery that doesn't depend on any software being alive to run it.
- **Physical AI kill switch** — the local LLM runs off an external drive. The code word "kill" in Telegram triggers a root-level eject for a clean unmount, then the LOGO! controller physically de-powers the drive bay. Even if a compromised host ignored the software step, the drive still loses power — a hardware cut the AI can't override, not a software command it might ignore.

I came from machining and PLC control before AI. That's where this half comes from.

---

## Proof: 90 days of adversarial stress testing

To prove the system was real, it was attacked on purpose — three times, three different layers.

**1. Docker force-stop with a port hijack.** The demo "website" container was stopped and its port (8090) occupied by a rogue `python3 -m http.server`. The agent detected the HTTP failure, investigated with Docker and CLI tools, and identified *both* the stopped container and the specific process (PID 7892) holding the port. Killing an unknown host process sat outside its auto scope, so it summarised the situation to Telegram and proposed the exact two-command recovery — then waited. Clean recovery once approved.

**2. Script kill.** A monitoring script was force-killed. The agent noticed the service degradation, diagnosed it from logs and the process list, and restored it.

**3. Network sever.** An outage was simulated at the network layer. The agent fell back to historical knowledge and predefined recovery protocols and alerted over Telegram. Core design rule: **recovery must never introduce a new single point of failure.**

**90 consecutive days. Zero manual intervention required for routine recovery.**

Adversarial testing is what separates *"I built a thing"* from *"I built a thing that recovers under attack."* Anyone can claim uptime. Almost no one can show three deliberate failures, each one detected and reported — recovered inside a defined scope, or escalated to a human.

---

## What 90 days actually taught

### The failure that shaped the design

I ran a server software update without telling the agent, and let a Python script scan directories for incompatibilities. The agent saw a process doing broad directory traversal, read it as threat-like behaviour, and killed it. That interrupted my own work for the better part of a day.

It wasn't malfunctioning. It was doing its job *too well, without context.*

That incident is why confidence thresholds and human escalation for uncertain cases exist in the current version. A system that can act on your infrastructure has to know the difference between "I'm sure" and "I should ask." Learning it the hard way is what turned a clever demo into something I'd run in production.

Three things carried over into how I build for clients:

- **The gate is a design decision, not a safety blanket.** Put it in the wrong place and you either get an agent that can't help or an agent that can hurt you. Deciding what may run unattended is the first conversation, not the last.
- **Recovery must never introduce a new single point of failure.** If the recovery path can itself go down, it isn't a recovery path.
- **Escalations have to be readable.** The agent sends a plain-language summary of what broke and how it got there, not a stack trace. A gate nobody understands gets approved blindly, which is the same as having no gate.

---

## Implementation

What this particular system runs on:

![stack](https://img.shields.io/badge/stack-n8n_·_Docker_·_Gemini_·_SSH_·_Telegram-333?style=flat-square)

Built on **self-hosted n8n** running in **Docker**, with **Google Gemini** as the reasoning layer. The agent reaches the host over **SSH** through locked-down sub-workflows; **Telegram** carries the approval gate. It runs on hardware I own.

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

### Limitations, stated plainly

- **"Production" here means a real system under real load for 90 days, on infrastructure I own** — not an enterprise customer deployment. It's a proof-of-competence build, and it has genuinely been stress-tested. Both halves of that are true and I'd rather say so than let you find out.
- Depends on n8n and Gemini being available.
- Single self-hosted node — not multi-node high availability in this version.
- Occasional false positives, tuned down over the run.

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

Start with a free discovery conversation. Tell me what's breaking or what's eating hours, and I'll tell you what it looks like fixed — and whether I'm the right person to build it. Mapping the full technical solution is a paid scoping engagement; finding out whether we should work together isn't.

- **Upwork:** https://www.upwork.com/freelancers/~01aa427689eacf68eb
- **Email:** harbourframeworks@gmail.com
- **Walkthrough (Loom):** _link pending_

---

<sub>This repository documents a private production system. The live workflow and infrastructure are not published — it runs on owned hardware with real credentials. The architecture, safety model, and evidence reproduced here are faithful to the running system. Interactive deck: [view the slides](https://amear238.github.io/self-healing-ai-infrastructure/SLIDESHOW_BUILD/CASE_STUDY_01_Self_Healing_AI_Infrastructure_INTERACTIVE.html). Longer written version: [CASE_STUDY_01_WRITTEN.md](CASE_STUDY_01_WRITTEN.md).</sub>
