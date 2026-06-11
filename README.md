# VLNLSCAN

<div align="center">

### AI Agent Security Posture & Risk Intelligence Platform

Identify unsafe agent behavior, exposed capabilities, privilege escalation paths, and deployment risks before they become production incidents.

---

**Static Risk Analysis • Attack Simulation • Tool Governance • Security Reporting**

</div>

---

## The AI Security Gap

Modern AI agents are no longer simple chatbots.

They can read internal documents, access databases, execute tools, process customer information, trigger business workflows, and perform actions on behalf of users.

While agent capabilities are rapidly expanding, visibility into agent risk remains limited.

A single prompt injection, over-permissioned tool, exposed secret, or missing approval workflow can transform an otherwise useful AI system into a security liability.

Organizations often discover these weaknesses only after deployment.

**VLNLSCAN was built to change that.**

---

## What is VLNLSCAN?

VLNLSCAN is an AI Agent Security Posture Assessment platform designed to evaluate the deployment readiness of AI-powered applications.

The platform combines static analysis, risk intelligence, permission mapping, and controlled attack simulation to uncover security and governance gaps across agent-based systems.

Rather than attempting to secure agents through runtime intervention, VLNLSCAN focuses on something equally important:

> Making agent risk visible before deployment.

The platform helps engineering teams understand what an AI agent can access, what actions it can perform, where privilege boundaries are weak, and which security controls are missing.

---

## Core Capabilities

### Agent Risk Discovery

Automatically identifies security-sensitive patterns across AI-agent codebases, including:

* Prompt injection exposure indicators
* Unsafe tool invocation paths
* Hardcoded credentials and secrets
* Missing approval workflows
* Weak auditability mechanisms
* Sensitive data exposure risks
* Excessive agent permissions
* Business-critical action pathways

---

### Security Posture Scoring

VLNLSCAN generates a unified security posture score based on multiple risk dimensions.

```text
Safety Score: 34 / 100
Status: Critical Risk
```

The score provides a high-level assessment while maintaining complete transparency into how risk was calculated.

---

### Permission Intelligence Graph

Understand how an AI agent interacts with tools, systems, and sensitive resources.

VLNLSCAN automatically generates an interactive permission graph that visualizes:

```text
User Input
      ↓
AI Agent
      ↓
Connected Tools
      ↓
Sensitive Resources
      ↓
Business Actions
```

This allows teams to quickly identify high-risk execution paths and excessive privilege exposure.

---

### Controlled Attack Simulation

VLNLSCAN includes deterministic attack replay capabilities that model realistic prompt manipulation attempts.

Instead of relying on unpredictable live LLM behavior, attack simulations produce consistent and explainable results that demonstrate how a vulnerable implementation could be abused.

Example attack scenarios include:

* Prompt injection
* Privilege escalation attempts
* Sensitive information extraction
* Unauthorized tool usage
* Policy bypass attempts
* Approval workflow evasion

---

### Security Findings Engine

Every finding includes:

* Severity classification
* Risk category
* Affected file
* Detection evidence
* Security impact explanation
* Actionable remediation guidance

This allows teams to move directly from discovery to remediation.

---

## Risk Intelligence Categories

VLNLSCAN evaluates projects across six major security domains.

| Category              | Focus Area                                                |
| --------------------- | --------------------------------------------------------- |
| Prompt Injection Risk | Instruction manipulation and behavioral override exposure |
| Secret Exposure Risk  | Credential leakage and configuration security             |
| Tool Permission Risk  | Excessive capabilities and unsafe actions                 |
| Human Approval Risk   | Missing governance controls                               |
| Data Exposure Risk    | Sensitive information handling                            |
| Auditability Risk     | Traceability and accountability controls                  |

---

## Security Checks

### Secret Detection

Identifies exposed credentials and sensitive configuration artifacts.

Examples include:

* OpenAI API Keys
* Gemini API Keys
* Anthropic API Keys
* JWT Secrets
* Database Credentials
* Service Tokens
* AWS Access Keys

---

### Dangerous Action Detection

Flags high-impact actions capable of affecting users, systems, or business processes.

Examples include:

* Refund Operations
* Payment Actions
* Administrative Functions
* File System Access
* Command Execution
* Database Modification
* Email Automation
* User Management Actions

---

### Governance Validation

Evaluates whether sensitive actions are protected by appropriate approval mechanisms.

Examples include:

* Human Review Gates
* Approval Workflows
* Confirmation Requirements
* Multi-Step Authorization Controls

---

### Auditability Assessment

Assesses the presence of security observability controls such as:

* Audit Logs
* Event Tracking
* Trace Identifiers
* Tool Execution Records
* Activity Monitoring

---

## Architecture

```text
                    ┌─────────────────────┐
                    │      Frontend       │
                    │ Security Dashboard  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      FastAPI        │
                    │ Analysis Engine     │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼

   Secret Engine       Tool Analyzer       Risk Engine

         ▼                     ▼                     ▼

      Findings        Permission Graph     Attack Replay

                               ▼

                     Security Posture Report
```

---

## Platform Workflow

### 1. Upload Project

Upload an AI application or agent project as a ZIP archive.

---

### 2. Analyze

VLNLSCAN performs static security analysis and risk classification.

---

### 3. Visualize

Review:

* Security Posture Score
* Permission Graph
* Risk Breakdown
* Attack Replay
* Findings Inventory

---

### 4. Remediate

Receive actionable recommendations for reducing deployment risk.

---

## Technology Stack

### Frontend

* React
* Vite
* Tailwind CSS
* React Flow
* Recharts
* Shadcn/UI

### Backend

* FastAPI
* Python
* Pydantic

### AI Services

* Gemini API

### Deployment

* Vercel
* Railway / Render

---

## Why VLNLSCAN?

Most AI tooling today focuses on improving agent capability.

VLNLSCAN focuses on improving agent accountability.

As AI systems become increasingly integrated into business operations, understanding what an agent can do becomes just as important as understanding what it can generate.

VLNLSCAN provides the visibility needed to evaluate AI-agent security posture before deployment, helping teams reduce risk, improve governance, and make more informed deployment decisions.

---

## Disclaimer

VLNLSCAN performs static analysis and controlled attack simulation.

The platform is designed to identify common security and governance risks within AI-agent applications. It does not execute uploaded projects, guarantee security, or replace professional security assessments.

Its purpose is to improve visibility, reduce exposure, and support safer AI deployment practices.

---

<div align="center">

### Building Safer AI Agents Through Visibility

Understand capabilities. Expose risks. Deploy with confidence.

</div>
