# Self-Healing AI Infrastructure — The Written Case Study

*A production case study by Harbour Frameworks. Self-hosted n8n + Google Gemini. 90 days in production, survived deliberate destructive testing, and knows when to ask a human.*

> **Draft status (Jul 21):** body pulled forward from the Tue Jul 22 schedule slot. Numbers marked ⚠️ are interview-stated, not yet screenshot-backed — verify before publish.

---

## The problem

The default business model in technical contracting is the maintenance trap: *"We built it. Here's the invoice. And you'll need our maintenance contract to keep it running — and if you ever hire someone else, they'll tell you it has to be rebuilt from scratch."* Most freelancers won't say that out loud, because their income depends on it.

I started where a lot of people start — no-code tools like Zapier. Vendor lock-in hit fast: the moment I wanted to wire in a custom LLM API, it became a fight against the platform instead of a build. So I set a different goal: prove I could build AI automation on infrastructure I fully own — the kind a client can take over, extend, or run themselves — and prove it holds up under real stress.

## What I built

A self-hosted n8n instance running in Docker, with Google Gemini as the reasoning layer. Every ~60 seconds, the agent checks the things that break — HTTP endpoints, Docker container state, host processes. When something's wrong, it doesn't just alert. It asks Gemini to diagnose the root cause, with stated reasoning, using real tools: HTTP health checks and SSH into the host through locked-down n8n sub-workflows.

The whole thing runs on my own local server. That matters for honesty: "production" here means a real system under real load for 90 days, not an enterprise customer deployment. Stating it that way is the point — it's a proof-of-competence build, and it's genuinely been battle-tested.

The instance it runs inside has handled **230,867 production executions at a 0.1% failure rate** (222 failures total) — this agent is one hardened workflow within that fleet.

## The safety model: bounded authority, like an employee

This is the part that separates an agent you can run in production from one you can't.

The agent has a **defined scope** — a clear line between what it may do on its own and what it may not. Inside that scope (restart a failed service, clear a stuck process, isolate a container that falls outside a protected boundary), it acts. Anything **outside that scope, or inside a scope that was never defined for it**, it stops and asks — exactly the way a good employee knows the edges of their own authority and escalates past them instead of guessing.

When it escalates, it doesn't dump a stack trace at you. It runs a summarization skill that explains, in plain language over Telegram, *what the issue is and how it came about* — then proposes the specific fix and its reasoning, and waits for a yes/no before touching anything protected.

The AI is given **controlled authority, not unlimited access.** No surprise changes to anything that matters. No 3 AM wake-ups.

## The memorable failure

The lesson that shaped the whole design came from getting it wrong.

I ran a server software update without telling the agent, and let a Python script scan directories for incompatibilities. The agent saw a process doing broad directory traversal, read it as threat-like behavior, and killed it. That interrupted my own work for the better part of a day.

It wasn't malfunctioning — it was doing its job *too well, without context.* That incident is why confidence thresholds and human escalation for uncertain cases exist in the current version. A system that can act on your infrastructure needs to know the difference between "I'm sure" and "I should ask." Learning that the hard way is what turned a clever demo into something I'd actually trust in production.

## Proof: 90 days of deliberate stress testing

To prove it was real, I attacked it on purpose.

- **Docker force-stop + port hijack.** I stopped the demo "website" container and occupied its port (8090) with a rogue `python3 -m http.server`. The agent detected the HTTP failure, investigated with Docker and CLI tools, and correctly identified *both* the stopped container **and** the specific process (PID 7892) holding the port. Killing an unknown host process was outside its auto scope — so it summarized the situation to Telegram and proposed the exact two-command recovery (`kill 7892; docker start website`), then waited for approval before executing. Clean recovery once approved.
- **Script kill.** I force-killed a monitoring script. The agent noticed the service degradation, diagnosed it from logs and the process list, and restored it.
- **Network sever.** I simulated an outage at the network layer. The agent fell back to historical knowledge and predefined recovery protocols and alerted over Telegram. Core design rule: **recovery must never introduce a new single point of failure.**

The port-hijack test surprised me most — it chained diagnostics to pinpoint the exact conflicting process, not just "the site is down."

## The physical failsafes

Underneath the software sit two hardware failsafes, built on industrial control logic (Siemens LOGO!) from my machine-building background:

- A **power & network watchdog** — a physical actuator wired to the server's power button, driven by conditional logic that checks whether the machine has power and is on the network, and physically powers it back on if that check fails.
- A **physical AI kill switch** — the local LLM runs off an external drive; the code word "kill" over Telegram triggers a root-level eject and then physically de-powers the drive bay, so a compromised host can't override the disconnect.

(Full detail on the deck, Slide 7 — "The Failsafe That Isn't Software.")

## Logging and reporting

Every run produces an n8n execution log plus structured JSON output — status, diagnosis, actions taken, recovery result, timestamps. Issues and fixes surface as plain-language Telegram summaries, so the state of the system is legible without digging through logs.

## Limitations (stated plainly)

- Occasional false positives, tuned down over time (⚠️ ~1–2/week early on, per my own logs — verify exact figure).
- Depends on n8n and Gemini being available.
- Single self-hosted node — not multi-node high-availability in this version.

## Before / after

- **Before:** routine manual checks and reactive firefighting when something broke.
- **After:** proactive detection in under a minute, mostly autonomous recovery inside scope, and clear human approval for everything outside it. Routine maintenance dropped from hours a week to near-zero. (⚠️ recovery-time figures — detection <60s, recovery 1–3 min — are workflow-level observations, distinct from the 0.03s average node run-time on the dashboard.)

## What surprised me most

How quickly the agent got sharper as I evolved its prompts and scope — and how a simple, bounded-authority model turned what could have been chaos into reliable autonomy. The hard part wasn't making it act. It was teaching it when *not* to.

## What this proves

I can design, build, and production-harden AI automation that reduces real toil, survives deliberate stress, and respects human oversight — the exact skillset an agency needs when it hands AI real work. Not a vendor-locked black box. A system I own and can defend line by line.

---

**How I work with clients:** define the system → build and deploy under your ownership → stabilize against real usage → hand off something your team can run, extend, or keep managed. You hire once. You own the system. You're not chained to anyone.

**Contact** — Upwork: `~01aa427689eacf68eb` · Email: `harbourframeworks@gmail.com` · Walkthrough (Loom): *coming soon*
