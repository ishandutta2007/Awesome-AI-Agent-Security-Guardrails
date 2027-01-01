<p align="center">
  <img src="assets/banner.svg" alt="Awesome AI Agent Security & Guardrails Banner" width="100%" />
</p>

# Awesome AI Agent Security & Guardrails

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🛡️ Top AI Agent Security, LLM Guardrails & Sandboxing Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Agent Runtime Protection, Prompt Injection Defense, MCP Server Security, Tool-Call Governance & MicroVM Sandboxing*  
**Last updated: January 2027**

This repository is a comprehensive directory of **enterprise SaaS platforms** and **open-source projects** for **AI Agent Security & LLM Guardrails**. These tools protect autonomous AI agents, coding assistants (Cursor, Claude Code), MCP servers, and production LLM pipelines from prompt injections, jailbreaks, PII/secret leaks, unauthorized tool executions, and supply-chain vulnerabilities.



**Examples** include JFrog Agent Guard, Lakera Guard, Protect AI, NVIDIA NeMo Guardrails, Guardrails AI, CalypsoAI, Arthur Shield, HiddenLayer, Aporia, and Patronus AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, local-first tool-call firewalls, programmable policy enforcement, and microVM agent sandboxing — ideal for security engineers, AI architects, and developers building safe agentic workflows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI security and guardrails market is estimated at **$1.5B–$2.5B+ in 2026–2027** and is expanding rapidly alongside enterprise adoption of autonomous agents and MCP workflows. The sector is **moderately fragmented**, with a wave of specialized startups (Lakera, HiddenLayer, Arthur, Patronus AI) competing alongside major cybersecurity incumbents (Palo Alto Networks, F5, JFrog) that are actively consolidating the space through acquisitions.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[JFrog Agent Guard](https://jfrog.com/ai-security/)** | Enterprise AI supply chain and runtime governance solution enforcing approved MCP servers, agent skills, and plugins across coding agents. | `$50/mo` (Pro) | `2 GB storage, 10 GB transfer/mo` | `~$4.2B market cap / ~$430M+ ARR` |
| **[Protect AI](https://protectai.com)** | End-to-end AI security platform providing model scanning, runtime threat detection, and vulnerability management across agentic pipelines. | `~$500/mo` (Enterprise PoC) | `Custom PoC / demo only (no public free tier)` | `~$700M acquisition (Palo Alto Networks)` |
| **[HiddenLayer](https://hiddenlayer.com)** | Machine learning detection and response (MLDR) platform securing AI models and autonomous agents against adversarial manipulation. | `~$500/mo` (Enterprise est.) | `Custom PoC / demo only (no public free tier)` | `~$200M+ est. valuation ($50M+ raised)` |
| **[Arthur Shield](https://arthur.ai)** | Real-time firewall and observability layer for generative AI that detects hallucinations, PII leakage, and prompt attacks. | `$60/mo` (Premium) | `Up to 4 use cases, 2 projects, 7-day retention` | `~$200M est. valuation ($60M raised)` |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance platform offering customizable inference-level guardrails, adversarial red-teaming, and compliance monitoring. | `~$500/mo` (Enterprise PoC) | `Custom PoC / demo only (no public free tier)` | `~$180M acquisition (F5)` |
| **[Lakera Guard](https://lakera.ai)** | Real-time AI security firewall protecting LLM applications and autonomous agents against prompt injections, jailbreaks, and data leaks. | `$0/mo` (Community) | `10,000 requests/mo, 8,000 tokens/prompt` | `~$100M+ est. valuation ($30M raised)` |
| **[Patronus AI](https://patronus.ai)** | Automated AI evaluation and real-time guardrail platform built to detect hallucinations, policy violations, and unsafe agent trajectories. | `~$20/mo` (Pay-as-you-go) | `$10 free API credit for test evaluations` | `~$100M est. valuation ($40M raised)` |
| **[Aporia](https://aporia.com)** | Real-time AI guardrails and observability suite enabling teams to enforce custom safety, hallucination, and data privacy policies. | `$99/mo` (Starter) | `14-day free trial (Starter features)` | `~$80M+ est. valuation (acquired by Coralogix)` |





## 🔓 Open-Source GitHub Projects

- **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)** [![GitHub stars](https://img.shields.io/github/stars/opensandbox-group/OpenSandbox?style=social&color=white)](https://github.com/opensandbox-group/OpenSandbox/stargazers)  
  Extensible, Kubernetes-ready sandbox runtime and MCP server for isolating AI agent code execution, file operations, and shell commands.

- **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA-NeMo/Guardrails?style=social&color=white)](https://github.com/NVIDIA-NeMo/Guardrails/stargazers)  
  Programmable toolkit for adding topical, safety, and security rails to conversational and tool-using LLM agents via Colang policies.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for validating LLM inputs and outputs using composable validators from the Guardrails Hub to prevent structured errors and unsafe content.

- **[AIO Sandbox](https://github.com/agent-infra/sandbox)** [![GitHub stars](https://img.shields.io/github/stars/agent-infra/sandbox?style=social&color=white)](https://github.com/agent-infra/sandbox/stargazers)  
  All-in-one Docker sandbox environment combining isolated browser, shell, file system, MCP, and VS Code server execution for autonomous agents.

- **[LlamaFirewall (Meta PurpleLlama)](https://github.com/meta-llama/PurpleLlama)** [![GitHub stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=social&color=white)](https://github.com/meta-llama/PurpleLlama/stargazers)  
  Open-source security framework featuring Prompt Guard classifiers and alignment checks to mitigate prompt injection and insecure code generation in agents.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive open-source security toolkit offering modular scanners for prompt injection, PII anonymization, toxicity, and secrets detection.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source testing and red-teaming framework for LLM agents, detecting hallucinations, prompt injections, and data leakage before production.

- **[OpenGuardrails](https://github.com/openguardrails/openguardrails)** [![GitHub stars](https://img.shields.io/github/stars/openguardrails/openguardrails?style=social&color=white)](https://github.com/openguardrails/openguardrails/stargazers)  
  Self-hosted Rust AI gateway and guardrail platform that enforces unified policies across prompts, tool calls, MCP servers, and experimental agent sandboxes.

- **[OpenAI Guardrails Python](https://github.com/openai/openai-guardrails-python)** [![GitHub stars](https://img.shields.io/github/stars/openai/openai-guardrails-python?style=social&color=white)](https://github.com/openai/openai-guardrails-python/stargazers)  
  Official open-source library wrapping OpenAI clients and the Agents SDK with configurable input/output safety tripwires and compliance checks.

- **[PROMPTPurify](https://github.com/securelayer7/PROMPTPurify)** [![GitHub stars](https://img.shields.io/github/stars/securelayer7/PROMPTPurify?style=social&color=white)](https://github.com/securelayer7/PROMPTPurify/stargazers)  
  Compact ONNX-based prompt-injection firewall running CPU-only inference in single-digit milliseconds with zero external API dependencies.

- **[GLAIPNIR AI Agents Sandbox](https://github.com/val4oss/ai-agents-sandbox)** [![GitHub stars](https://img.shields.io/github/stars/val4oss/ai-agents-sandbox?style=social&color=white)](https://github.com/val4oss/ai-agents-sandbox/stargazers)  
  Hardened isolation environment pairing rootless Podman with libkrun microVMs to safely run AI coding agents locally.

- **[Agent Guard Secret Guardrails](https://github.com/marketplace/actions/agent-guard-secret-guardrails)**  
  Local-first guardrail for coding agents and CI workflows that blocks `.env` reads, masks credentials in tool outputs, and scans mutations via gitleaks.

- **[HOL Guard](https://github.com)**  
  Open-source runtime antivirus and firewall for AI agents that blocks risky tool calls, secret access, prompt injections, and malicious MCP servers or skills.

- **[Solongate Agent Security](https://github.com)**  
  Local-first Go security gateway for AI coding agents that enforces tool-call policies, detects secrets, and logs on-device audit trails.

- **[SECBLOK Belay](https://github.com)**  
  Lightweight Rust security layer for coding agents and MCP servers that intercepts dangerous shell commands, secret leaks, and prompt injections under 100ms.

- **[tinyLabs mvm](https://github.com)**  
  Rust-based microVM manager enabling one-command isolated execution sessions for untrusted AI agent code and MCP tools.

- **[SupraWall Plugins](https://github.com)**  
  Deterministic zero-trust security plugins providing prompt injection defense and PII scrubbing across MCP, LangChain, CrewAI, and AutoGen.

- **[Agentmetry](https://github.com)**  
  Open-source tool-boundary detection and blocking engine for coding agents with MITRE-mapped telemetry and SIEM audit logging.

- **[Repo Forensics](https://github.com)**  
  Offline static security scanner designed to audit AI agent repositories, skills, plugins, and MCP servers before installation.



### 🧩 Additional Strong Open-Source Options



- **[Occludra Gateway](https://github.com)** for OpenAI-compatible self-hosted PII redaction and prompt-injection blocking.

- **[OryaSecurity](https://github.com)** for inline reverse-proxy LLM scanning and SecOps reporting.

- **[Montweel Agent Gateway SDK](https://github.com)** for fail-closed MCP proxying with Slack/Telegram human-in-the-loop approvals.

- **[DROS VajraClaw](https://github.com)** for microkernel-inspired multi-agent runtime governance and Docker enforcement.

- **[Wardbreaker](https://github.com)** for local zero-dependency adversarial fuzzing of open-weight LLM guardrails.



**Frameworks for building custom systems**: Combine **OpenGuardrails** or **NVIDIA NeMo Guardrails** with **LLM Guard**, **OpenSandbox** (or **libkrun microVMs**), and **Agentmetry** for defense-in-depth agentic security.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI agent guardrails reduce risk but cannot guarantee 100% immunity against novel adversarial attacks or zero-day prompt injections.

- Self-hosted open-source solutions require proper network isolation, least-privilege IAM, and continuous monitoring.



---



**Made for security engineers, AI architects, DevSecOps teams, and open-source builders.**  

Let's make autonomous AI agents safer, more transparent, and verifiable.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Agent-Security-Guardrails&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Agent-Security-Guardrails&type=date&legend=top-left)

## 💖 Support

Thank you for exploring and contributing to **Awesome AI Agent Security & Guardrails**!  
If you find this resource helpful, please **star ⭐, fork 🍴, and share** this repository with your team and community.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
