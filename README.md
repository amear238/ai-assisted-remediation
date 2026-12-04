# AI-Assisted Remediation

AI-assisted diagnosis of a web service on my own server (April to July 2026), with fixes designed to wait for my approval. During testing I also ran the agent with a fail-safe to act on its own.

![Diagram of the saved loop: detect, diagnose, propose, approve, execute and verify, checked every 5 minutes, with approval before every fix.](assets/remediation-loop.png)

- **Problem:** a web service goes down, and someone has to find the cause before fixing it.
- **Tools:** n8n, Gemini, Docker, SSH, Telegram.
- **Tested:** three deliberate failure tests, by my own account; the run history can't confirm them.

Built by Amear B. Ahmad under his freelance practice, Harbour Frameworks.

---

## Results

| 90 days | 3 deliberate failure tests | 5 minutes |
|:---:|:---:|:---:|
| On my own server, April to July 2026 | All three detected and reported (my account) | Check interval in the saved workflow |

---

## What it does

Every 5 minutes, the agent checked a web service running in a Docker container on my server. When the check failed, it investigated the host over SSH, diagnosed the root cause with stated reasoning, and proposed the exact commands to fix it. It was designed to send all of that to me over Telegram and **wait for approval before running any fix**. During testing I also ran the agent with a fail-safe to act on its own.

---

## The pattern: a closed loop with a gate in it

Six steps: **detect → diagnose → propose → GATE → execute → verify**. This build was designed with the gate in front of every fix.

```mermaid
flowchart LR
    A[Scheduled check<br/>every 5 min] --> B[Collect system state]
    B --> C{{Reasoning model}}
    C -. tool .-> T1[HTTP health check]
    C -. tool .-> T2[SSH into host]
    C -. memory .-> M[(Prior issues)]
    C --> D{Issue<br/>detected?}
    D -- no --> A
    D -- yes --> E[Draft fix + reasoning]
    E --> F[Telegram · send &amp; wait for approval]
    F -- Approve tapped --> H[Approval goes back to the model,<br/>which runs the fix over its SSH tool]
    H --> I[Confirm restored via Telegram]
    I --> A
```

- **Detect** on a fixed schedule rather than waiting for an alert, because a failure that never emits an event never gets reported.
- **Diagnose** to a root cause, for example "the container is stopped and PID 7892 is holding its port."
- **Propose** the exact remediation, the specific commands.
- **Gate.** Every fix was designed to wait for my approval over Telegram.
- **Execute** the approved commands over SSH.
- **Verify** and report the result to Telegram in plain language.

None of this is specific to one platform. The stack this one ran on is under [Implementation](#implementation).

---

## The safety model: designed to wait for approval

In the saved version, the agent's instructions forbid running any fix or modifying command until I approve it over Telegram. It sends the issue, the proposed commands and its reasoning, then waits for my approval. During testing I also ran the agent with a fail-safe to act on its own.

A real escalation from the port-hijack test below (redacted):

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

It found the stopped container and the process holding its port, proposed a two-command recovery, and waited.

### The failsafe that isn't software

Two physical failsafes sit underneath the software, built on industrial control hardware (Siemens LOGO! / LOGO! Soft Comfort).

- **Power & network watchdog** — a physical actuator wired to the server's power button. Conditional logic checks that the machine has power and is on the network; if the check fails, the actuator presses the button and brings it back on. Recovery that doesn't depend on any software being alive to run it.
- **Physical AI kill switch** — by my own account, the agent first ran on a local model stored on an external drive, and I moved it to Gemini during the build. The kill switch was designed for that drive: the code word "kill" in Telegram was meant to trigger a root-level eject for a clean unmount, then the LOGO! controller was meant to physically de-power the drive bay, so that even a compromised host ignoring the software step would lose the drive.

I came from machining and PLC control before AI. That's where this half comes from.

---

## Three deliberate failure tests

I broke it on purpose three times, at three layers.

**1. Docker force-stop with a port hijack.** The demo "website" container was stopped and its port (8090) occupied by a rogue `python3 -m http.server`. The agent detected the HTTP failure, investigated with Docker and CLI tools, and identified *both* the stopped container and the specific process (PID 7892) holding the port. It summarised the situation to Telegram, proposed the exact two-command recovery, and waited.

**2. Script kill.** A monitoring script was force-killed. The agent noticed the service degradation and diagnosed it from logs and the process list.

**3. Network sever.** An outage was simulated at the network layer. The agent detected and reported it.

These are my own account of the tests. n8n deleted the finished runs, so the run history can't confirm them. The Telegram escalation above is the surviving record of test 1.

---

## What the run taught

### The failure that shaped the design

I ran a server software update without telling the agent, and let a Python script scan directories for incompatibilities. The agent saw a process doing broad directory traversal, read it as threat-like behaviour, and killed it. That interrupted my own work for the better part of a day. It wasn't malfunctioning; it had no context for the update.

That incident is why the agent escalates to a human. In the saved version of the workflow, it asks for approval before any fix.

Three things I carry into other builds:

- **Decide the gate first:** what, if anything, may run without a human.
- **Recovery must never introduce a new single point of failure.**
- **Escalations have to be readable:** a plain-language summary of what broke and how, not a stack trace, so the approver knows what they are approving.

---

## Implementation

Built on **self-hosted n8n** running in **Docker**, with **Google Gemini** as the reasoning layer. The agent reached the host over **SSH** through n8n sub-workflows; **Telegram** carried the approval gate. It ran on hardware I own.

| Component | Role |
|---|---|
| **Schedule Trigger** | Runs the check every 5 minutes |
| **AI Agent (Google Gemini)** | Diagnoses problems and proposes fixes with reasoning |
| **Simple Memory** | Keeps recent issues in context between checks |
| **HTTP Check Tool** | Probes the web service's health |
| **SSH tool** | Inspects the host and executes *approved* fixes |
| **Structured Output Parser** | Forces machine-checkable, well-formed decisions |
| **IF / Switch** | Route on the agent's structured output |
| **Telegram (send & wait)** | The human-in-the-loop approval channel |

### Limitations, stated plainly

- **It ran on my own server for about 90 days, watching a demo web service.** Not an enterprise customer deployment. It's a proof-of-competence build.
- It checked one web service.
- The April port-hijack escalation had Approve and Decline buttons. The last saved version of the workflow has an Approve button only.
- The approval rule is in the agent's instructions. Whether the SSH sub-workflow also blocks unapproved commands is unconfirmed.
- The agent has been switched off since July 2026.
- Depends on n8n and Gemini being available.
- Single self-hosted node — not multi-node high availability.
- Occasional false positives.

---

## Contact

Amear B. Ahmad · bani.amear@gmail.com

---

<sub>This repository documents a private system. The workflow isn't published: it ran on my own hardware with real credentials. The schedule, what it checked, and the approval instruction described here match the saved workflow. Interactive deck: [view the slides](https://amear238.github.io/ai-assisted-remediation/SLIDESHOW_BUILD/CASE_STUDY_01_Self_Healing_AI_Infrastructure_INTERACTIVE.html). Longer written version: [CASE_STUDY_01_WRITTEN.md](CASE_STUDY_01_WRITTEN.md).</sub>
