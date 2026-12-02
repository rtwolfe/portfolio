<div align="center">

# Tim Wolfe

### AI Security Architect · Governed Agentic AI

**I build the security layer that lets AI agents into environments that cannot tolerate a mistake —**
*defense, federal, healthcare, financial services. Deterministic enforcement on every governed tool call, containment for agents you did not write, and signed evidence an auditor can check.*

<br>

![Rust](https://img.shields.io/badge/Rust-Hardened_Static_Builds-DEA584?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-Compiler_Plane-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FIPS](https://img.shields.io/badge/FIPS_140--3-AWS--LC_FIPS_Builds-16A34A?style=for-the-badge)
![PQ](https://img.shields.io/badge/CNSA_2.0-Post_Quantum-7C3AED?style=for-the-badge)
![DoD](https://img.shields.io/badge/DoD-IL5_Control_Baselines-1D4ED8?style=for-the-badge)

<br>

![OWASP](https://img.shields.io/badge/OWASP-Agentic_Top_10-0F172A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP_%26_A2A-Security-0F172A?style=flat-square)
![Containment](https://img.shields.io/badge/Agent_%26_MCP-Containment-0F172A?style=flat-square)
![Identity](https://img.shields.io/badge/Agent-Identity-0F172A?style=flat-square)
![Standards](https://img.shields.io/badge/30%2B-Standards_%26_Frameworks-DC2626?style=flat-square)

<br>

Los Altos, CA&nbsp; ·&nbsp; [rtwolfe@gmail.com](mailto:rtwolfe@gmail.com)&nbsp; ·&nbsp; [LinkedIn](https://linkedin.com/in/timwolfe)

*Co-CEO, Interlocutor · 20+ years enterprise infrastructure · 2 IPOs · 5 acquisitions · Salesforce · Oracle · U.S. Air Force*

[Flagships](#flagships) · [Threat Map](#threat-map) · [Pipeline](#the-pipeline) · [All Systems](#design-time-compilers) · **[Deep Dive →](PLATFORM-DETAIL.md)**

</div>

---

## Interlocutor

**Co-CEO & Governed Agentic AI Architect.** I architected and wrote the platform. My co-CEO, Jenifer McIntosh — CIPP/US privacy, compliance and IP lawyer — owns the legal side. That partnership is the thesis: engineers guessing at the law build controls that fail an audit, and legal policy no runtime can enforce isn't governance at all. We build the two halves against each other — which is what makes autonomous AI agents deployable in the markets that cannot tolerate a mistake.

**Flagship: [Foreman](#foreman--independent-supervisor-for-ai-agents-and-mcp-servers-you-did-not-write-and-do-not-trust)** — the independent supervisor for AI agents and MCP servers you did not write and do not trust. AI agents shouldn't grade their own homework: Foreman records what they actually did from the kernel, not their own account, stops them at the policy's limits, and leaves a post-quantum-signed record an auditor re-verifies offline.

> **The wall every enterprise hits:** the prototype works, then production demands governance nobody can prove. A spec compiles into a governed agent, deterministic gates decide every governed tool call, and the decisions land on hash-chained evidence an auditor can re-verify.

---

## Flagships

### Foreman — independent supervisor for AI agents and MCP servers you did not write and do not trust

AI agents shouldn't grade their own homework. Foreman runs your own agents, a vendor's agents, coding agents such as Claude Code, and the MCP servers they call under a hash-pinned policy, judges them on the kernel's record of what they actually did rather than their own account, stops them at the policy's limits, and seals the result as evidence an auditor verifies offline.

- **Stopping is a kernel guarantee.** By default every supervised agent runs in a bubblewrap namespace sandbox inside its own cgroup v2; each tick ends by killing the whole process tree and reading it back empty. A host that cannot provide this is reported degraded, and a policy can refuse to run without it.
- **Budgets live inside the policy boundary.** Running out is an attested denial in the evidence chain, not a script falling out of a loop. There is no override flag.
- **Progress is read from the kernel's record of what changed and a signed chain** — never from the agent's self-report — and "done" is decided by a verifier, never by the agent saying so.
- **The union defect.** Fan out N agents; every report is honest and correct in isolation, and the tree is still broken. Foreman catches it at the barrier and refuses to build the next wave on top of it.
- **It catches agents that game their tests.** The acceptance gate flags deleted tests, loosened assertions and forged exits — red-teamed with no false clean.
- **Evidence an auditor checks without trusting the operator.** Every action, refusal and verdict lands on a SHA-384 hash-linked chain signed with ML-DSA-87 (CNSA 2.0), and a standalone offline verifier re-proves it with no network and no state.

| Around the supervisor | What it does |
|---|---|
| **Detonation** | Judges an untrusted MCP server or agent *before* approval: each tool exercised in its own sealed run, the verdict taken from the kernel's record of what it actually did |
| **Passport** | Replays every new release against runs a person approved and names new behavior — a network destination the approved version never dialed |
| **Approve-by-hash** | A named approver signs the program's and the policy's hashes offline; where policy requires approval, an unapproved run never starts |
| **Gate for AI-written changes** | AI-written changes are judged in a sandbox by a judge the change cannot reach; changes to the judge, gate, crypto or verifier always go to a person |

### Postern — Claude Code products, ready for a regulated buyer

Products built on Claude Code skills and hooks work, and then stall at the buyer's security review. Postern converts the product into a system the customer owns — Go MCP servers plus governed agents — and wraps it in the controls an enterprise buyer requires: identity and access, audit, change management, backup and recovery, monitoring. It replays the original's recorded behavior against the converted system, lists every difference, and **refuses to sign while any difference is unaccepted**. The evidence package is Ed25519-signed and mapped to SOC 2 criteria; customer source reaches a model only behind a consent token, and every approval is bound to a hash of the exact tool, arguments, target and session. **Skills port; governance and evidence don't.**

### KILLBOX — detection and response for AI agents

The endpoint-protection / EDR split, applied to agents, as an embeddable pre-execution decision engine. A per-action, default-deny gate (**Seneschal**) blocks the unsafe call at the door. A behavioral engine (**Tessera**) scores the whole task across MCP tool calls and agent hand-offs and, at the enforcing tier, **refuses the next step the moment the chain leaves its declared purpose** — catching the attack where every individual step is legal. It commits an agent's purpose before untrusted input arrives, holds every delegated call to the intersection of its delegators' authority (the confused deputy), and seals each decision into a content-blind evidence spine with an RFC 6962-style signed tree head. Proven on self-checking attack scenarios.

---

## Threat Map

> **No model anywhere in the decision path.** Enforcement is deterministic code, which is why it is testable and explainable to an auditor.

| Threat | Control | System |
|---|---|---|
| Prompt injection turned into tool misuse | Default-deny gate on every governed MCP tool call; tool results screened (size, data labels, injection phrases) before the agent sees them; the agent's purpose committed before untrusted input arrives | Seneschal · KILLBOX |
| Multi-step attacks where every step looks legal | One causal chain across MCP and A2A, scored against declared authority | Tessera · KILLBOX |
| Confused deputy | A delegated call can never exceed the intersection of every delegator's authority | KILLBOX |
| Tool poisoning and rug pulls | Tool descriptions pinned with SHA-384 and re-checked on every governed call when integrity enforcement is on; generated MCP servers refuse to start if their tool surface drifts | Charlotte · Seneschal |
| Excessive agency in agents you did not build | Real tools, permissions and boundaries reverse-engineered; OWASP Agentic-mapped audit | Recon · Aegis |
| Runaway or deceptive agents | Kernel sandbox, progress from the kernel's record, verifier-decided completion, test-gaming detection | Foreman |
| Untrusted MCP servers and vendor agents | Detonated before approval: run sealed, every tool driven with ordinary and hostile input, what each tool declared compared with what the kernel recorded | Foreman |
| Data exfiltration | Raw customer data never leaves; typed summaries cross a closed egress schema that fails shut, under a measured covert-channel budget; every payload classified at the boundary | Legation · Hydra |
| Agent and operator impersonation | SPIFFE-format per-node IDs with revocation and expiry enforced at the gate; CAC/PIV and WebAuthn operator auth; TPM-quote-verified device enrollment (trust-on-first-use) | Seneschal · Garrison · Key-Server |
| Behavioral drift | Per-agent fingerprints, drift scoring, authenticated kill-switch and review recommendations | Vigil-Edge · Barbican |
| "Prove it" to an auditor | Ed25519-signed evidence mapped to SOC 2 criteria; ML-DSA-87 signed run chains verified offline; OSCAL assessment-results export | Postern · Foreman · Chronicle |

---

## The Pipeline

> Governance is not a layer added at the end. It is the thing being compiled, enforced, and proven at every step — each stage consuming the previous stage's hash-bound (SHA-384) output, with a live QA gate at the compile-to-runtime boundary.

```mermaid
flowchart LR
    A("<b>DESIGN INTENT</b><br/>Citadel · Chancery<br/>Catechist")
    B("<b>COMPILE</b><br/>Castellan<br/>Charlotte")
    C("<b>POLICY-GATED &amp;<br/>CONTAINED EXECUTION</b><br/>Seneschal · KILLBOX<br/>Foreman")
    D("<b>EVIDENCE</b><br/>Tessera · Chronicle<br/>Drawbridge")
    E("<b>GOVERNED<br/>DELIVERY</b><br/>Postern · Legation<br/>Garrison · Arsenal · Hydra")

    A ==> B
    B ==>|"Citadel ship gate"| C
    C ==> D ==> E

    classDef s fill:#0F172A,stroke:#7C3AED,stroke-width:2px,color:#E2E8F0
    class A,B,C,D,E s
```

---

## Design-Time Compilers

| System | What it does |
|---|---|
| **Castellan** | Agent governance compiler. A declarative spec compiles into a provenance-carrying agent (SHA-384 manifests); for the Rust target, the governance contract — kill switch, autonomy ceiling, tool pins — is compiled into the binary. Twelve-plus export targets: Python package, Docker, FastAPI, Kubernetes, Temporal, Claude Code skills, air-gap bundles, LangGraph / CrewAI / AutoGen / Haystack, and a hardened static Rust binary. Code generation treats the spec as hostile input. Guardrail verdicts resolve BLOCK > REDACT > WARN > PASS, and a CI-ready governance regression gate exits non-zero when score, gates or critical findings regress. |
| **Charlotte** | Context engineering compiler. Prompts, agent skills and MCP servers built through one typed pipeline with a 107-block catalog and context-window packing. Generated MCP servers carry SHA-384 tool-integrity pins and **refuse to start if their tool surface drifts**; a design-time scanner flags poisoning and exfiltration patterns in tool descriptions, and an honesty table states, per target, which governance fields are actually enforced. |
| **Citadel** | Compiles behavioral intent into enforceable runtime policy across 31 compliance profiles; scans code for NIST 800-53 evidence crosswalked to ten frameworks; drafts FedRAMP Rev 5 OSCAL SSPs with POA&M, NIST 800-171 SPRS scoring and ISO 42001 gap assessments. Its **ship gate**'s runtime lane stands up a throwaway PKI and a real Seneschal, runs each compiled MCP server over mutual TLS, proves tampered tools, protocol downgrades and injected results are refused, and signs the verdict (Ed25519). |
| **Catechist** | Prompt design with provenance. Every spec carries a provenance block that `replay`, `counterfactual`, `explain` and `diff` all read from — a prompt's lineage is reconstructable, not remembered. It also audits prompts and agent skills from any source for embedded overrides, exfiltration URLs, hidden characters and jailbreak signatures. |

## Runtime Authority & Detection

| System | What it does |
|---|---|
| **Seneschal** | On-premises Rust policy decision point. Every MCP tool call and cross-agent message routed to it is decided by deterministic code — identity, delegation scope, bilateral policy, kill switch, tool integrity, call-chain rules, and human approval bound to one subject, action and resource. AuthZEN 1.0 API, MCP protocol-downgrade refusal, fail-closed when a verdict cannot be recorded, and a SHA-384 hash-chained, head-anchored decision log. Mutation-tested: every hand-injected fault is caught by a test. |
| **Tessera** | **The blind seam.** Per-call gates judge one call at a time — so when an action begins as an A2A hand-off and finishes as an MCP tool call, the causal thread is cut at the boundary. *Every step can be legal while the chain is not.* Tessera stitches tool calls and agent hand-offs into one causal chain and scores it against **declared authority**, catching runaway delegation, unattributable callers, cross-boundary data flows, and tools whose definition changes mid-session. In enforce mode it refuses off-authority calls on the wire. |
| **Vigil-Edge / Barbican** | Vigil-Edge tails Seneschal's decision feed from *beside* the deployment, so the monitor can never take down what it watches: per-agent fingerprints, drift scoring, and authenticated kill-switch and review recommendations. Barbican is an in-line MCP gateway with Ed25519-signed policies, rug-pull and poisoning checks, and a hash-chained audit ledger an operator can seal. |
| **Ambit** | *Pre-release.* An always-on personal AI assistant built for CISO sign-off: residency, reasoning and authority separated; one episode, one principal, one closed audit record; key custody, containment and IdP-verified employee enrollment in one Rust workspace. Its fuzz targets have already found and closed real defects. |

## Pre-Deployment Assessment

| System | What it does |
|---|---|
| **Aegis** | Security audit for agents before they ship. Scans prompts, behavior, code, compliance and supply chain, and maps every finding to the OWASP Top 10 for Agentic Applications (ASI01–ASI10) with AIVSS-based risk scores and file:line evidence, exported as SARIF with generated exploit and remediation test scaffolds. |
| **Recon** | What can an agent you did not build actually do? Reverse-engineers the governance contract — tools, permissions, constraints, boundaries — from existing artifacts: Python, LangChain, LangGraph, CrewAI, AutoGen, OpenAI Agents SDK, Semantic Kernel, DSPy, MCP manifests, A2A agent cards or a whole repository. Traces prompt-injection paths from source to sink, with SARIF output and a deterministic verdict. |
| **Audit Pro** | Productized security audit for third-party agents: an engagement state machine, scanner ingest, structurally validated OSCAL 1.1.2 and SARIF output, and a SHA-384-manifested deliverable whose full archive is byte-reproducible across runs. |

## Attestation & Evidence

| System | What it does |
|---|---|
| **Chronicle** | Evidence layer. Canonicalized runtime events hybrid-signed (Ed25519 + ML-DSA-65), mapped to SOC 2, HIPAA, NIST 800-53 and EU AI Act control packs, and exported as OSCAL assessment results and signed readiness bundles across commercial, regulated and sovereign tiers. Zero LLMs in the compliance-critical path. |
| **Drawbridge** | Governed agent-to-agent transport between organizations. Both sides' policy gates check every crossing; each message is authenticated (HMAC-SHA384) and recorded on a hash-chained crossing log with replay protection. The Rust post-quantum suite adds hybrid key exchange, three independent signature families and Double-Ratchet forward secrecy. |
| **Ordinance** | Compliance programs co-authored against the real stack and interwoven across every framework in scope — each control with a test specification, every gap a POA&M item — plus a CMMC Level 2 mock assessment across all 320 objectives with SPRS gap scoring and the 32 CFR 170.21 POA&M exclusions enforced from regulatory text. A language gate blocks certification claims in deliverables. |

## Governed Delivery & Sovereign Deployment

```mermaid
flowchart LR
    subgraph OP ["OPERATOR"]
        M("Skill IP<br/>stays home")
    end
    subgraph CU ["CUSTOMER VPC"]
        T("Tools run beside<br/>their data")
        D[("Raw customer data<br/>never leaves")]
    end
    M ==>|"signed mandate"| T
    T -.->|"reads"| D
    T ==>|"typed projection<br/>closed schema · fails shut"| M

    classDef a fill:#0F172A,stroke:#7C3AED,stroke-width:2px,color:#E2E8F0
    classDef b fill:#0F172A,stroke:#16A34A,stroke-width:2px,color:#E2E8F0
    class M a
    class T,D b
```

> **The inversion:** raw customer data never leaves — only typed, schema-checked summaries cross the boundary.

| System | What it does |
|---|---|
| **Legation** | Built to run your own agents and MCP servers **inside someone else's VPC**. Tools run beside the customer's data, work arrives as a signed, measured bag plus per-task signed mandates, and only typed structural projections cross back — validated against a closed, versioned egress schema that **fails shut** on anything it does not recognize, under a measured covert-channel budget. Where inference runs is a tier choice on one dial, from commercial bolt-on to DoD sovereign. Unsafe code is forbidden in every crate. |
| **Arsenal** | Thirty-one hardened Rust MCP servers across sixteen security domains, query-only by construction, with domain knowledge compiled into the binary — built to run air-gapped. |
| **Hydra** | Egress gateway that classifies every payload before it crosses the boundary and routes it to a local model or an approved external model, behind a single-use human approval **bound by hash to the exact decision it authorized**. Under its built-in CUI floor, external egress is denied by default. |
| **Garrison** | Hardened single-operator console for governed AI workloads: cosign-verified air-gap install bundles, fail-closed kill-switch, autonomy and cost gates on every model turn, a boot-time tool-poisoning scan, **CAC/PIV and WebAuthn operator authentication**, and tests that fail when the documentation drifts from the code. Four deployment tiers from hosted to air-gapped. |
| **Key-Server** | Licensing and revocation service: signed license tokens, TPM-quote-verified device enrollment (trust-on-first-use) that never trusts the echoed nonce, signed revocation events, sovereign offline tokens, and a SHA-384 Merkle transparency log that commits each lease before it is signed. |
| **Cutout** | Sovereign-tier post-quantum transfer: ML-KEM-1024 + X25519 hybrid key exchange, Ed25519 + ML-DSA-87 dual signatures, SPAKE2 pairing, and a FIPS-mode build that refuses to start outside FIPS mode. Two parties, one file — **no service ever holds a key or a copy**; when neither side can accept a connection, a relay forwards sealed frames it cannot read. |
| **Spyglass** | Governed local-browser tools for agents, built for air-gapped and high-compliance sites: six MCP tools with SSRF, https-only, allowlist and action-ceiling checks before the browser acts, in place of cloud browser farms. |

---

<details>
<summary><b>Agentic Product &amp; Delivery</b> — the product organization, built as software</summary>

<br>

| System | Role |
|---|---|
| **Chancery** | *Chief Product Officer.* Compiles unstructured input — voice transcripts, Slack threads, meeting notes — into complete PRDs through a code-enforced four-phase, three-gate workflow, then compiles the approved PRD into a build bundle for the major AI coding engines. **Architect mode** decomposes a raw customer scenario into a small set of agents and MCP servers under a hard agent cap, with design-time checks against the compilers' tier floors and context ceilings. |
| **Steward** | *Product Owner.* Backlog intelligence across Jira, Confluence, Slack and Teams, with code signals imported from Verity — twenty-two product antipattern detectors, each with a confidence floor and severity tier. |
| **Verity** | *Scrum Master.* Delivery intelligence under an engine-enforced evidence floor: blocked work invisible on the board, Monte Carlo completion forecasts from the team's own history, the full ceremony cadence. It reads Jira, Confluence and code hosts over a GET-only client proven to send zero writes; every Slack, Teams or email message is a human-approved draft, except factual notifications a fail-closed policy can auto-send. |
| **Author** | Story authoring on a deterministic grader with **no model in the gate path**. |
| **Reeve** | Governed Atlassian writes — change request → impact analysis → approval gate → sealed, single-use write token. Updates and deletes are snapshotted before they run, and rollback is itself a governed write. |
| **Augur** | *AI Center of Excellence as code.* Catalog-bound, reproducible, auditable recommendations for models, providers and frameworks — an optional evidence layer under Citadel, Chancery, Charlotte, Castellan and Aegis. |

**Measured on client engagements:** PRD cycle time from two weeks to three days across eight products · onboarding from three weeks to a day-two brief across five engagements · first-pass story quality from 60% to over 90%, cutting sprint-planning rework from 20–30% of the backlog to under 5%.

</details>

<details>
<summary><b>Field Tools &amp; Quality Engineering</b></summary>

<br>

| System | What it does |
|---|---|
| **Aardvark** *(built at CloudGeometry)* | QA and application-security engine. Decides which checks a repository needs and runs them **ranked by business consequence** — requirement coverage against the PRD first, then secrets, dependencies, SAST, infrastructure-as-code, test coverage, licensing. Six outcome states, so a tool that never ran can never read as clean; a stage that cannot run returns inconclusive, never a pass. |
| **DayZero** | Day-zero comprehension for an undocumented estate. Reads a set of repositories and builds one model of what is actually there — every claim carrying an evidence grade and a provenance chain to file, line and commit; what it could not check is reported UNCHECKED, never zero. Untrusted code runs only in a no-network, read-only, capability-dropped sandbox behind an explicit flag. Run end to end on Cal.com, Keycloak, NATS and Pallets/Flask. |
| **Stratum** | Extracts architecture from codebases with tree-sitter, generates unit tests, API tests and documentation, and runs deterministic quality gates — test-quality rules, a CWE-mapped security scan, mutation testing and intent verification — over the results. |

</details>

---

<div align="center">

**Python where iteration speed matters · Rust where blast radius does**

System-by-system technical detail → **[PLATFORM-DETAIL.md](PLATFORM-DETAIL.md)**

</div>
