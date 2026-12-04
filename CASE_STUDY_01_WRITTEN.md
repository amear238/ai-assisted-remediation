# AI-Assisted Remediation — The Written Case Study

*Built by Amear B. Ahmad under his freelance practice, Harbour Frameworks. Self-hosted n8n and Google Gemini, run on my own server from April to July 2026.*

---

## The problem

I started where a lot of people start, with no-code tools like Zapier. Vendor lock-in hit fast: the moment I wanted to wire in a custom LLM API, it became a fight against the platform instead of a build. So I set a different goal: build AI automation on infrastructure I fully own, the kind someone else can take over, extend, or run, and test it by breaking it on purpose.

## What I built

A self-hosted n8n instance running in Docker, with Google Gemini as the reasoning layer. Every 5 minutes (the saved schedule), the agent checked a web service running in Docker on my server. When the check failed, it asked Gemini to diagnose the root cause, with stated reasoning, using two tools: an HTTP health check and SSH into the host through n8n sub-workflows.

It ran on my own server for about 90 days. Not an enterprise customer deployment. It's a proof-of-competence build.

## The safety model: designed to wait for approval

In the saved version, the agent's instructions forbid running any fix or modifying command until I approve it. When it finds a problem, it sends a plain-language summary over Telegram, covering what the issue is and how it came about, with the specific fix and its reasoning, and waits for my approval. During testing I also ran the agent with a fail-safe to act on its own.

## The memorable failure

I ran a server software update without telling the agent, and let a Python script scan directories for incompatibilities. The agent saw a process doing broad directory traversal, read it as threat-like behavior, and killed it. That interrupted my own work for the better part of a day.

It wasn't malfunctioning; it had no context for the update. That incident is why the agent escalates to a human. In the saved version of the workflow, it asks for approval before any fix.

## Three deliberate failure tests

- **Docker force-stop + port hijack.** I stopped the demo "website" container and occupied its port (8090) with a rogue `python3 -m http.server`. The agent detected the HTTP failure, investigated with Docker and CLI tools, and correctly identified *both* the stopped container **and** the specific process (PID 7892) holding the port. It summarized the situation to Telegram and proposed the exact two-command recovery (`kill 7892; docker start website`), then waited for approval before executing.
- **Script kill.** I force-killed a monitoring script. The agent noticed the service degradation and diagnosed it from logs and the process list.
- **Network sever.** I simulated an outage at the network layer. The agent detected and reported it.

The port-hijack test surprised me most: it chained diagnostics to pinpoint the exact conflicting process.

These are my own account of the tests. n8n deleted the finished runs, so the run history can't confirm them. The Telegram escalation from the port-hijack test is the surviving record.

## The physical failsafes

Underneath the software sit two hardware failsafes, built on industrial control logic (Siemens LOGO!) from my machine-building background:

- A **power & network watchdog** — a physical actuator wired to the server's power button, driven by conditional logic that checks whether the machine has power and is on the network, and physically powers it back on if that check fails.
- A **physical AI kill switch** — by my own account, the agent first ran on a local model stored on an external drive, and I moved it to Gemini during the build. The kill switch was designed for that drive: the code word "kill" over Telegram was meant to trigger a root-level eject and then physically de-power the drive bay, so a compromised host couldn't override the disconnect.

(Full detail on the deck, Slide 6 — "The Failsafe That Isn't Software.")

## Logging and reporting

Each check returned structured output through a parser, including the fields shown in the escalation: website status, message, whether approval is needed, and the commands requested. Issues surfaced as plain-language Telegram messages.

## Limitations (stated plainly)

- It checked one web service.
- The April port-hijack escalation had Approve and Decline buttons. The last saved version of the workflow has an Approve button only.
- The approval rule is in the agent's instructions. Whether the SSH sub-workflow also blocks unapproved commands is unconfirmed.
- The agent has been switched off since July 2026.
- Occasional false positives.
- Depends on n8n and Gemini being available.
- Single self-hosted node — not multi-node high-availability.

---

**Contact:** Amear B. Ahmad · bani.amear@gmail.com
