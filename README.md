<div align="center">

# Tim Wolfe

### AI Security Architect · Governed Agentic AI

**I build the security layer that lets AI agents into environments that cannot tolerate a mistake —**
*defense, federal, healthcare, financial services. Enforcement on every action an agent takes, containment for agents you did not write, and signed evidence an auditor can check.*

<br>

![Rust](https://img.shields.io/badge/Rust-Level_6_Hardened-DEA584?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-Compiler_Plane-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FIPS](https://img.shields.io/badge/FIPS_140--3-Validated_Crypto-16A34A?style=for-the-badge)
![PQ](https://img.shields.io/badge/CNSA_2.0-Post_Quantum-7C3AED?style=for-the-badge)
![DoD](https://img.shields.io/badge/DoD-IL4_%2F_IL5-1D4ED8?style=for-the-badge)

<br>

![OWASP](https://img.shields.io/badge/OWASP-Agentic_Top_10-0F172A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP_%26_A2A-Security-0F172A?style=flat-square)
![Containment](https://img.shields.io/badge/Coding_Agent-Containment-0F172A?style=flat-square)
![Identity](https://img.shields.io/badge/Agent-Identity-0F172A?style=flat-square)
![Frameworks](https://img.shields.io/badge/20%2B-Compliance_Frameworks-DC2626?style=flat-square)

<br>

Los Altos, CA&nbsp; ·&nbsp; [rtwolfe@gmail.com](mailto:rtwolfe@gmail.com)&nbsp; ·&nbsp; [LinkedIn](https://linkedin.com/in/timwolfe)

</div>

---

## Interlocutor

**Co-CEO & Governed Agentic AI Architect.** I architected and wrote the platform. My co-CEO, Jenifer McIntosh — CIPP/US privacy, compliance and IP lawyer — owns the legal side. That partnership is the thesis: engineers guessing at the law build controls that fail an audit, and legal policy no runtime can enforce isn't governance at all. We build the two halves against each other — which is what makes autonomous AI agents deployable in the markets that cannot tolerate a mistake.

> **The wall every enterprise hits:** the prototype works, then production demands governance nobody can prove. A spec compiles into a governed agent, a runtime authority enforces the policy it was compiled with, and every action it takes is cryptographically attested.

---

## Flagships

### Postern — Claude Code products, ready for a regulated buyer

Products built on Claude Code skills and hooks work, and then stall at the buyer's security review. Postern converts the product into a system the customer owns — MCP servers plus governed agents — wraps it in the controls an enterprise buyer requires (identity and access, audit, change management, backup and recovery, monitoring), verifies the converted system behaves like the original, and hands the customer's auditor a signed evidence package mapped to SOC 2 and HIPAA. **Skills port; governance and evidence don't.** First customer signed October 2026.

### Foreman — containment for coding agents you did not write and do not trust

Everyone else engineers the agent loop. Foreman engineers the thing that survives the loop being wrong.

- **Stopping is a kernel guarantee.** Every supervised agent runs in its own Linux namespace and cgroup sandbox; each tick ends by killing the whole process tree and reading it back empty.
- **Budgets live inside the policy boundary.** Running out is a signed denial in the evidence chain, not a script falling out of a loop. There is no override flag.
- **Progress is judged from evidence the agent cannot forge**, and "done" is decided by a verifier — never by the agent saying so.
- **The union defect.** Fan out N agents; every report is honest and correct in isolation, and the tree is still broken. Foreman catches it at the barrier and refuses to build the next wave on top of it.

Launching January 2027.

### KILLBOX — detection and response for AI agents

The endpoint-protection / EDR split, applied to agents. A per-action, default-deny gate (**Seneschal**) blocks the unsafe call at the door. A behavioral engine (**Tessera**) follows the whole task across MCP tool calls and agent hand-offs and cuts the connection the moment the chain leaves its declared purpose — catching the attack where every individual step is legal.

---

## Threat Map

> **No model anywhere in the decision path.** Enforcement is deterministic code, which is why it is testable, replayable, and explainable to an auditor.

| Threat | Control | System |
|---|---|---|
| Prompt injection turned into tool misuse | Default-deny gate on every tool call and agent message | Seneschal · KILLBOX |
| Multi-step attacks where every step looks legal | One causal chain across MCP and A2A, scored against declared authority | Tessera · KILLBOX |
| Tool poisoning and rug pulls | Tool definitions hashed (SHA-384) at approval and re-verified on every call; design-time poisoning scanner | Charlotte · Seneschal |
| Excessive agency in agents you did not build | Real tools, permissions and boundaries reverse-engineered; OWASP Agentic-mapped audit | Recon · Aegis |
| Runaway or deceptive coding agents | Kernel sandbox, unforgeable progress, verifier-decided completion | Foreman |
| Data exfiltration | Model never sees customer data; closed egress schema that fails shut; payload classification at the boundary | Legation · Hydra |
| Agent impersonation | Hardware-bound identity checked against revocation; post-quantum signatures | Drawbridge · Key-Server |
| Behavioral drift | Per-agent fingerprints, drift scoring, signed policy tightening with no redeploy | Vigil-Edge · Barbican |
| "Prove it" to an auditor | Signed, hash-chained evidence mapped to every control it satisfies; OSCAL export | Chronicle · Postern |

---

## The Pipeline

> Governance is not a layer added at the end. It is the thing being compiled, enforced, and proven at every step — each stage consuming the previous stage's **signed** output.

```mermaid
flowchart LR
    A("<b>DESIGN INTENT</b><br/>Citadel · Chancery<br/>Catechist")
    B("<b>COMPILE</b><br/>Castellan<br/>Charlotte")
    C("<b>POLICY-GATED<br/>EXECUTION</b><br/>Seneschal · KILLBOX<br/>Foreman")
    D("<b>ATTESTED<br/>EVIDENCE</b><br/>Chronicle · Tessera<br/>Drawbridge")
    E("<b>GOVERNED<br/>DELIVERY</b><br/>Postern · Legation<br/>Garrison · Arsenal · Hydra")

    A ==> B ==> C ==> D ==> E
    D -. signed policy amendment .-> C

    classDef s fill:#0F172A,stroke:#7C3AED,stroke-width:2px,color:#E2E8F0
    class A,B,C,D,E s
```

---

## Design-Time Compilers

| System | What it does |
|---|---|
| **Castellan** | Agent governance compiler. A declarative spec compiles into a signed, provenance-carrying agent with its governance contract **embedded in the emitted code** — twelve export targets, from the major provider SDKs and LangGraph/CrewAI/AutoGen to Level-6 hardened Rust. Inline guardrails resolve on most-restrictive-wins precedence, so composing two policies can only tighten the result, never loosen it. A CI gate blocks merges that regress governance. |
| **Charlotte** | Context engineering compiler. Prompts, agent skills and MCP servers built through one typed pipeline with a 107-block catalog and context-window packing. Emits SHA-384 tool-integrity hashes the runtime re-verifies at call time, plus a design-time scanner grading tool descriptions for poisoning and rug-pull patterns. |
| **Citadel** | Compiles behavioral intent into enforceable runtime policy, then scans the live codebase against dozens of framework profiles — FedRAMP SSP with POA&M, NIST 800-171 with SPRS scoring, DISA STIG, ISO 42001, CycloneDX AI SBOM. |
| **Catechist** | Prompt design with provenance. Every spec carries a provenance block that `replay`, `counterfactual`, `explain` and `diff` all read from — a prompt's lineage is reconstructable, not remembered. |

## Runtime Authority & Detection

| System | What it does |
|---|---|
| **Seneschal** | On-premises Rust policy authority. Every tool call and cross-agent message clears a deterministic gate — identity, authorization, attestation, delegation, rate limit, kill switch, tool integrity. FIPS 140-3, single static binary, zero external dependencies, signed on every decision. |
| **Tessera** | **The blind seam.** Per-call gates judge one call at a time — so when an action begins as an A2A hand-off and finishes as an MCP tool call, the causal thread is cut at the boundary. *Every step can be legal while the chain is not.* Tessera stitches tool calls and agent hand-offs into one causal chain and scores it against **declared authority**, catching runaway delegation, unattributable callers, effective authority exceeding declared, and tools whose schema changed after approval. |
| **Vigil-Edge / Barbican** | Behavioral monitoring that runs *beside* a deployment, never inside it, so the monitor can never take down what it watches. Builds a per-agent behavioral fingerprint, scores drift, and pushes **signed policy amendments** back to the gate — enforcement adapts at runtime with no redeploy. |
| **Ambit** | An always-on personal AI assistant built for CISO sign-off: policy, audit, key custody, containment and device enrolment designed in from the first line, in one Rust workspace. |

## Pre-Deployment Assessment

| System | What it does |
|---|---|
| **Aegis** | Security audit for agents before they ship. Scans prompts, behavior, code, compliance and supply chain, and maps every finding to the OWASP Top 10 for Agentic Applications (ASI01–ASI10) with AIVSS scores and executable evidence. |
| **Recon** | What can an agent you did not build actually do? Reverse-engineers the governance contract — tools, permissions, constraints, boundaries — from existing artifacts: Python, LangChain, LangGraph, CrewAI, prompt files, YAML specs, MCP manifests or a whole repository. |
| **Audit Pro** | Productized security audit for third-party agents: seven compiled audit agents and seven MCP servers produce findings, remediation patches and a verified deliverable. |

## Attestation & Evidence

| System | What it does |
|---|---|
| **Chronicle** | The evidence layer. Canonicalized, hybrid post-quantum signed events in a Merkle-chained ledger, with a control-mapping engine that fans one runtime event out to **every framework control it satisfies**. Exports auditor-ready OSCAL and ATO bundles across commercial, regulated and sovereign tiers, with reproducible builds a customer can re-derive. Zero LLMs in the compliance-critical path. |
| **Drawbridge** | Governed agent-to-agent transport. Every inter-territory message signed, encrypted, attested and policy-gated before it touches the wire — three independent signature foundations, per-message forward secrecy, hardware-bound identity checked against revocation at the gate. |
| **Ordinance & Lexicon** | Compliance programs co-authored against the real stack and interwoven across every framework in scope, each control bound to a live test and every gap raised as a POA&M item — with CMMC Level 2 assessment across all 320 objectives and SPRS gap scoring. |
| **Touchstone** | Cryptographic inventory. Traces every crypto call through the code's import graph and grades it against CNSA 2.0, FIPS 140-3 and NIST SP 800-131A — post-quantum readiness, file by file. |

## Governed Delivery & Sovereign Deployment

```mermaid
flowchart LR
    subgraph OP ["YOUR SIDE"]
        M("Model + Skill IP<br/>never leaves")
    end
    subgraph CU ["CUSTOMER VPC"]
        T("Tools run beside<br/>their data")
        D[("Customer data<br/>never leaves")]
    end
    M ==>|"sealed mandate"| T
    T -.->|"reads"| D
    T ==>|"structure-only projection<br/>closed schema · fails shut"| M

    classDef a fill:#0F172A,stroke:#7C3AED,stroke-width:2px,color:#E2E8F0
    classDef b fill:#0F172A,stroke:#16A34A,stroke-width:2px,color:#E2E8F0
    class M a
    class T,D b
```

> **The inversion:** the IP never leaves because the inference never sees the data.

| System | What it does |
|---|---|
| **Legation** | Run your own agents and MCP servers **inside someone else's VPC**. The data flow is inverted: inference and skill IP stay with the operator, the tools run beside the customer's data, and only structure-only projections cross back — validated against a closed, versioned egress schema that **fails shut** on anything it does not recognize. One hardening dial from commercial bolt-on to DoD sovereign. |
| **Arsenal** | Thirty-one hardened Rust MCP servers across sixteen security domains, query-only by construction, with domain knowledge compiled into the binary — nothing touches disk, runs air-gapped in a SCIF. |
| **Hydra** | Egress gateway that classifies every payload before it crosses the boundary and routes to in-enclave, GovCloud or commercial providers behind a human approval gate **bound to the exact decision it authorized**. |
| **Garrison** | Hardened operator console for governed AI workloads. Single-operator Level-6 Rust shell that hosts compiled agent binaries behind a **closed allowlist** — only attested, licensed binaries load. Four deployment tiers from hosted to sovereign. |
| **Key-Server** | Licensing and revocation backbone for every agent and MCP server — offline sovereign tokens for air-gapped sites and device-attested leases. |
| **Cutout** | Sovereign-tier post-quantum point-to-point transfer. Two parties, one file, nothing in between — no Tor, no central server in the data path, **no third party to compel**. Hardware-bindable identity via TPM 2.0. |
| **Spyglass** | Governed local-browser MCP server for air-gapped and classified sites, replacing cloud browser farms. |

---

<details>
<summary><b>Agentic Product &amp; Delivery</b> — the product organization, built as software</summary>

<br>

| System | Role |
|---|---|
| **Chancery** | *Chief Product Officer.* Compiles unstructured input — voice transcripts, Slack threads, meeting notes — into complete PRDs through a code-enforced four-phase, three-gate workflow, then compiles the approved PRD into a build bundle with drop-in packs for the major AI coding engines. **Architect mode** decomposes a raw customer scenario into the minimum correct set of agents and MCP servers with ceiling-aware sizing, every candidate architecture validated by the Castellan and Charlotte compilers *at design time*. |
| **Steward** | *Product Owner.* Backlog intelligence across Jira, Confluence, GitHub, Slack and Teams — a day-two engagement brief and sixteen product antipattern detectors, each with a confidence floor and severity tier. |
| **Verity** | *Scrum Master.* Delivery intelligence under a two-signal-minimum evidence floor: blocked work invisible on the board, Monte Carlo completion forecasts from real velocity, the full ceremony cadence. Read-only by construction. |
| **Author** | Story authoring on a deterministic grader with **no model in the gate path**. |
| **Reeve** | Governed Atlassian writes — change request → impact analysis → approval gate → governance token, every change snapshotted and reversible. |
| **Augur** | *AI Center of Excellence as code.* Catalog-bound, reproducible, auditable recommendations for models, providers and patterns — the evidence layer under eleven other apps. |

**Measured on client engagements:** PRD cycle time from two weeks to three days across eight products · onboarding from three weeks to a day-two brief across five engagements · first-pass story quality from 60% to over 90%, cutting sprint-planning rework from 20–30% of the backlog to under 5%.

</details>

<details>
<summary><b>Quality, Release Verification &amp; Field Tools</b></summary>

<br>

| System | What it does |
|---|---|
| **Aardvark** | Agentic QA and application-security engine. Reasons about a repository, determines which checks it actually requires, and runs them across thirteen categories **ranked by business consequence** — requirement coverage first, then secrets, dependencies, SAST, containers, infrastructure-as-code, test coverage, licensing. Reports what it did *not* check as prominently as what it found; a stage that cannot run returns inconclusive and never a pass. |
| **Discovery** | Release verification for coding-harness deliveries. Point it at the PRD, the delivered repository, and the baseline it started from: every requirement graded against the code, every finding attributed as **introduced / inherited / fixed**, ending in one release-readiness decision. |
| **DayZero** | Day-zero comprehension for an undocumented estate. Reads a set of repositories and builds one graded, provenance-stamped model of what is actually there — served as web reports, a queryable store and an MCP server. It refuses to state anything it did not verify. Proven on Cal.com, Keycloak, NATS and Flask. |
| **Stratum** | Extracts architecture from codebases in seven languages, generates tests and documentation, and validates both through quality gates. |

</details>

---

<div align="center">

**Python where iteration speed matters · Rust where blast radius does**

System-by-system technical detail → **[PLATFORM-DETAIL.md](PLATFORM-DETAIL.md)**

</div>
