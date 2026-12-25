# 🛡️ Agent Guard

**A lightweight, deterministic guardrail proxy for AI coding agents.**  
*Protecting your websites, apps, and local environments from runaway LLM actions.*
### 💡 Why I Built This
I’m an electronics and engineering student, and lately I keep seeing the same problem everywhere: AI coding agents (like Claude Code, OpenClaw, Cursor, and local CLI agents) are getting crazy fast at building websites and applications—until one hallucinated command wipes a database, leaks an `.env` file, or breaks 30 files in an infinite retry loop.

**Agent Guard** is my attempt to give back to the developer community by building a simple, zero-bloat safety layer between autonomous AI agents and your real workspace. You keep the speed of AI, without trusting an LLM to police itself.

---

### 🚨 The Problem
Giving an AI agent direct shell, file-system, and browser access introduces real risks:
* **Destructive commands:** Accidental `rm -rf`, force-pushes to `main`, or unconfirmed database drops.
* **Secret leaks:** Agents reading `.env` files, SSH keys, or API tokens and sending them to external endpoints.
* **Prompt injection:** Malicious instructions hidden inside scraped websites, logs, or GitHub issues hijacking your local tools.
* **Runaway loops:** Agents editing the same broken file 20 times and burning through API credits.

---

### ⚙️ How It Works (Core Features)
Agent Guard acts as a deterministic wrapper around your agent workflow—enforcing hard-coded rules that the AI cannot talk its way around:

- [x] **Project Architecture & Threat Model**
- [ ] **Command Firewall:** Blocks high-risk shell commands and requires explicit terminal approval (`[y/N]`) before execution.
- [ ] **Blast-Radius Lock:** Restricts file writes strictly to your active project folder and blocks access to sensitive files (`.env`, `.ssh`, credentials).
- [ ] **Auto Git Checkpoints:** Takes an instant shadow snapshot before every agent turn so you can roll back broken changes with one command (`agent-guard undo`).
- [ ] **Loop & Token Circuit Breaker:** Automatically pauses execution if an agent repeats the same failing action more than 3 times.

---

### 🚀 Planned Usage
Once the core CLI wrapper is shipped, running any agent safely will look like this:

```bash
# Wrap 
