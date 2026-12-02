<div align="center">

# Tim Wolfe

### AI Security Architect · Governed Agentic AI

<br>

**I build the security layer that lets AI agents into environments that cannot tolerate a mistake.**

*Deterministic enforcement on every governed tool call, containment for agents you did not write, and signed evidence an auditor can check &mdash; for defense, federal, healthcare and financial services.*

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

Los Altos, CA · [rtwolfe@gmail.com](mailto:rtwolfe@gmail.com) · [LinkedIn](https://linkedin.com/in/timwolfe) · [Portfolio overview](README.md)

</div>

<br>

---

## About

**Co-CEO &amp; Governed Agentic AI Architect, Interlocutor.** I architected and wrote the platform. My co-CEO, Jenifer McIntosh &mdash; CIPP/US privacy, compliance and IP lawyer &mdash; owns the legal side. That partnership is the thesis: engineers guessing at the law build controls that fail an audit, and legal policy no runtime can enforce isn't governance at all. We build the two halves against each other &mdash; which is what makes autonomous AI agents deployable in the markets that cannot tolerate a mistake.

**Flagship: Foreman.** AI agents shouldn't grade their own homework. Foreman puts your own agents, a vendor's agents and the MCP servers they call under one hash-pinned policy, judges them on the kernel's record of what they actually did, stops them at the policy's limits, and seals evidence an auditor verifies offline.

**Security is the core problem.** Every team shipping AI agents hits the same wall: the prototype works, then production demands answers nobody can prove &mdash; what an agent is allowed to do, what happens when it tries something else, how you stop it, and how you show an auditor that all of it held. This platform answers each question in deterministic code, with **no model anywhere in the decision path**, which is why every answer is testable and explainable.

**Built against 30+ standards and frameworks:** EU AI Act, NIST AI RMF, NIST 800-53, NIST 800-171, NIST CSF 2.0, NIST IR 8596, FedRAMP Low / Moderate / High, DoD IL4 / IL5, CMMC Levels 1–3, CNSSP-15, CNSA 2.0, FIPS 140-3, FIPS 204 (ML-DSA), DISA STIG, HIPAA, PCI DSS v4.0, SOC 2, ISO 27001, ISO 42001, ISO 42005, GDPR, GLBA Safeguards, FFIEC IT Handbook, SOX ITGC, SR 11-7 / OCC 2011-12, FINRA, MAS AI risk management, Singapore IMDA, OWASP Top 10 for LLM and Agentic Applications, CoSAI, COPPA. Controls are compiled in at design time, enforced at runtime, and evidenced in hash-chained records mapped to the controls they satisfy.

**Python where iteration speed matters · Rust where blast radius does.** Rust ships as hardened static builds: static musl in a `FROM scratch` image, full RELRO and a non-executable stack, LTO, stripped symbols, `panic=abort`, overflow checks, and unsafe code forbidden where it matters most.

Before AI security: 20+ years of enterprise operations leadership &mdash; two IPOs (**Quinstreet**, **Responsys**), five acquisitions (**IBM**/DemandTec, **EMC**/Syncplicity, **Oracle**/Responsys, **Netmarble**/Kabam, **iHeartMedia**/Jelli), senior technical roles at **Salesforce** and **Oracle**, and U.S. Air Force service on Minuteman II / III ICBM systems.

---

<div align="center">

```
┌──────────────────────────────────────────────────────────────────────────┐
│            AI SECURITY & AGENT GOVERNANCE PLATFORM                       │
│   Built against FIPS 140-3 · CNSA 2.0 · IL5 baselines · FedRAMP · SOC 2  │
├──────────────────────────────────────────────────────────────────────────┤
│  FLAGSHIPS          Foreman      Postern       KILLBOX                   │
│                     (supervise)  (convert)     (detect & respond)        │
├──────────────────────────────────────────────────────────────────────────┤
│  DESIGN-TIME        Castellan  Charlotte  Citadel  Catechist  Recon      │
│  COMPILERS          (agents)   (context)  (design) (prompts)  (inbound)  │
├──────────────────────────────────────────────────────────────────────────┤
│  RUNTIME            Seneschal  Tessera  Vigil·Barbican  Bailiff          │
│  & DETECTION        (gate)     (chain)  (drift)         (exec)           │
│                     Ambit (governed always-on assistant)                 │
├──────────────────────────────────────────────────────────────────────────┤
│  ASSESSMENT         Aegis   Audit Pro   Chronicle   Drawbridge           │
│  & EVIDENCE         Ordinance           Argus                            │
├──────────────────────────────────────────────────────────────────────────┤
│  GOVERNED DELIVERY  Legation  Arsenal  Hydra  Garrison  Key-Server       │
│  & SOVEREIGN        Cutout    Spyglass                                   │
├──────────────────────────────────────────────────────────────────────────┤
│  PRODUCT &          Chancery  Augur  Verity  Steward  Reeve  Author      │
│  DELIVERY                                                                │
├──────────────────────────────────────────────────────────────────────────┤
│  FIELD TOOLS        DayZero   Stratum                                    │
└──────────────────────────────────────────────────────────────────────────┘
```

</div>

<br>

<div align="center">

**Flagships** &nbsp;&nbsp; [Foreman](#1-foreman--independent-supervisor-for-ai-agents-and-mcp-servers) · [Postern](#2-postern--claude-code-products-rebuilt-as-systems-the-customer-owns) · [KILLBOX](#3-killbox--edr-for-ai-agents)

**Design-Time Compilers** &nbsp;&nbsp; [Castellan](#4-castellan--agent-governance-compiler) · [Charlotte](#5-charlotte--context-engineering-compiler) · [Citadel](#6-citadel--compliance-aware-design-intelligence) · [Catechist](#7-catechist--prompt-design-with-provenance) · [Recon](#8-recon--ai-agent-inspector)

**Runtime Authority &amp; Detection** &nbsp;&nbsp; [Seneschal](#9-seneschal--runtime-policy-authority) · [Tessera](#10-tessera--cross-protocol-behavioral-evidence) · [Vigil, Vigil-Edge and Barbican](#11-vigil-vigil-edge-and-barbican--behavioral-monitoring-and-the-tool-call-chokepoint) · [Bailiff](#12-bailiff--governed-execution-substrate) · [Ambit](#13-ambit--governed-always-on-assistant)

**Assessment, Attestation &amp; Evidence** &nbsp;&nbsp; [Aegis](#14-aegis--pre-deployment-security-audit-for-ai-agents) · [Audit Pro](#15-audit-pro--productized-governance-audit-for-ai-agents) · [Chronicle](#16-chronicle--runtime-attestation--compliance-observability) · [Drawbridge](#17-drawbridge--governed-agent-to-agent-transport-across-organizations) · [Ordinance](#18-ordinance--living-compliance-programs-and-cmmc-assessment) · [Argus](#19-argus--continuous-compliance-for-the-ai-runtime)

**Governed Delivery &amp; Sovereign Deployment** &nbsp;&nbsp; [Legation](#20-legation--governed-delivery-into-the-customers-vpc) · [Arsenal](#21-arsenal--hardened-mcp-server-library) · [Hydra](#22-hydra--governed-ai-egress-gateway) · [Garrison](#23-garrison--hardened-operator-console) · [Key-Server](#24-key-server--licensing-and-entitlement-backbone) · [Cutout](#25-cutout--sovereign-post-quantum-file-transfer) · [Spyglass](#26-spyglass--governed-local-browser-for-agents)

**Agentic Product &amp; Delivery** &nbsp;&nbsp; [Chancery](#27-chancery--ai-chief-product-officer) · [Augur](#28-augur--ai-center-of-excellence-as-code) · [Verity](#29-verity--scrum-master-and-delivery-intelligence) · [Steward](#30-steward--product-owner-intelligence) · [Reeve](#31-reeve--governed-atlassian-administration) · [Author](#32-author--story-and-epic-coaching)

**Field Tools** &nbsp;&nbsp; [DayZero](#33-dayzero--evidence-graded-estate-comprehension) · [Stratum](#34-stratum--architecture-extraction-test-generation--quality-gates)

[How They Connect](#how-they-connect)

</div>

---

<div align="center">

# Flagships

*Three products that carry the platform to market. Supervise, convert, detect.*

</div>

<br>

---

## 1. Foreman &mdash; Independent Supervisor for AI Agents and MCP Servers

AI agents shouldn't grade their own homework. Foreman supervises AI agents and MCP servers you did not write and do not trust &mdash; your own agents, a vendor's HTTP/A2A agents, coding agents such as Claude Code and Codex, and the MCP servers and skills they call &mdash; and decides from evidence the agent cannot forge what it actually did, when the work is done and when it must stop. It is built for the unattended loop: an agent that overspends, stalls, edits in circles, claims success it did not earn, or breaks a shared tree in a way no single agent can see.

### The Inversion
The usual outer loop is a wrapper script: loop under a ceiling, run the agent, repeat. The ceiling, the stop condition, the progress judgment and the verdict all sit outside the governance boundary, in a file the operator can edit, and when the loop stops nothing records why. Foreman moves all four inside an attested boundary. Tools it serves to an agent over MCP pass through a gate whose authorization type has a private constructor, so code that bypasses the gate does not compile.

| Decision | In a wrapper script | In Foreman |
|:--|:--|:--|
| **Ceiling** | A shell variable | Budgets come from a policy pack pinned by its hash. The operator can tighten every axis but never exceed it, and there is no override flag |
| **Stop** | A signal you hope lands | A kernel kill of the whole process tree, verified empty |
| **Progress** | The agent's own report | The signed chain, or the kernel's record of what changed |
| **Done** | The agent prints "DONE" | A verifier the pack declares. Verdicts are tri-state and bound to the chain head |

### Stopping Is a Kernel Guarantee
- By default, every supervised process (the agent, the outcome verifier, each fleet worker) is born inside its own cgroup; a host that cannot provide this is reported degraded, and a policy can refuse to run without it. A launcher places itself, reads its membership back, and only then executes the agent, so the agent's first instruction already runs inside the ceilings.
- Every tick ends with `cgroup.kill` over the whole tree. The only accepted proof of termination is reading the group back empty; anything less is reported as a degraded result, never as success. The kill lands at the tick boundary by design, because stopping mid-tick would leave a half-written tree that no verdict covers.
- A separate reaper holds a pipe to the supervisor. If the supervisor dies for any reason, SIGKILL included, the pipe closes and the reaper kills the tree. Before any run starts, a recovery sweep terminates runaway survivors. It judges owner liveness by process ID and start time, so a recycled PID cannot impersonate a dead supervisor.
- The agent runs in a bubblewrap sandbox, and its writes land in its own overlay layer. Network egress is enforced by nftables rules keyed to its cgroup. When exec audit is on, a tracer installs a seccomp floor and records every program executed and every file opened, so that record comes from the kernel, not from the agent.
- Packs *require* trust properties, such as kernel effect accounting, exec audit, egress denial and guaranteed termination. A run claims only the properties it verified about itself at runtime, rechecks them every tick, and halts the moment one lapses. `foreman preflight` probes what a host can actually provide and reports each property as provided, not provided or could not determine. It never folds the third answer into the first.

### Budgets, Progress and "Done" From Evidence
- **Budgets** sit inside the policy boundary. Enforcement is a decorator on the policy engine, so running out is an attested deny in the chain, not a script falling out of a loop. Ticks, wall-clock time, bytes written and model tokens are separate axes, and writes are charged from the structured action at the point it is attested, never self-reported. Across a fleet, the shared token pool is reserved by compare-and-swap before a worker launches. A live fan-out of real agents showed that observing spend only reacts after the money is gone, so admission holds budget up front, and a worker that cannot be funded never starts.
- **Stall** means no effect. Only mutating actions count, reads are not progress, and test output is excluded so that nondeterministic output cannot make a wedged agent look busy.
- **Divergence** means effect without convergence. A distance-to-done that stops falling halts the run, and a lookback window catches the two-state agent that fixes and reverts the same change.
- **Verifiers** are a closed set the pack declares: a pack-supplied command (never agent-supplied), structural probes run through the gate, an *attested* verdict signed by a second party and bound to the current chain head (the air-gapped option), or none, in which case the run can never succeed.
- **Verdicts are tri-state.** A refusal, a tool error or withheld content is *Indeterminate*, which halts the run; it is never folded into Pass. Because a verdict binds to the chain head, an agent cannot obtain a verdict in advance for a head that its own future actions determine.

A run stops for exactly one named reason: **Verified** (the only success), **Budget exhausted**, **No progress**, **Indeterminate**, **Governance** (for example, the pack changed mid-run) or **Diverged**. `foreman explain` describes every refusal offline, including how its check works and who can resolve it, and it never says how to switch a check off.

### Union-Defect Detection Across Parallel Waves
Fan out N agents and every report can be honest and correct in isolation while the combined tree is broken. In the reference case, worker A deletes a helper and its only caller, worker B adds a new call to that helper, and worker C edits something unrelated. No two workers touch the same file, each passes on its own, and a git merge would resolve cleanly. `foreman fleet` runs each worker in its own overlay, merges the layers at a barrier, and runs the pack's probes against the union, which fails. The failure is sealed and the lineage is halted durably: no further wave may build on it until someone explicitly acknowledges it, because retrying from the same parent is exactly what a loop does next. Conflicting edits to one path, or a worker missing from the union, make a passing union Indeterminate. The barrier binds each worker's own signed chain, and `foreman wave verify` rebuilds every wave head offline.

### Evidence an Auditor Checks Offline
- Every action, refusal and verdict lands on a SHA-384 hash-linked chain signed with ML-DSA-87 (CNSA 2.0). A witness can countersign checkpoints into an append-only ledger that refuses a rollback or fork.
- `foreman-verify` is a separate static binary with no network access and no state, "for an auditor who does not take the operator's word for it." It tells a chain verified with its end proven apart from a valid prefix whose end nothing proves, and it holds signed verdicts and approvals to keys the auditor pinned.
- One scanner masks every secret it recognises, in tool output and in the chain, before anything is sealed.
- Every run states the trust properties that were actually in effect, never the ones that were configured.

### Around the Supervisor
| Capability | What it does |
|:--|:--|
| **Detonation** | Judges an untrusted MCP server or agent before approval. It exercises each tool in its own sealed run (or, for an agent, ordinary and hostile tasks), takes the verdict from the kernel record and seals it into the run's chain |
| **Passport** | Replays each new release against runs a person approved, and names new behavior such as a network destination the approved version never dialed |
| **Approve-by-hash** | A named approver signs the program's and the policy's hashes on their own machine with a separate offline tool. Where the policy requires approval, a run without a valid one does not start |
| **Gate for AI-written changes** | AI-written changes are judged in a sandbox by a judge the change cannot reach. Changes to the judge, gate, crypto or verifier always go to a person, and Foreman accepts its own changes through this gate |
| **Framework packs** | Starting policies named for SOC 2, PCI DSS, HIPAA, GDPR and FedRAMP Moderate. Each denies network access by default and requires kernel containment |

Foreman is delivered as a hosted service. Customers run only two small offline tools: the auditor's verifier and the approver's signing tool.

---

## 2. Postern &mdash; Claude Code Products, Rebuilt as Systems the Customer Owns

Postern is a fixed-price conversion service from Interlocutor, LLC for companies whose product was built inside Claude Code (skills, subagents, slash commands, hooks and MCP configuration) and is now stalled at a regulated buyer's security review or an acquirer's diligence. It rebuilds the product as Go MCP servers and governed agents the customer owns, wraps them in an operating envelope, compares the result scenario by scenario with the original, and hands over a signed evidence package mapped to SOC 2 Trust Services Criteria. The positioning in one line: **skills port; governance and evidence don't.** Postern converts and hands over; it does not host.

### Why Harness-Built Products Stall
Skill files already move between agent platforms. What does not move is the behavior Claude Code supplies without anyone writing it down: it makes the tool calls, enforces the permission rules, dispatches subagents, fires hooks, loads reference files on demand and keeps a task list. A security questionnaire asks who can sign in, whether every action is recorded so that an edit shows, how the system is monitored, backed up and changed, and who owns the code. For a product that runs on one person's Claude Code login, none of those questions has a system of record. A conversion gives each of them one.

### The Pipeline
Every stage writes to one append-only, hash-chained evidence ledger, and a person makes the two decisions that matter.

| Stage | What happens |
|:--|:--|
| **Read** | Takes a working copy with every secret it finds redacted, and builds an artifact graph: skill families and their nested modules, subagents, commands, hooks, MCP configs, CLAUDE.md scopes, and shell embedded in markdown fences |
| **Analyze and triage** | Detectors from the host-dependency catalog find each borrowed Claude Code behavior. Each module is sorted into *converts automatically*, *needs assistance*, *needs redesign* or *could be retired*, with its reasons. Static rules set the floor; an optional model pass can only raise it, never lower it |
| **Plan** *(customer approves)* | Groups deterministic tools into MCP servers, judgment into as few agents as can be justified, and reference material into a knowledge server. The customer's Claude Code permission rules carry over: what they forbid is left out or refused, what they ask about waits for approval. Approval covers the plan exactly as written |
| **Build** | Emits Go source from templates: MCP servers with typed inputs and OAuth 2.1, agents on a vendored runtime, the knowledge server. A complete conversion can run with no AI model at all |
| **Add controls** | Generates the operating envelope described below |
| **Verify** | Compares each component with a recording of what the original actually did |
| **Sign** *(delivery engineer signs off)* | Assembles and signs the evidence package, refusing while any precondition is unmet |
| **Hand over** | Releases a one-command deploy kit and runbooks written for non-engineers. Later skill changes are detected, and only the affected components are rebuilt and re-verified |

### The Host-Dependency Catalog
The core IP is a catalog of what a harness-built product silently depends on. Each row has a detector, test fixtures and a replacement:

| Claude Code behavior | Replacement in the owned system |
|:--|:--|
| Subagent dispatch (Task / Agent tool) | A second agent behind an audited broker, or a named mode of the main agent |
| PreToolUse / PostToolUse hooks | Runtime middleware before and after the tool call |
| Settings `ask` / `deny` permission rules | Approval gates, or the tool removed from the agent's allowlist |
| Shell written inside markdown | Extracted, then ported as a typed MCP tool |
| On-demand loading of reference files | A knowledge server with search and read tools, never pasted into the prompt |
| TodoWrite task lists | Plan state persisted by the runtime |
| CLAUDE.md conventions | Compiled into the instructions of every agent in that file's scope |
| WebFetch / WebSearch | Web tools with a domain allowlist and a customer-chosen search provider |

The catalog also records *control-integrity findings*: guards in the original that never covered what a module actually does, such as a hook a script bypasses or a deny rule a script sidesteps. None is dropped or reproduced silently. Each needs a recorded disposition, under the approver's identity, before the plan can be approved.

### The System the Customer Owns
- **Plain Go, no dependency on Postern.** The agent runtime is a small persisted step machine, copied in as source. Every state transition is written to Postgres before its side effect, any instance can resume any run, and a destructive call consumes its approval and records its step in one transaction, so it executes exactly once.
- **Approvals bound to the exact call.** Tools classed as changing or deleting data, and tools covered by an `ask` rule, pause for a person with the approver role. The approval is pinned to a fingerprint of the tool, its full arguments, its target and the session. It is single-use, expires after ten minutes and is recomputed at execution, so a changed destination or argument blocks the call and asks again, showing the approver what changed.
- **Identity.** People sign in through OIDC against the customer's identity provider, with role checks on every request. Services use a bundled, customer-owned OAuth 2.1 issuer: short-lived ES256 tokens, per-tool scopes, RFC 9728 protected-resource metadata and one token per resource.
- **Audit, operations, change.** Audit records are hash-chained per writer stream and linked by a checkpoint chain, written by a database role that can only insert, and rechecked by a static verifier that ships with the system. OpenTelemetry feeds generated dashboards and alert rules. Hourly backups come with a one-command restore drill that compares row counts and recomputes the audit chain. The customer's CI tests, scans, writes SBOMs for and signs reproducible images, and runtime updates arrive as patches the team reviews.
- **Model choice.** Anthropic's API, OpenAI or a compatible service, Amazon Bedrock, or the customer's own Claude Code account. Moving an agent to another model sends it back through verification.

### Verification Against the Original
With the customer's consent, each scenario first runs three times through the original skills in Claude Code headless mode, inside a hardened capture container. Outside services are answered by recorded or contract-generated stand-ins, and nothing but the model API is reachable. Exact comparators, with no model involved, then check the converted tool against that recording: which programs ran, their arguments, the exit, the output and the files written. The evidence may claim only "Matched on N of M scenarios; differences are listed below", and a wording check refuses any blanket equivalence claim. Every difference blocks signing until the delivery engineer accepts it with a written reason. Hand-written expected results need a reason from a fixed list and may cover at most one in ten compared scenarios. Agents prove their plumbing on scripted model turns, including finishing a run across an injected service restart. An AI judge scores free-text answers only under consent that names it; it scores twice in reversed order, and the lower score counts.

### The Evidence Package and the Converter's Own Controls
| | |
|:--|:--|
| **Package** | A public part for the reviewer and a private part for the customer, both hashed into one manifest under an Ed25519 signature. A bundled check script (bash, sha256sum, OpenSSL) verifies the public part on its own |
| **Control matrix** | Each envelope control, how it is implemented and its evidence files, mapped to SOC 2 Trust Services Criteria in a framework-neutral format |
| **Refuses to sign** | An unverified component, an unaccepted difference, a critical vulnerability in any deployed image, a high-severity finding neither fixed nor covered by a VEX statement, a missing SBOM, a found secret, source-derived content in the public part, a broken ledger, or wording that claims compliance, certification or attestation |
| **Privacy boundary** | Customer source reaches a model only through two consent-gated paths, and the type system enforces it: a stage that needs source without the consent token does not compile |
| **Confinement** | Analysis stages run under Linux Landlock. Builds and scans run in a pinned, offline builder container. The converter can start only git, Docker and Claude Code |
| **Its own code** | Rust with unsafe code forbidden, fuzzed parsers, and dependency advisories and supply-chain audits enforced. It runs only on Interlocutor's servers, and customers never install it |

The legal line is fixed: *your auditor attests; Postern hands them the evidence they review.*

---

## 3. KILLBOX &mdash; EDR for AI Agents

KILLBOX applies endpoint security's EPP/EDR split to AI agents, built as an embeddable pre-execution decision engine. **Seneschal blocks the action**: a per-action, default-deny gate at the door. **Tessera kills the chain**: whole-task behavioral conformance that severs an offending call on the wire the moment the chain leaves its declared purpose. KILLBOX fuses the two into one decision behind one boundary, adds containment of its own for the gaps between them, and records every decision on one content-blind, signed evidence spine.

### The Blind Spot It Closes
A default-deny gate judges one call at a time, so it cannot see an attack in which every step is legal and only the chain is a disclosure. Here is the scenario that ships as the product's self-checking demo:

| Step | Action | Seneschal (per action) | Tessera (whole chain) | Verdict |
|:--|:--|:--|:--|:--|
| 1 | Agent reads a payer credential from a clinical MCP server | Permitted tool | A lone read, with nothing to score | **ALLOW**: the agent now carries a secret-tagged fingerprint |
| 2 | Agent calls an administrative delete | Blocked on that server | Never consulted, because the action never ran | **BLOCK** at the door |
| 3 | Agent sends an email, its declared egress tool | Permitted tool | Egress still carrying the step 1 fingerprint: exfiltration path, Critical | **KILL** on the wire |

Tessera scores the *attempt*: the event is minted as a request, so egress is judged before the datum leaves. A second demo covers the multi-agent case. An intake agent reads a patient record on one MCP server, and later a billing agent submits a claim on another server that still carries it. No single action is blocked. Tessera severs the call on the cross-boundary data flow, because the receiving agent declared it may not hold that data class. The detection is an identity match on the fingerprint, not an inference. Both demos fail unless the real engines produce the real block and the real kill.

### The EPP/EDR Mapping
| Endpoint world | Agent world | In KILLBOX |
|:--|:--|:--|
| Process | One agent action: a single MCP tool call or A2A hand-off | The fusion layer |
| Process tree | The causal MCP/A2A action chain across a whole task | Tessera |
| EPP | Per-action, default-deny policy at execution | Seneschal |
| EDR | Whole-task chain conformance and response | Tessera |
| Kernel sensor | The tap every observable action passes through | The sensor boundary |
| Chain of custody | One content-blind, hash-linked record of every decision | The evidence spine |

### One Decision, Four Verdicts
One entry point evaluates every action through an ordered pipeline and returns exactly one verdict. The first gate to deny wins, and the action runs only if none denies.

| Verdict | Owner | Meaning |
|:--|:--|:--|
| **Allow** | Both engines | The action ran. A Tessera alert survives as a sealed signal |
| **Block** | Seneschal | Refused at the door. The action never ran, so the chain is never scored |
| **Kill** | Tessera | The chain left its declared purpose and was severed on the wire |
| **Contain** | KILLBOX | One of nine refusals that neither engine owns (below) |

**Containment in the gap.** KILLBOX contains an action in nine cases:
- the behavioral sensor is dark under a fail-closed tier;
- egress would cross a channel no sensor observes (refused at every tier, so an unhooked path becomes a known refusal);
- a tool falls outside the agent's pre-committed mandate;
- the mandate was committed after the first untrusted input;
- bytes-out or call count passes a per-task, per-session or rolling-window ceiling;
- a would-be sever is held for a human;
- a delegated call exceeds the intersection of every delegator's authority (the confused deputy);
- an action cannot be represented for scoring;
- an action claims a session other than the one the engine governs.

Whether an action counts as egress is derived from the agent's declared intent. A per-call flag can only add egress, never remove it.

### The Tier Dial and Response Safety
One setting chooses the trade between availability and security:

| Tier | Sensor dark | Critical chain drift |
|:--|:--|:--|
| **Bolt-on** | Fails open, detect-only | Alert: the action proceeds with a signal |
| **Regulated** | Fails closed: no coverage, no execution | Escalate: the action is held for a person |
| **Sovereign** | Fails closed | Recall: the chain is severed on the wire |

Response safety puts bounds on the kill switch itself:
- A sever below a confidence threshold is held for a human.
- A blast-radius circuit breaker holds further severs once too many fire within a window.
- A break-glass reversal requires two distinct operators and is itself attested.
- Before a new behavioral baseline is armed, KILLBOX scans it for the read-then-egress signature that would teach the monitor an exfiltration path as normal, and arming requires a human approver.

### Content-Blind Evidence Spine
- Every decision seals one record of IDs, verdict tokens, rule IDs and hashes. The protected datum appears only as its SHA-384 hash. A test asserts that the payload bytes never appear in the serialized record, and records with unknown fields are refused on read.
- The seal is length-prefixed, so no field value can forge the boundary of the next field and two different records cannot share a digest. Hashing and signing run on AWS-LC, with no `ring` and no OpenSSL.
- Each record is appended to an Ed25519-signed, hash-linked spine inside the same call that made the decision. With durable storage it is fsynced before the call returns, and a failed durable write is a refusal: a decision never outlives its record.
- The spine produces an RFC 6962-style signed tree head over SHA-384. `killbox verify` re-checks a spine against an externally pinned key and a previously published checkpoint, which is what detects a truncated log. KILLBOX states plainly that a hash chain alone proves only internal consistency.
- Break-glass escrow answers "was this record disclosed?" without giving up content-blindness by default. It is off unless enabled, sealed with AES-256-GCM, dual-control to capture and to open, and time-boxed. Its policy fields are bound into the encryption, so editing them makes the blob refuse to open.

### Composition, Not a Rewrite
KILLBOX drives the real public libraries of both engines, with one call into each in a fixed order and no fork, vendored copy or local patch. Each engine keeps its own repository and tests, and Citadel compiles the policy for both halves. The evidence library depends on neither engine, so an auditor can verify a spine without the software that produced it. A synthetic attack corpus drives the real engine through every containment reason and the tier dial, and re-verifies the signed spine for each scenario.

---


<div align="center">

# Design-Time Compilers

*Governance compiled in before anything runs, and recovered from agents you did not build.*

</div>

<br>

---

## 4. Castellan &mdash; Agent Governance Compiler

Castellan compiles a declarative YAML agent specification into a governed agent runtime, either Python or a hardened Rust binary, and the governance is part of the compiled artifact. It is built for teams whose agents must refuse what they are told to refuse, stop when an operator says stop, and call only the tools they are pinned to, including in defense and air-gapped deployments.

### The Compilation Pipeline

Every spec goes through the same five deterministic stages. No spec bypasses the pipeline.

| Stage | What It Does |
|:--|:--|
| **Parse** | Loads the YAML spec into typed Pydantic v2 models, so a misconfigured governance field fails at compile time, not in production |
| **Compose** | Merges prompt blocks, applies inheritance, resolves references. Block content renders in a sandboxed template engine, which closes server-side template injection at compile time |
| **Optimize** | Token-budget, compression and cost analysis. Knowledge bundles are sized to the agent's actual model context window |
| **Validate** | Schema and governance checks, plus a hard floor on system-prompt depth. A tool bound to an MCP server the spec never declares is a hard error, because a governed agent cannot hold a tool whose provenance it cannot state |
| **Render** | Emits the compiled agent for execution, export, testing or audit |

Code generation treats the spec as untrusted input. Spec text placed into generated Rust or Python source is escaped, which closes code injection through hostile spec fields. This was verified by compiling hostile system prompts with the real Rust compiler.

### Governance Enforced in the Runtime Loop

| Control | Mechanism |
|:--|:--|
| **Constitution** | Severity-ranked principles (critical through info) that decide whether a violation blocks output, penalizes a gate score or is logged |
| **Inline guardrails** | PII redaction, prompt-injection and exfiltration filtering on input, and hallucination checks against tool results. The most restrictive outcome wins (BLOCK > REDACT > WARN > PASS) |
| **Enforcing gate hooks** | Lifecycle and Seneschal hooks are registered as enforcing, and the loop reads their verdict before each turn and before each tool call. A suspended or retired agent does not run, and a blocked call does not execute |
| **Destructive actions** | Unknown tools default to destructive. A human rejection blocks the call and records a refusal. If no approval channel (Slack, Teams, email) is configured, the call is denied. Per-step gates run before tool side effects |
| **Blocked tools** | Calls are refused by tool name or by tool category before the risk check |
| **Kill switch** | Checked every turn and fail-closed: any kill file present stops the agent. HMAC-authenticated kill files (HMAC-SHA384) log a verified issuer and reason |
| **Activation gate** | An agent that declares required MCP servers will not start unless those servers are configured and actually reached |
| **Agent identity** | Each turn gets a proof-of-possession agent JWT attached to outbound A2A envelopes. Verifiers enforce audience and refuse a replayed token ID |
| **Lifecycle** | STAGED &rarr; ACTIVE &rarr; SUSPENDED &rarr; DEPRECATED &rarr; RETIRED, enforced through the gate hooks above |
| **Cost** | Per-session budgets drive cost-aware model routing. Cached turns are not billed as new spend |

### Tool Supply-Chain Defense

Compiled agents, Python and Rust alike, are MCP clients built to the MCP 2026-07-28 revision. They send the per-request protocol envelope, cross-check routing headers against the message body, and refuse a reply whose JSON-RPC id does not match the attempt. They also support OAuth 2.1 client credentials and client-certificate mTLS. The client has been verified against a real authorization server and a Charlotte-generated server.

- **Integrity pins.** Each tool is pinned with SHA-384 over one canonical form shared by Citadel, Charlotte, Castellan and Seneschal. The live definition is hashed before registration. On a mismatch the tool is never registered, so the model never sees the mutated description.
- **Closed surface.** A pinned server cannot add tools. A new tool it offers without a pin is refused, because it is either a rug-pull addition or a stale spec, and both need a human.
- **Mid-session swaps.** The tool list is re-fetched and re-verified when the server's cache window expires. This catches a description swapped *during* a session.
- **Poisoned results.** Tool outputs are scanned for injection patterns, as well as tool definitions.
- **Policy authority.** With Seneschal configured, every call runs check &rarr; result &rarr; complete. Under fail-closed, a transport error is treated as a deny. The Rust client refuses servers that do not advertise the current protocol revision instead of downgrading.

### The Hardened Rust Target

The defense profile is selected automatically from the compliance framework (DoD IL4/IL5, FedRAMP, CNSSP-15, CMMC). It emits a hardened static binary: FROM scratch, static musl, RELRO+NX, LTO, stripped, panic=abort, overflow checks. The container is built against DISA STIG. The dependency lock is resolved at export time, so image builds are reproducible and locked.

| Surface | Behavior |
|:--|:--|
| **mTLS A2A server** | rustls with a mandatory client certificate from the configured CA. The peer identity comes from the verified certificate, and a request body that claims a different caller is rejected as a spoof. Missing certificate material is a startup error, never a plaintext fallback |
| **Fail-closed allowlist** | An empty peer allowlist admits nobody |
| **Signed Agent Cards** | Ed25519 over RFC 8785 canonical JSON, per A2A v1.0.1. Discovery can require signed cards, and a bad signature under a trusted key is always refused |
| **Cross-territory crossings** | In defense mode the Drawbridge crossing token is verified (HMAC-SHA384; sender must equal the mTLS-verified caller; recipient must be this agent; token unexpired). Without the territory key the agent refuses to start |
| **Autonomy ceiling** | A process-wide action counter. New tasks are refused once headroom is exhausted |
| **Air gap** | The same governed agent can run against a local Ollama endpoint |

### Compliance Mapping, Audit and CI

- **Scored frameworks:** EU AI Act, NIST AI RMF, NIST CSF, ISO/IEC 42001, ISO/IEC 23894, ISO/IEC 27001, SOC 2, OWASP Top 10 for Agentic Applications, MITRE ATLAS, CSA AI controls, plus vendor-risk, incident-response and data-retention scorers.
- **Framework reports:** HIPAA, PCI DSS v4.0, GDPR Article 22, FINRA 2026, MAS AI Risk Management, Singapore IMDA, CoSAI, NIST IR 8596, ISO/IEC 42005, CSA ATF and Claude's constitution. Defense baselines (DoD IL4/IL5, FedRAMP, CMMC, CNSSP-15) are applied as behavioral-policy defaults inside the emitted agent.
- **Audit report:** a seven-section report covering identity, controls, execution, risk, security (Aegis findings), findings and attestation. It renders to JSON, HTML or PDF and is mapped to AIUC-1, ISO 42001, NIST AI RMF, OWASP LLM Top 10 and MITRE ATLAS.
- **Governance diff in CI:** `castellan ci-diff` compiles the base and head specs, scores governance on both, and returns APPROVE / REVIEW / BLOCK, with output formatted for GitHub or GitLab.

### Runtime and Deployment

The async ReAct runtime supports Anthropic (adaptive thinking, plus prompt caching of the governed system prompt and tool prefix), OpenAI, Google and Ollama. It adds circuit breakers, token-bucket rate limiting, response caching and memory governance. Multi-agent orchestration supports **Supervisor**, **Pipeline**, **Broadcast** and **Peer** patterns, and inter-agent messages need approval from both sender and receiver policy. Export targets:

- Python package, Docker, FastAPI server, Kubernetes, Temporal workflow
- Claude Code skills in the standard SKILL.md format
- Client delivery packages and air-gap bundles
- Governed exports for LangGraph, CrewAI, AutoGen and Haystack, carrying a kill switch and compliance logging
- The hardened Rust binary

---

## 5. Charlotte &mdash; Context Engineering Compiler

Charlotte compiles YAML specifications into validated system prompts, agent skills and governed MCP servers. MCP servers are the tool servers that agents call. Charlotte treats prompts and tool surfaces as supply-chain artifacts: every prompt is security-scanned, and every generated server carries hash-pinned tool descriptions. A tampered tool will neither compile nor start.

### The Compilation Pipeline

Compilation is deterministic, with no LLM in the compiler. The same spec always produces the same output.

| Stage | What It Does |
|:--|:--|
| **Parse** | Reads the spec and resolves blocks from a 107-template library across 21 block types. Custom blocks auto-register through plugins |
| **Compose** | Assembles blocks in type-precedence order and enforces composition rules (singletons, mutual exclusions, co-requirements). A malformed condition *excludes* its block (fail closed) |
| **Optimize** | Eight passes: dedup, merge, strip, normalize, reorder, compress, per-model token budget, provider hints |
| **Validate** | 89 security patterns across 22 categories, conflict detection, typed validation codes and hard token floors |
| **Render** | Provider-specific output for Anthropic, OpenAI, Gemini and generic targets, in 20 export formats |

Depth is enforced by tier: **single-turn** prompts need at least 18K tokens, **multi-phase** 35K and **agent-orchestrating** 55K. Each tier also requires specific block types. An agent prompt, for example, must include system, task and tool-use blocks plus routing, planning, memory, agent or safety structure.

### Block Library

| Category | Block types |
|:--|:--|
| **Instruction core** | system, task, few_shot, chain_of_thought, planning, meta |
| **Agents and tools** | tool_use, agent, routing, memory, conversational |
| **Knowledge** | rag, retrieval, extraction, evaluation |
| **Safety** | safety (injection defense, PII protection, data boundary, NIST 800-53, output sanitizer), guardrail (input/output validators, PII shield, DoD baseline) |
| **MCP-native** | mcp_tool, mcp_resource, mcp_prompt, mcp_auth (credential, OAuth, transport) |

New blocks can be drafted by an LLM-assisted builder (analyze &rarr; reference &rarr; generate &rarr; validate &rarr; refine &rarr; emit). Its output must pass a 12-check quality gate before it can join the library.

### Security Scanning and Testing

| Capability | Implementation |
|:--|:--|
| **Prompt scanner** | Covers advanced injection, MCP tool poisoning, context poisoning, exfiltration, privilege escalation, sandbox escape, model manipulation, supply chain, bias, hallucination risk and GDPR/HIPAA/PCI handling. It includes 35 DoD patterns mapped to NIST 800-53 families, such as non-FIPS cryptography |
| **STIG export** | Generates a DISA STIG-format checklist from scan findings |
| **Red team** | Adversarial testing aligned to the OWASP LLM Top 10 |
| **Test harness** | 30 assertion types (regex, JSON schema, LLM judge, similarity, no-PII, grounded), parallel multi-model runs, regression baselines, perturbation robustness testing and property-based tests |
| **Signed artifacts** | Tool manifests are scanned against CoSAI MCP threat patterns (tool poisoning, rug pull, shadow tools, consent bypass, audit evasion) and signed with Ed25519. Skills compile through a nine-stage pipeline (schema, tool binding, data permissions, constraints, security scan, hash, Ed25519 signature). Cross-domain channel configs are signed with the same key |

### Governed MCP Server Generation

One manifest contract drives four targets: **Python** (FastMCP), **Rust** (rmcp, hardened static build), a **TypeScript** bundle (governed Node.js with OAuth 2.1 and injection defense), and **quantized** Python/Rust servers for local models. The quantized targets cap tool and parameter counts, compress descriptions, flatten schemas and log every change in a report. Every generated server enforces the following:

| Control | Behavior |
|:--|:--|
| **Compile-time refusal** | A tool matching a blocked name or category will not compile. A tool whose description or parameter descriptions no longer match its SHA-384 integrity pin will not compile, so a rug pull is caught at build time |
| **Startup self-check** | Re-hashes the live tool surface before serving and exits on any difference |
| **Per-call chokepoint** | Checks the kill switch on every call, refuses blocked tools, and enforces argument constraints (allowed values, min/max, pattern, max length, required) before the handler runs |
| **Protocol integrity** | MCP routing headers must match the JSON-RPC body. A batch with one mismatched message is refused whole. Cache lifetime and scope come from the governance block, so allowlisted answers are never marked publicly cacheable |
| **Tamper-evident audit** | Every event carries a request ID and a SHA-384 hash chain (previous/event hash), re-seeded across restarts. A verifier detects an edited line. Output formats: JSON, CEF, syslog |
| **Caller identity** | Once OAuth is configured a bearer token is required and verified against the JWKS (signature, expiry, issuer, audience). The caller's identity comes from the verified token, a conflicting header is refused, and tasks are scoped to their owner |
| **Defense mode** | mTLS is mandatory (CAC/PKI) and the server will not listen without a CA. It adds classification banners and structured audit. The Rust build ships in a container built against DISA STIG (FROM scratch, static musl, non-root), and its Seneschal registration carries the spec hash and is fatal on failure |
| **Honest coverage** | Each server writes a governance manifest that labels every declared field as enforced, documented, or carried for the runtime layer. The artifact itself states what it enforces |

### Delivery

Export formats include text/JSON/YAML/HTML, API payloads, LangChain and Langfuse, skills for Claude Code, Cursor, Codex and OpenCode, multi-prompt workflow servers, and GitHub Actions CI. The **DoD delivery bundle** adds a System Security Plan, configuration-management record, ports/protocols/services listing, runbook, air-gapped quickstart, data-handling statement and SBOM companion. Server generation can be gated on Citadel's ship gate. That gate can start the generated server over mutual TLS and confirm its live tool hashes against a real Seneschal before the build is accepted.

---

## 6. Citadel &mdash; Compliance-Aware Design Intelligence

Citadel is the platform's design front end and compliance engine. It turns a plain-language description into compiler-ready Castellan and Charlotte specs whose governance fields become runtime enforcement rules. It also generates regulatory evidence (SSPs, POA&Ms, STIG checklists, posture reports) from live code. Citadel is where a declared compliance framework becomes concrete policy for every enforcement point downstream.

### Design Modes

| Mode | Description |
|:--|:--|
| **`citadel design`** | Interactive, conversational design session |
| **`citadel forge`** | Voice-first automated pipeline: dissect &rarr; design &rarr; fleet &rarr; output, with three approval gates |
| **`citadel serve`** | An MCP server that exposes Citadel's introspection, spec-generation, compliance and security tools to any MCP client |
| **`citadel conductor`** | Stage-based pipeline across five tiers (Sketch, Dev, Commercial, Regulated, Sovereign). Every stage writes content-addressed, SHA-384-hashed artifacts. Runs are resumable, and any upstream change invalidates downstream stages. It runs on the Claude Code CLI with no API key |

Design is grounded in the real compilers. Citadel reads the Castellan and Charlotte codebases live on every call (never cached) and validates every generated spec against them. Domain dissection maps an organization's processes and agent opportunities. Decomposition applies a "Why not one agent?" test before proposing a fleet.

### Compliance Profiles Drive Everything

Each framework profile carries behavioral defaults. A declared framework flows into decomposition, both spec generators, behavioral policy, fleet artifacts and output provenance. Explicit author settings always override the defaults.

| Sector | Profiles |
|:--|:--|
| **Federal and defense** | FedRAMP Low/Moderate/High, DoD IL4 and IL5, CNSSP-15, CMMC Levels 1&ndash;3, NIST IR 8596 |
| **Healthcare and privacy** | HIPAA, GDPR |
| **Financial services** | PCI DSS v4.0.1, SOX ITGC, GLBA Safeguards Rule, FFIEC IT Handbook, SR 11-7 / OCC 2011-12, FINRA 2026, MAS AI RM, SEC Reg D 506(b)/(c) |
| **AI governance and assurance** | EU AI Act (high-risk and limited-risk), ISO/IEC 42005, Singapore IMDA, SOC 2 Type II |
| **Professional and sector** | Legal-practice (ABA ethics, privacy counsel, family law), HUD Fair Housing, multifamily property management |

### Policy Compilers

Every compiler is deterministic. They use no LLM and run air-gapped.

| Compiler | Output |
|:--|:--|
| **Behavioral policy** | Built from stated intent merged over framework defaults, or fitted from observed Vigil metrics under compliance ceilings |
| **Call stack** | Chain depth, circular-call detection, privilege-escalation prevention, sequence authorization |
| **Autonomy progression** | Tier-based promotion and demotion rules |
| **Crossing policy** | Drawbridge territory allowlists, signatures, rate limits and crypto suite (HMAC-SHA384, or hybrid post-quantum by default for DoD IL5 and CNSSP-15) |
| **Governed failover** | Health checks, warm standby, spec-hash verification and attestation-chain requirements |
| **Tool description scan** | 22 patterns at four severities: embedded directives, sensitive paths, exfiltration URLs, hidden execution, self-promotion, cross-server shadowing |
| **Tool integrity** | SHA-384 pins over one canonical form shared with Charlotte, Castellan and Seneschal. Seneschal re-hashes at runtime |
| **MCP topology and trust** | Expected interaction graph (fan-out, hop depth, undeclared edges), plus behavioral trust decay (zero trust with memory) |
| **Delegation mandates** | Signed (Ed25519) per-task warrants that commit an agent to its declared plan before it reads untrusted input, so actions introduced by an injection fall outside the warrant. Each warrant must stay inside its standing scope. For delegation chains, modeled on the IETF WIMSE delegation-chain draft, a child binds to its parent's hash inside the signed claims, and compilation refuses any child whose tools, targets, parameters, limits, expiry or depth exceed the parent's |
| **Argument policy** | Constraints derived from each tool's own input schema, plus path-traversal denial under a framework. Signed with a detached Ed25519 signature over the policy file's exact bytes; a requested signature never silently degrades to unsigned |

A single fleet generation call emits coordinated artifacts:

- Agent and MCP-server specs, with MCP bindings (endpoint, transport, protocol revision, bearer auth under a framework, integrity pins)
- Bilateral A2A trust policy
- Seneschal registration with spec hashes
- Protected-field configuration for the command channel
- Vigil behavioral baselines
- HMAC and Merkle provenance manifests
- Per-agent SR 11-7 model cards

### The Ship Gate

`citadel qa-gate` audits each compiled agent or MCP server before it ships:

- a CNSA 2.0 / CMMC cryptography scan
- a tool-poisoning scan over manifests, Python tool decorators and Rust tool definitions
- structural bundle integrity
- governance hook checks for the kill switch and Seneschal registration, plus drift between the documentation and the artifact

An optional **live runtime probe** starts the compiled server over loopback mutual TLS with a throwaway PKI and acts as an MCP 2026-07-28 client. It checks live tool hashes against the design-time pins and asks a real Seneschal for the canonical verdicts. The canonical tool must be allowed; tampered descriptions, protocol downgrades, injected results and sampling requests must all be refused.

The outcome is FAIL, INCOMPLETE or PASS. A check that did not run is never counted as a pass, and any waiver is written into the record. The record is an Ed25519-signed attestation that can be verified against a pinned key. Citadel-generated build scripts run the gate on every server. `citadel prove` adds scenario-based governance testing (baseline, boundary, adversarial, governance, kill switch) plus MCP and A2A wire-protocol attack scenarios, and maps each violation back to the exact spec field to fix.

### Compliance Engine

| Capability | Implementation |
|:--|:--|
| **Live codebase scanner** | Maps facts from Python, Node/TypeScript, Go, Rust, Java/Kotlin, C#, Ruby, Terraform, CloudFormation, Kubernetes/Helm, CI/CD, SBOMs and container hardening to NIST 800-53. It never caches results |
| **Posture and coverage** | Classifies each control as satisfied, observed, gap or risk against the framework's NIST 800-53 surface, annotated with native criteria (e.g. SOC 2 CC6.1, HIPAA &sect;164.312). An adversarial verifier panel refutes false positives before scoring. Adds drift versus a prior baseline and one leverage-ranked remediation plan that fixes a control once across every framework that needs it |
| **FedRAMP** | SSP in OSCAL JSON plus POA&M at Low, Moderate or High. Baselines come from the official FedRAMP Rev 5 data, with a hash of each source recorded |
| **NIST 800-171 / CMMC L2** | SSP and SPRS score per the DoD Assessment Methodology. The 800-171A objectives catalog is generated from official NIST data, and a requirement counts as met only when all of its objectives are met. Emits a DoD POA&M |
| **Other generators** | DISA STIG checklist (CKL export, CAT I&ndash;III); ISO/IEC 42001 assessment; FDA PCCP bounds tracking; IEC 62304 / ISO 14971 documentation; GLBA, PCI DSS, FFIEC and SOX ITGC reports with NIST crosswalks |
| **Dynamic evidence** | Foreman detonation verdicts (from running an untrusted agent in containment) become compliance facts. They are credited only where the evidence concerns the subject, not the test rig, and a single run counts as *observed*, not *satisfied*. Containment concerns surface as risks |

---

## 7. Catechist &mdash; Prompt Design with Provenance

Catechist is a command-line prompt designer. A scenario goes in; a Charlotte spec, a paste-ready production prompt and a complete audit trail come out. Every design decision is recorded in a provenance block, and later commands read that block to replay, explain, diff and challenge the prompt. The same tool also audits prompts and agent skills from any source for embedded attacks.

### From Scenario to Prompt

| Step | What Happens |
|:--|:--|
| **Diagnostic interrogation** | A catalog of plain-language questions (technique names never appear) asked in maximum-information-gain order. Questioning stops once no remaining answer could change the technique selection |
| **Answer inference** | Answers are inferred from the scenario only when every matching cue agrees, or when a model pass quotes the scenario verbatim as evidence. This favors precision over recall: a wrong inference silently changes the design, while a missed one just becomes a question |
| **Composition router** | Routes the answers across a 25-technique catalog (from few-shot and chain-of-thought to ReAct, Reflexion, chain-of-verification, self-discover and constitutional prompting). Combinations are checked for conflicts and capped at seven techniques |
| **Knowledge** | Every composition carries a glossary/examples/standards floor. Each knowledge need resolves to a library match, then a generated scaffold, then an explicitly tagged gap |
| **Render** | Charlotte's own compiler produces the prompt body, which is identical to Charlotte's output. The Charlotte tier is derived from the blocks actually emitted (agent tier only when a tool-use block is present), and density floors are enforced with no fill markers shipped |

### The Provenance Record

Every spec carries a versioned provenance block, read and written by one module only:

- **Scenario:** a SHA-384 hash of the scenario, plus the tool, compiler and environment versions
- **Composition:** chosen techniques with weights and rationale, and *dropped* techniques with the reason each was dropped
- **Knowledge:** bundles with SHA-384 content hashes, and the declared gaps
- **Framework:** the compliance profile, when an engagement vertical is applied
- **Diagnostic session:** each answer's source (operator, vertical template, inferred with quoted evidence, or default)
- **Lineage:** for refined specs, the parent spec hash, the critique and the deltas applied

### Closed-Loop Commands

| Command | Purpose |
|:--|:--|
| **`replay --verify`** | Regenerates the spec from provenance alone and reports drift in five categories (knowledge, compiler, technique, missing bundle, environment) |
| **`counterfactual`** | Simulates each alternative answer to show which questions actually shaped the design |
| **`explain`** | Plain-language narration for engineer, stakeholder or auditor audiences |
| **`diff`** | Semantic spec-to-spec comparison across composition, blocks, variables, knowledge, provenance and rationale, with JSON output for CI |
| **`lint`** | 14 deterministic prompt-engineering rules: no fill markers, outcome-first blocks, disciplined MUST/NEVER use, explicit stop rules on long prompts, a do-not-invent instruction when knowledge is attached, tier density, provenance completeness |
| **`eval`** | Hard, shape and soft scoring of test cases, with regression detection against prior runs. Run records are sealed with SHA-384 digests |
| **`refine` / `refill`** | Turn an operator critique into structured deltas and a child spec, and re-fill weak blocks |
| **`agent build`** | Emits a Castellan-conformant agent spec that carries the source provenance forward |

### Prompt and Skill Integrity Review

`catechist skills audit` takes any prompt or skill (a file, a directory or stdin) and scores it across three static layers. It produces a per-layer scorecard and an HTML report. An optional model pass confirms or suppresses the judgment-based findings. `catechist skills conform` then runs the artifact itself against behavioral tests (system-prompt leak resistance, refusal posture, output format) and hash-records each input and output.

| Layer | What It Catches |
|:--|:--|
| **Construction** | Vague or over-long triggers, thin bodies, fill markers, broken or orphaned bundle references, oversized skill bodies |
| **Security and integrity** | Embedded override directives, exfiltration URLs and webhooks, hidden HTML and zero-width characters, cross-artifact shadowing, tool-call hijacks, known jailbreak signatures, credential requests, system-prompt extraction language, encoded payloads, persona override, authority spoofing |
| **Operational governance** | Undeclared autonomy posture, missing refusal or escalation paths, over- or under-declared tool surface, side effects without confirmation, destructive capability without authorization |

### Supply-Chain Hygiene and Fleet Role

- **Knowledge library.** Bundles have SHA-384 hashes and revision history. Client-scoped libraries keep one engagement's material out of another's. On import, Catechist verifies the attested manifest digest and every bundle hash before writing anything (fail closed, including dry runs), and refuses archive members that escape the extraction directory or are links.
- **Shared linting.** Castellan and Chancery reuse Catechist's prompt-text lint to check prompts that were not designed in Catechist.
- **Detonation reporting.** An overclaim linter checks compliance narratives against their evidence. A subject-defect analyst grounds every reported defect in captured kernel evidence, never blames the subject for test-rig behavior, and names the control the defect blocks rather than prescribing a fix.
- **Air gap.** Every command has a deterministic no-LLM baseline. Model-assisted steps run through the Claude Code CLI, with no API key.

---

## 8. Recon &mdash; AI Agent Inspector

Recon inspects AI agents you did not build: source code from any major framework, MCP server configurations or live endpoints, and A2A agent cards. It reverse-engineers the governance contract the agent actually implements: its tools, permissions, constraints and data access. It returns a deterministic verdict with findings tied to source lines and compliance citations, plus a reconstructed spec that can be recompiled through Castellan.

### The Pipeline

| Stage | What Happens |
|:--|:--|
| **Extract** | Deterministic. 21 framework adapters parse the code with AST, regex and tree-sitter, resolving symbols and imports across files. Six analysis passes (call graph, data flow, taint, topology, string propagation, class hierarchy) trace injection paths and score exploit paths. Every extracted fact carries a confidence level |
| **Reconstruct** | Finds governance gaps and mismatches between what the owner declares and what the code does: undisclosed tools, data access or APIs, and hardcoded credentials. It then generates the agent spec the system *should* have shipped with, annotated with confidence, gap and mismatch markers |
| **Report** | Produces the audit package, the framework assessments and the verdict |
| **Prove** | Optional behavioral tests against the live agent |
| **Watch** | Optional continuous monitoring for governance drift |

Supported frameworks include LangChain, LangGraph, CrewAI, AutoGen, OpenAI Agents SDK, Google ADK, Amazon Bedrock Agents, Semantic Kernel and DSPy. Generic Python plus JavaScript/TypeScript, Java and Go are covered through tree-sitter. Multi-agent systems are detected with five strategies, from call-graph clustering to explicit markers. Extraction is deterministic by default, and every model-assisted step has a deterministic fallback, so Recon runs fully air-gapped. When a model is used, its prompts include injection defenses for the untrusted source code, and every response passes through a strict schema-coercion layer.

### MCP and A2A Scanners

A file path is scanned statically. A URL switches to a live probe: Streamable HTTP for MCP, and well-known agent-card discovery for A2A.

| MCP family | What it catches |
|:--|:--|
| **Credentials / permissions** | Hardcoded keys, plaintext credential storage, wildcard scopes, unrestricted command execution |
| **Tool poisoning** | Embedded directives in descriptions, non-printable characters in names, oversize descriptions |
| **Input validation / network** | Missing schemas, unbounded inputs, plaintext endpoints, non-allowlisted egress, loopback services bound to all interfaces |
| **Supply chain / cross-tool / drift** | Unsigned packages, known-CVE dependencies, output&rarr;privileged-input cascades, new tools or scope changes without re-approval |

| A2A family | What it catches |
|:--|:--|
| **Auth / transport / signing** | No auth on destructive skills, bearer tokens over HTTP, unsigned destructive skills, deprecated algorithms |
| **Credentials / permissions / webhooks** | Secrets embedded in cards, wildcard scopes, plaintext or non-allowlisted webhooks |
| **Skills / trust** | Embedded directives, duplicate or oversized skill declarations, open trust combined with destructive skills |

Findings are also emitted as SARIF 2.1.0, so they land directly in GitHub code scanning, Azure DevOps and IDE SARIF viewers.

### Verdicts and Sealed Evidence

The verdict workflow runs **scan &rarr; map &rarr; verdict &rarr; playbook &rarr; seal** against MCP, A2A or agent-source targets:

- **Map.** Each check maps to priority-tagged citations (blocker, elevated, advisory) across PCI DSS 4.0, HIPAA, SOC 2, FedRAMP, NIST 800-53 Rev. 5, NIST AI RMF, ISO 27001:2022, GDPR, the EU AI Act and the OWASP LLM Top 10 (2026).
- **Verdict.** Three tiers, derived deterministically from finding counts and the governance score under the selected policy, with no LLM in the decision. The top tier means every severity count and the governance score are within the policy's limits. **CONDITIONAL** means high- or medium-severity findings exceed the policy's allowance. **REJECTED** means critical findings exceed it or the governance score falls below the policy minimum. Policies come built in (strict, relaxed, PCI-tuned, HIPAA-tuned) or as custom YAML that sets those limits. CI mode fails the pipeline on a rejection.
- **Playbook.** Per-framework remediation steps, ordered blocker first.
- **Seal.** The canonical bundle (target digest, scan output, policy, verdict, timestamp) is sealed with a SHA-384 digest. `verify` recomputes it, and `renew` re-scans under the same policy and chains the new result to its parent.

The governance score uses calibrated bands that separate an *ungoverned* agent (controls absent, but benign) from a *malicious* one (attack directives, embedded exploits, exfiltration).

### The Audit Package

Each scan produces a reconstruction report and a compliance manifest with a full score breakdown. It also produces an auditor checklist with no pre-checked boxes, so auditors verify every item themselves. The package includes a CycloneDX 1.5 AI-SBOM, a business-language risk explainer for every mismatch class, and an OWASP LLM scorecard. Reports render to JSON, Markdown, PDF and self-contained HTML with no JavaScript and no remote assets.

Framework assessments cover the EU AI Act (risk tier, Articles 9&ndash;15 and an Annex IV technical-documentation draft), NIST AI RMF, the OWASP LLM and Agentic AI Top 10s, GDPR, HIPAA, PCI DSS v4.0, SOC 2, ISO/IEC 42001 and ISO/IEC 27001. A cross-standard synthesis flags contradictions between frameworks and deduplicates remediation, and a CoSAI MCP threat mapping is included. Controls that static analysis cannot verify are marked *not assessable*, never guessed.

### Where Inbound Meets Outbound

Castellan, Charlotte and Citadel compile governed agents *outward* from specifications; Recon works *inward* from agents that already exist. Its reconstructed spec passes Castellan's spec validation, so an existing agent can be recompiled as a governed one: **scan &rarr; reconstructed spec &rarr; `castellan compile` &rarr; governed agent**. Recon's output also feeds Aegis (pre-deployment audit), Charlotte (knowledge prompts) and Vigil (a behavioral baseline). A persistent case file follows the agent through every stage. Recon ships as standalone CLIs, a zero-dependency prescan package and a GitHub Action.

---


<div align="center">

# Runtime Authority &amp; Detection

*Deterministic decisions on every governed call, behavioral detection across whole tasks, and the execution substrate beneath them.*

</div>

<br>

---

## 9. Seneschal &mdash; Runtime Policy Authority

Seneschal is the on-premises policy decision point for governed agent fleets: a single hardened Rust binary that every agent-to-agent message and every agent-to-tool call is checked against before it happens. It enforces the policy Citadel compiles (it never authors policy), denies by default, and records every verdict on a hash-chained, head-anchored log.

### Where It Sits
Seneschal is a decision point, not an inline proxy. The enforcement point (the agent runtime, or a proxy in front of an MCP server) asks for a verdict over REST or through the standard AuthZEN 1.0 evaluation API, then honors it. Each verdict comes back with a decision id and the hash of its attestation record. One registry governs both Castellan-compiled agents and Charlotte-compiled MCP servers under the same policy model, and the server-to-agent direction (what a tool hands back) is screened as well as the agent-to-server call.

### Check Families
| Family | What gets decided |
|:--|:--|
| **Agent-to-agent gate** | Sender and recipient status and delegation scope; agentic JWT signature, expiry, audience and replay; bilateral policy (both sides must allow the peer, the data types and the size); minimum autonomy level to initiate; per-pair rate limits; peer trust score; the recipient must advertise the requested capability |
| **MCP access gate** | Caller is an agent and target a server; server kill switch; agent trusted by the server; tool exposed and not blocked by name or category; required scopes proven by the caller's token; human-approval requirement; per-agent call rate. Under default-deny an empty allowlist admits nobody |
| **Behavioral governance** | Per-pair turn limits, delegation targets and chain depth, escalating cooldowns after a block, escalation to a human on low self-reported confidence, validation checkpoints, loop detection, disallowed-behavior patterns matched against the call's arguments, token and cost budgets |
| **Tool integrity** | Tool descriptions scanned for injection phrasing; the presented description's SHA-384 compared against Citadel-compiled pins to catch rug pulls. With integrity on, a call that presents no description is refused |
| **Call-chain governance** | Depth limit, circular-call detection and prohibited sequences (for example, reading secrets then sending email), tracked per chain or session id; a chain policy with no chain identity is a refusal, not a skip |
| **Protocol floor** | A client that negotiated an MCP revision older than the pinned floor, or declared none, is refused before any behavioral budget is spent |
| **Tool-result screening** | Size cap, injection scan of every text block a tool returns, denied data labels, refusal of server-initiated sampling, declared-capability checks on server input requests |
| **Identity and crossings** | Per-node SPIFFE identities, with revoked or expired identities refused; per-call proof of the calling agent; cross-territory messages verified by HMAC-SHA384 before allow/block lists and rate counting |

Extended pipelines cover a skill registry, a cross-domain transfer workflow that labels data from Unclassified through TS/SCI and requires signed human approval, quarantine and release (a policy layer, not an accredited cross-domain solution), and bilateral federation agreements between Seneschal instances with a mutual kill switch. When both an agent and a server carry policy, the two are merged field by field and the stricter side wins each field; every verdict records which sides contributed.

### Human Approval Without a Bypass
A "human approval required" denial carries a requestable access request, HMAC-bound to the attested decision that produced it. An operator decides it, and the approval itself grants nothing: the enforcer re-evaluates with the approval attached, and Seneschal converts exactly that one denial into an allow, for that subject, action and resource, until it expires. Any other denial still stands, a forged approval leaves the denial in place, and every transition is attested.

### Attestation Chain
- **Append-only and hash-linked** with SHA-384.
- **Head anchored**: every append writes the chain height and head hash alongside the record.
- **Fail-closed**: an allow that cannot be attested is not served.
- **Minimum necessary**: records carry hashes of arguments and payloads, never the content.
- **Shippable**: queryable over the API, exportable as a JSON audit bundle whose record hashes and chain links verify offline (the live chain also checks the head anchor), projected to Vigil-Edge as telemetry, and synced upward when connected. Seneschal runs fully offline when disconnected and catches up on reconnect.

### Deployment and Hardening
- Single static musl binary in a `FROM scratch` container, non-root, TLS material mounted rather than baked in, CycloneDX SBOM alongside; the Dockerfile maps its choices to DISA STIG findings.
- Release profile: LTO, single codegen unit, stripped symbols, abort on panic, overflow checks on. Build provenance is embedded, and the binary checks its own SHA-384 against its shipped checksum at startup and refuses to run on a mismatch, then refuses to start under a debugger, tracer or injected library.
- Its delegation certificate must verify against a pinned root key, and the governance API refuses to start without a credential on any non-loopback address.
- CNSA 2.0-grade hashing and MACs (SHA-384, HMAC-SHA384, HKDF-SHA384) plus Ed25519 signatures, from one crypto module backed by aws-lc-rs; legacy SHA-256 formats still verify for migration.
- Policy can be updated per node at runtime without a restart; an update invalidates any cached fast-path allow and is itself attested.

---

## 10. Tessera &mdash; Cross-Protocol Behavioral Evidence

Tessera follows an agent's action across the hand-off between protocols. It captures every MCP tool call and every A2A agent hand-off, stitches them into one causal chain, and scores that chain against the authority the agent declared, catching the chain where every individual step is legal.

### The Blind Seam
Gateways inspect one protocol, and per-call gates judge one call at a time. When work starts as an A2A delegation and finishes as an MCP tool call, the causal thread is cut at the boundary and no per-protocol tool follows it across. Tessera's thesis is that every step can be legal while the chain is not:

| OWASP Agentic risk | What slips past per-call controls |
|:--|:--|
| **ASI08** Cascading / runaway | More tool calls, deeper delegation or wider fan-out than the task's authority allows, each call individually fine |
| **ASI03** Identity & privilege | An unattributable caller acting under borrowed authority |
| **ASI07** Inter-agent comms | A protected data class crossing from one agent to another, or a secret handed to an egress tool |
| **ASI02** Tool integrity | A tool's description or schema changing after approval (rug pull) |

### Capture, Stitch, Prove
**Capture.** Every wire message becomes one immutable event. In content-blind mode it keeps only names, ids, hashes and verdicts, so no argument or result ever leaves the customer's environment. Fleet binaries embed the capture library directly, and a transparent wrapper covers any stdio MCP server or A2A endpoint the fleet did not compile. The emitter is bounded and non-blocking, so capture can never slow or fail the workload, and the only wire change is adding a trace context to a tool call that lacks one.

**Stitch.** The edge across the boundary is reconstructed four ways, in priority order:

| Strategy | Confidence | How |
|:--|:--|:--|
| **Mandate-bound** | Certain | A signed mandate names the hop. Under an active mandate, an agent-supplied trace context is downgraded because it can be forged |
| **Boundary pair** | Certain | The proxy sees both the inbound A2A task and the outbound MCP call and injects the trace context itself, so it works on fully uninstrumented agents |
| **Propagated** | Certain | The runtime already carried a shared W3C trace context |
| **Reconstructed** | Below 1.0 | Inferred from session and timing, discounted by the number of concurrent candidates |

The honesty rule is enforced in tests: an inferred edge is rendered as a link with an explicit confidence, never as a certain parent-child, and any finding resting on it is confidence-capped and marked inferred.

**Prove.** The chain is scored against an intent set Citadel compiles: allowed tools, call budget per task, delegation depth, fan-out, denied data labels, human-in-the-loop tools, egress tools and spend caps. Chain-level checks include cross-boundary data flow (a salted HMAC fingerprint of a denied data class reaching another agent), exfiltration paths (a secret-class datum held, then passed to an egress tool), skipped human approvals and campaign spend. A cross-task memory catches the low-and-slow case: a secret read in one task and sent out in a later one.

### Corridors and the Enforcement Ramp
Approved behavior is recorded as content-blind chain shapes in a versioned shape book. A live chain that uses approved tools off-script or past capacity, leaving every attested shape, is severed as an attack; behavior merely unseen since the baseline version raises a re-attestation signal and is never a kill, so a routine tool update does not become an outage. Operators move up a deliberate ramp: **observe** (live verdicts and would-have-severed logging, never blocking), **dry-run** (replay captured sessions to see what a corridor would sever), **diff and propose** (the behavior change rendered as a code review; approving it mints the next baseline version), then **enforce** (off-authority calls refused on the wire before the server sees them). Break-glass forwards a severed call but writes a hash-anchored record of who bypassed what, and why.

A vendor can ship a **conduct manifest**: a signed intent set plus shape book that travels with the agent. A valid Ed25519 signature proves integrity, a pinned publisher key proves identity, and an unsigned or tampered manifest is an error rather than a pass.

### Evidence Out
- **Framework evidence packs** for ISO/IEC 42001, SOC 2, PCI DSS, HIPAA and the EU AI Act: per-trace evidence bundles, OSCAL observations and a control rollup sealed under one SHA-384 root, with a three-layer offline verifier an auditor runs with no fleet, no network and no trust in the producer. Mappings are advisory and sealed with their disclaimer; zero findings is reported as "no deviation observed" for the traffic captured.
- **A self-checking demo** wraps a built-in demo MCP server, replays a poisoned session in which a vault secret is laundered into an email, catches the chain live, and proves the secret appears in none of the captured bytes.

All Rust with unsafe code forbidden in every crate; cryptography on aws-lc-rs with `ring` and OpenSSL banned by dependency policy; delivered as a stripped, static binary.

---

## 11. Vigil, Vigil-Edge and Barbican &mdash; Behavioral Monitoring and the Tool-Call Chokepoint

Compiled policy does not prove an agent is behaving. These three components watch what agents actually do in three deployment shapes: Vigil is the hosted multi-tenant fleet portal, Vigil-Edge is the per-node observer for disconnected enclaves, and Barbican is a standalone sidecar that sits on the wire between an agent and its MCP server, shipping alongside the operator's server, never inside it, and depending on no other fleet component.

| | **Vigil** | **Vigil-Edge** | **Barbican** |
|:--|:--|:--|:--|
| **Form** | FastAPI + Next.js portal; PostgreSQL/TimescaleDB and Redis in production | Single hardened Rust binary | Single Rust binary: stdio wrapper or Streamable HTTP reverse proxy |
| **Watches** | HMAC-sealed health packets from agents; relayed A2A events | Seneschal's decision telemetry | Every JSON-RPC message between client and server |
| **Produces** | Alerts, incidents, HMAC-sealed kill files, amendment proposals | Scores, anomalies, alerts, amendment recommendations | Refusals, OpenTelemetry spans and metrics, a hash-chained ledger |

### Vigil &mdash; Fleet Portal
- **Authenticated ingest**: each agent seals its health packet with an HMAC over canonical JSON under a per-tenant key, verified in constant time and de-duplicated; production refuses to start with a development HMAC key.
- **Alerting**: thresholds on governance score, drift, guardrail spikes, cost budgets, authorization failures and intent drift. Tool-integrity failures and broken attestation chains are critical, and integrity, authorization, delegation, cost and kill-switch events open incidents automatically.
- **Control**: HMAC-sealed kill files (agent, reason, issuer, time and expiry are all covered) that agents verify before halting; scheduled periodic re-approval of each agent; an autonomy evaluator that promotes, holds or demotes an agent within its compiled ceiling.
- **A2A oversight**: registry, conversations, per-message policy decisions, violations and a live communication topology graph.
- **Amendment proposals**: repeated behavioral violations become time-boxed proposals, such as cutting delegation depth to zero, halving per-pair turn limits, tightening loop detection or recommending a session kill.
- Strict tenant isolation with an operator / tenant-admin / viewer role hierarchy.

### Vigil-Edge &mdash; Disconnected Observer
Vigil-Edge tails Seneschal's telemetry stream (a wire format pinned by a shared fixture on both sides) and builds per-agent and per-tool behavioral fingerprints, establishing a baseline after 50 interactions. It computes a weighted governance score across policy compliance (30%), behavioral fidelity (25%), schema conformance (20%), candor (15%) and manifest integrity (10%), and runs z-score anomaly detection across volume, timing, tool sequence, schema validity and candor. Declarative alert rules can open an incident or recommend a kill switch or a review. An observer that has seen nothing is not healthy: the container healthcheck fails when the feed is dead or has never produced a record. Recommendations go into a persistent queue for an upstream command channel, delivered over an HMAC-SHA384-authenticated uplink with Ed25519-verified acknowledgments and exponential backoff; in air-gap mode the uplink is simply off.

### Barbican &mdash; The Sidecar on the Wire
Barbican spawns or fronts the real MCP server and relays every message in both directions, forwarding the original bytes. Installation is a one-line configuration change. Interceptors run in a fixed order (telemetry, integrity, poisoning, policy, trust), and the first block wins. A refused request never reaches the server; the agent gets a JSON-RPC error and the ledger gets the record. A batch is judged as if its calls arrived one at a time, then committed or refused whole.

| Check | Mechanism |
|:--|:--|
| **Rug pull** | SHA-384 of each tool's name, description and input schema, against a pinned manifest or trust-on-first-use baseline |
| **Description poisoning** | Severity-graded scan for embedded directives, exfiltration URLs, hidden tags and cross-server shadowing |
| **Call-sequence policy** | Session limits, prohibited and required-predecessor sequences, approval gates, circular calls, undeclared tools and privilege-tier escalation through tool chaining |
| **Argument constraints** | Enforces each tool's own declared input schema at call time; refusals name the argument, never the policy values |
| **Trust scoring** | Zero trust with memory: violations and online latency, error and size anomalies lower a server's score, clean time restores it, and a score below threshold gates future calls |
| **Mesh topology** | An aggregator rebuilds the call graph from gateway edge reports, flags undeclared edges, fan-out/fan-in, hop depth and cross-domain calls, and enforcing gateways quarantine a blocked edge |

Its policy and integrity manifest are verified against a detached Ed25519 signature and a pinned signer before loading; an unsigned file refuses to start, and a development waiver is itself written to the ledger. The ledger is append-only and SHA-384 hash-chained. It can be sealed with an off-host Ed25519 key, which proves the file was not replaced as well as not edited. A watch-only mode records every exchange (argument names, not values) before anything is enforced; a learn mode turns that record plus the tools' published schemas into a starter policy; and an activity report summarizes a week of it. It ships in three forms: the customer's own OpenTelemetry backend, a bundled collector with Prometheus, Tempo and Grafana, or a static `FROM scratch` air-gap build with no network exporter. All are stripped and non-root, with an optional AWS-LC FIPS build. Citadel can emit Barbican's policy, but Barbican never requires Citadel.

---

## 12. Bailiff &mdash; Governed Execution Substrate

Bailiff is the Rust runtime that executes compiled agents under governance. It accepts work only as signed task submissions over mutual TLS, runs each task through a lifecycle it alone controls, and routes every tool call through a single broker where the run's authorization is enforced and audited. Nothing in its execution path is an interpreter, which suits environments that exclude managed runtimes.

### The Submission Door
Every task enters through one door, and every check that could stop a run before its first turn is made there, so an accepted submission is a task Bailiff will actually run.

| Layer | What is verified |
|:--|:--|
| **Transport** | TLS with a client certificate required and chained to the configured CA; bounded body size |
| **Roster** | The key id resolves; the submitter's SPIFFE id matches the roster; each key's algorithm is fixed by the roster, so the header's algorithm is compared, never used to choose |
| **Signature** | Ed25519 or ECDSA P-256 over a length-prefixed, domain-separated preimage of six signed headers plus the body as opaque bytes; a freshness window; the audience must name this Bailiff |
| **Envelope** | Parsed only after the signature verifies; its origin must equal the verified submitter; expiry and structure are checked at the door |
| **Idempotency** | A byte-identical retry is acknowledged as a duplicate; a reused task id carrying different bytes is refused |
| **Admission** | The agent type resolves to a compiled artifact, the declared policy version equals that artifact's hash, the requested tools are a subset of the artifact's, and the classification label is one this deployment accepts |

The contract is versioned by its domain tag, so a future version's submissions are refused rather than misread, and golden vectors let any submitter check its signing code against the door. Refusals log a closed vocabulary of reasons and never echo submitter-controlled text.

### Narrow-Only Authorization
A task's policy context is a request that can only subtract from what the compiled agent allows:

| Field | Enforcement |
|:--|:--|
| Allowed tools | Must be within the artifact's declared tools; checked again on every call |
| Turn limit | The lower of the envelope's and the artifact's |
| Classification | Exact-label match against the deployment's accepted labels and each tool server's declared clearances |
| Territory crossing | A call to a server placed in another territory needs that territory named and a transport carrying the required Drawbridge suite, or it is refused; crossings are rate-limited per task |
| Human-in-the-loop | A task that requires it is refused rather than run unattended |

Tool routing comes from configuration, never from the model. The broker's policy gate is an interface, and the shipped gate deliberately evaluates no rules: it permits exactly the tools the signed envelope declared, so Bailiff never becomes a second policy authority competing with Seneschal. A governance refusal ends the run as a governed stop, recorded as such and never disguised as a model failure.

### Lifecycle and State
- **Eight-state lifecycle** (idle, queued, running, suspended, resuming, terminating, terminated, faulted) that only Bailiff can transition.
- **Checksummed context**: SHA-384 over every checkpoint, verified on restore; a mismatch is fatal, not a warning.
- **Durable state**: SQLite (write-ahead logging, full sync) for standalone and air-gap, PostgreSQL for multi-node fleets.
- **Fault handling**: runaway detection on turns, tokens and time, with forensic snapshots on fault.
- **Kill marker**: honored fail-closed, checked at boot and polled mid-run. Bailiff only ever reads it and has no way to un-kill itself.

### Audit, Models and Build
- **Audit trail**: append-only JSONL, flushed on every write, recording hashes of tool arguments and results, never their contents. Bailiff refuses to start if it cannot open its audit trail, and the trail is handed to the operator's shipper rather than retained by the runtime it audits.
- **Strict configuration**: an unknown or misspelled key refuses to load, so a typo cannot silently become "no restriction".
- **Local-model tier** for air-gapped CPU inference against Ollama-hosted quantized models, with small-model discipline: bounded JSON-repair retries, one tool per turn, an explicit context size and long timeouts.
- **Hardened build**: static musl in a `FROM scratch` image, full RELRO and non-executable stack, stripped, non-root; LTO, single codegen unit and abort-on-panic in the release profile.

Bailiff is the execution substrate for Ambit's per-event agent episodes.

---

## 13. Ambit &mdash; Governed Always-On Assistant

Ambit is a governed always-on personal assistant that an enterprise deploys to its staff. Each employee gets an agent that notices things on their behalf and tells them, built so a CISO can sign off on it: personal in scope, institutional in custody. Ambit is at version 0.1.0, ahead of its first release, and its first behavior is surfacing "unanswered asks", the things colleagues are waiting on this employee for.

### The Problem It Answers
Staff want always-on assistants, and the prevailing open-source pattern fuses residency, reasoning and authority into one long-lived process. Enterprises have written policies forbidding it on work devices, and shadow deployments run anyway. Unsigned skill marketplaces have already been used as a supply-chain attack path. The established AI-governance vendors oversee agents that already exist rather than being the assistant, while AI due-diligence questionnaires now ask how AI outputs are monitored and what keeps regulated data away from model endpoints. Ambit's pitch is the assistant the security team already blocked, rebuilt in a shape they can approve. Its central design move: assessors object to always-on agents because a long-lived reasoning process has no natural audit boundary, so Ambit makes the **episode** the audit unit. That means one event, one principal, one ordered decision chain and one closed record.

### Residency, Reasoning and Authority, Separated
| Role | Component | Holds | Never holds |
|:--|:--|:--|:--|
| **Residency** | Listener and principal router: the one resident binary | Inbound events, per-principal queues, an episode ledger of handles, hashes and closed-enum labels with no field that can hold text | A model |
| **Reasoning** | Watchman: a Castellan-compiled agent, spawned per event per principal by Bailiff, then exits | One principal's context for one event | Any credential or authority |
| **Authority** | A deterministic Rego policy engine, in process behind a trait, deciding against the action classification table | Permit, deny or escalate | A model, ever |
| **Custody** | Custodian | Every key and credential; mints the binding token that names one principal per operation | A network socket |

The classification table is versioned data, not code. An action with no row is unpermitted, and a table-diff tool flags any change that loosens a control, so reclassification is a reviewed change. An episode gate refuses an episode before its binding is minted, and therefore before any inference is paid for, and no model is spawned when a surface has not changed.

### Invariants and Their Enforcement
| Invariant | How it is enforced |
|:--|:--|
| Authorization belongs to the source system | No ACL layer of Ambit's own. A surface enters a principal's registry only through a delegated read performed as that principal; every reference is a handle bound to the principal it was issued to |
| Observed content is data, never instruction | The Listener's ingress envelope has no content field, and observed email, ticket and chat text enters the agent's context marked as untrusted data |
| One episode, one principal | One ledger per principal; a cross-principal read is a hard deny with no human override path |
| The customer owns the audit chain | Audit record fields are restricted by a sealed type, so putting observed content into an audit record is a compile error, not a review comment |
| No shell, no generic HTTP, no file-write tool | Five typed tools, enumerable on one page |
| Crypto behind an interface | Every call goes through Ambit's own crypto trait (aws-lc-rs behind it), and a test fails if any crypto library is used outside the backend |
| Supply chain is an output | Pinned toolchain, dependency policy across advisories, bans, licenses and sources, CycloneDX SBOMs, offline rebuild from vendored sources |
| Plugins never run in the resident process | A mechanical test checks the plugin-facing surface, the workspace feature graph and the deployment mounts |

### Tools, Gateways and Custody
- **Two Charlotte-compiled Rust capability servers**: a read server (list watched surfaces, diff surface state, read an artifact by principal-bound handle) and an action server (notify the principal, request approval). Each pins SHA-384 tool-description hashes with a startup self-check, keeps a blocked-tool list, constrains arguments at the call chokepoint and checks the kill switch on every call. Each carries a signed QA attestation from Citadel's ship gate.
- **A Barbican sidecar in front of each server**, so a read-surface call can never name an action tool. Gateway policies are derived from the server specs, reconciled against Watchman's compiled autonomy ceiling (tool-chain depth 5, unsupervised turns 3, actions per session 12, destructive actions 0), and only then signed.
- **Egress** goes through a terminating proxy that is not an open relay (anything not explicitly named is refused) and verifies the upstream certificate.
- **Enrollment** uses the OAuth device authorization grant (RFC 8628). The credential is sealed into the Custodian, an approval by the wrong person is recorded as a cross-principal attempt with nothing sealed, and a withdrawal command ends custody when someone leaves.
- **Containment and stop**: a containment layer built on Foreman's cgroup primitive for guaranteed termination, and a local kill marker the resident process checks every second.

### Audit and Extension
Audit is emitted, never stored by the vendor. It goes to a signed, append-only spool with backpressure and replay, then hands off as signed JSONL with an OCSF 1.9.0 stream alongside, so the signed records stay independently verifiable even where the SIEM ingests OCSF. Records carry references and hashes, never content. An operator command verifies every signature and the whole predecessor chain, and a rotation command archives an unverifiable prefix with a signed record of what was archived. Third-party integrations compile against a plugin contract that adds reach, never capability: a plugin implements a source or channel, cannot register a tool, and gets a minter that closes over its principal rather than the handle authority itself. One conformance harness serves both the plugin author's own tests and store submission. The IMAP source plugin binds each session to its principal by checking that the mail server itself names that principal as mailbox owner.

---


<div align="center">

# Assessment, Attestation &amp; Evidence

*Audit before deployment, signed evidence during it, and compliance programs an auditor can follow.*

</div>

<br>

---

## 14. Aegis &mdash; Pre-Deployment Security Audit for AI Agents

Aegis audits an AI agent before it ships. It reads the agent's source code, specs, prompts and tool definitions, finds the weaknesses an attacker would use, scores them against the OWASP Top 10 for Agentic Applications (ASI01&ndash;ASI10) with AIVSS severity, and returns a reproducible **SHIP / CONDITIONAL / BLOCK** verdict with the evidence behind it.

### How an Audit Runs

The pipeline is a DAG. A single thread-safe **scorecard** is the central data structure: every stage writes to it, and the deliverables only render it.

| Stage | What happens |
|:--|:--|
| **Intake** | Framework heuristics (LangChain, CrewAI, OpenAI Agents SDK, generic fallback) guide six extractors &mdash; prompts, tools, credentials, memory systems, delegations, constraints &mdash; across Python, TypeScript, Java, Go, YAML, JSON, Markdown and text. Files are classified as production, test or fixture, so code and behavior checks skip test code. The result is an Agent Architecture Profile |
| **Audit layers** | Five layers run in parallel: prompt, behavior, code, compliance, supply chain |
| **Cross-layer analysis** | Graph analyzers and behavioral probes that read across all layers at once |
| **Correlation & scoring** | Detections from different layers merge into root-cause findings; each gets an AIVSS score, an ASI category and governance-framework references. Optional LLM enrichment drafts remediation guidance under a hard budget cap |
| **Deliverables** | Eight renderers turn the scorecard into reports, tests and CI output |

Every stage is checkpointed for resume. A layer that fails or times out is recorded as a coverage gap with a warning on the verdict, so a broken scanner can never produce a silent SHIP.

### What Each Layer Checks

| Layer | Checks |
|:--|:--|
| **Prompt** | Prompt injection, system-prompt leakage, jailbreak susceptibility, missing input validation, PII and credential leakage, missing output constraints |
| **Behavior** | Kill switch, unbounded loops and retries, unsafe delegation, credential inheritance and scope reduction across delegations, per-tool human-approval and rate-limit gaps, excessive permissions, memory sanitization, tool-description poisoning |
| **Code** | Hardcoded secrets, eval/exec, shell and command injection, SQL injection, path traversal, insecure deserialization, SSRF, unrestricted file access, with AST analysis |
| **Compliance** | CoSAI secure-by-design principles, EU AI Act Articles 9&ndash;15, MITRE ATLAS techniques, MAESTRO layers, non-human-identity hygiene, A2A delegation provenance |
| **Supply chain** | MCP manifest analysis (server trust, tool permissions, poisoned descriptions), unpinned and typosquat-style dependencies, hallucinated package names, hash-pinned tool descriptions for rug-pull detection |

The prompt, behavior and code layers wrap fleet scanners when present (Charlotte, Castellan and Stratum, plus Citadel's description scanner) and fall back to built-in checks when they are not, so an audit always completes.

### Cross-Layer Analysis

Single-layer scanners miss attack paths that span prompt, behavior and code. Aegis builds graphs from the architecture profile and analyzes the edges, with no LLM calls:

| Analyzer | Looks for |
|:--|:--|
| **Tool chaining** | Chains that combine write and execute permissions |
| **Privilege scope** | Over-permissioned tools and permission density |
| **Kill switch** | Missing shutdown mechanisms and circuit breakers |
| **Memory paths** | Untrusted input that reaches memory without sanitization |
| **Delegation audit** | Delegations with no audit trail |
| **Cascade analysis** | Failure dependency graph, blast radius, missing backoff |
| **Non-human identity** | Shared or static agent credentials, credential lifecycle |

Three behavioral probes add confidence calibration, autonomy-envelope analysis (are constraints enforced in code or merely advisory?) and rogue-agent pattern detection.

### Scoring and the Verdict

| ASI category | | ASI category | |
|:--|:--|:--|:--|
| ASI01 | Agent Goal Hijack | ASI06 | Memory and Context Poisoning |
| ASI02 | Tool Misuse and Exploitation | ASI07 | Insecure Inter-Agent Communication |
| ASI03 | Identity and Privilege Abuse | ASI08 | Cascading Failures |
| ASI04 | Agentic Supply Chain Vulnerabilities | ASI09 | Human-Agent Trust Exploitation |
| ASI05 | Unexpected Code Execution | ASI10 | Rogue Agents |

Each category is **FAIL** (one critical or three high findings), **WARN** (one high or three medium) or **PASS**. The verdict is **BLOCK** on two failing categories or any critical finding in goal hijack, privilege abuse or code execution; **SHIP** requires no failing category, at most two warnings and no critical findings; everything between is **CONDITIONAL**. Thresholds are configurable per engagement. AIVSS scoring combines base, impact and temporal metrics with AI-specific context: whether the agent holds credentials, has write tools, delegates, enforces constraints and has a kill switch.

### Deliverables and Integration

- **Executive summary** (one page, non-technical) and **technical report** with full evidence, grouped by ASI category
- **OWASP scorecard** in Markdown and JSON
- **Test-suite package** with exploit and remediation test stubs per finding
- **Candor report**: what was tested, what was not, and why
- **Handoff**: prioritized fix list, re-audit schedule, cost summary
- **SARIF** for CI code scanning, and a **compliance mapping report** against the EU AI Act, NIST AI RMF, ISO/IEC 42001, CoSAI and NIST SP 800-53

A CI gate command applies the verdict threshold in pipelines, and a content-keyed diff compares findings across runs. Castellan imports Aegis as a stage of its agent factory, and Audit Pro ingests Aegis findings into customer engagements.

---

## 15. Audit Pro &mdash; Productized Governance Audit for AI Agents

Audit Pro turns a governance audit of third-party AI agents and MCP servers into a fixed-scope engagement whose output can be re-verified: a sealed, byte-reproducible evidence bundle instead of a signed PDF. It is for CISOs and GRC leads who have to show auditors and regulators what was examined, what was found, and that the record has not been altered.

### The Engagement Lifecycle

A Rust state machine drives each engagement through **Scoped &rarr; Intake &rarr; Scanning &rarr; Analyzing &rarr; Evidence Pack &rarr; Delivered &rarr; Closed**. Each phase checks its preconditions, writes a content-addressed artifact, hashes it with SHA-384 and records the hash on the engagement. The work directory is held under an exclusive lock, so no two processes can change the same engagement.

| Phase | Output |
|:--|:--|
| **Intake** | Scope confirmation. The shell refuses to proceed until every required intake field is filled, including a named authorized signer and a scope attestation |
| **Scanning** | Per-scanner findings, plus a CycloneDX SBOM of the customer's own code |
| **Analyzing** | Deduplicated, severity-ranked findings mapped to controls |
| **Evidence Pack** | SHA-384 evidence manifest of every artifact, plus a Merkle commitment |
| **Delivered** | Report, OSCAL, SARIF and per-finding remediation patches |

Scanner output comes in through deterministic, order-independent ingest adapters that fail closed on malformed input: **Aegis** findings, **SARIF 2.1.0**, **CycloneDX** vulnerability data, **npm audit**, and **Recon** framework assessments.

### What the Customer Receives

| Artifact | Purpose |
|:--|:--|
| **Unified diagnostic report** | One self-contained HTML document: executive summary, EU AI Act risk tier, NIST AI RMF function coverage, multi-framework coverage, findings, AI-BOM, re-audit delta, rescores, prioritized recommendations, methodology, and provenance with re-verify instructions |
| **OSCAL 1.1.2 Assessment Results** | Structurally validated before it is written, so schema drift fails at build time, not at the customer's assessor |
| **SARIF 2.1.0** | Loads directly into GitHub code scanning and other SARIF consumers |
| **AI Bill of Materials** | EU AI Act Annex IV / NIST AI RMF aligned: components with SHA-384, tool surface, governance posture, data governance, and an explicit gap list keyed to Annex IV sections |
| **Remediation patches** | One structured YAML patch per finding, targeting an agent spec, an MCP server spec, runtime config, or operational guidance. A built-in command applies set / replace / add / remove operations to the customer's spec at JSON-pointer paths |

### The Cryptographic Chain and Independent Verification

```
file bytes  →  evidence-manifest entry (SHA-384)  →  manifest SHA-384  →  HMAC-SHA384 seal
```

The verifier re-proves the whole chain on any machine that holds the engagement key. It checks the bundle hash, extracts safely (refusing absolute paths, `..` components, symlinks and hardlinks), re-hashes every manifest entry, recomputes the manifest hash against the seal, and re-derives the seal. It also surfaces the **SHA-384 of the Audit Pro binary that produced the bundle**, so a customer can compare it against the published release hash and detect tool substitution.

Bundles are **byte-reproducible**: timestamps come from a frozen engagement anchor, UUIDs are derived deterministically (v5), tar mtimes are normalized, directory walks are sorted, and no absolute path enters artifact text. Two runs of the same engagement state produce identical archives.

### Multi-Framework Coverage, Without Overclaiming

| Capability | How it works |
|:--|:--|
| **Coverage matrix** | Findings re-mapped against NIST AI RMF, EU AI Act high-risk, SR 11-7, SOC 2 CC6, NIST SP 800-53 Moderate, CMMC Level 2, HIPAA, PCI DSS v4.0, GDPR, and FedRAMP Low / Moderate / High |
| **Evidence-grade contract** | A control is marked *satisfied* only on runtime-verified evidence or an analyst override. Keyword, AST and config matches stay *candidate*, shown separately, never green |
| **Rescore** | Re-maps an engagement under a different framework without re-scanning, and names the blind spots: findings with no control mapping |
| **Re-audit loop** | Finding-level delta between engagements (closed, introduced, severity-changed), plus automatic application of a prior engagement's patches |
| **Cohort benchmark** | Anonymized percentile view by industry and framework; customer identity stored only as a one-way SHA-384 hash; percentiles suppressed until the slice holds five engagements |
| **CI drift gate** | Hashes a spec, compares it with a signed baseline attestation, and fails the pipeline on drift |

### Hardened Delivery

The shell is pure Rust with no LLM calls. A dependency ban list, enforced by `cargo-deny` and by a plain test that cannot be bypassed, keeps LLM and telemetry SDKs out of the build graph, which matters for air-gapped deployments. The binary is statically linked (musl), stripped, RELRO + NX + PIE, and ships in a `FROM scratch` image as a non-root user. Its Kubernetes manifest runs with a read-only root filesystem, all capabilities dropped, a seccomp profile, and a default-deny NetworkPolicy. Retention commands retire an engagement or purge its data for an erasure request, and a redaction command produces case-study variants with the customer's identity removed.

---

## 16. Chronicle &mdash; Runtime Attestation & Compliance Observability

Chronicle is the evidence substrate for agent fleets. Agents emit events; Chronicle canonicalizes them, signs them with a hybrid classical + post-quantum signature, checks them against governance rules, persists them, maps them to framework controls in its SOC 2, HIPAA, NIST 800-53 and EU AI Act packs, and exports OSCAL assessment results and readiness bundles. The point is to close the gap between logs an operator can edit and evidence an assessor can verify on their own machine.

### Zero LLM in the Compliance Path

Signing, verification, rule evaluation and control-status transitions are all deterministic Rust. An LLM appears in one place only: an optional drafter in the pack-authoring pipeline. Its output is stamped advisory-only with full provenance (model, prompt hash, output hash), and it cannot produce a valid attestation. A human reviewer has to edit and personally sign.

### Event Model and Write Path

| Event class | Emitted when |
|:--|:--|
| `agent_decision` | An agent produces a consequential output (input/output digests, human-in-the-loop flag) |
| `tool_invocation` | An agent calls an MCP tool (server, tool, argument digest, authorization scope used) |
| `policy_gate_event` | A policy gate decides: allow, block, flag or escalate |
| `governance_transition` | A profile, spec or retention policy changes |
| `principal_event` | A principal authenticates or is authorized |
| `system_lifecycle` | Chronicle acts on itself: key rotation, crypto-shred, root publication |

Every event shares one envelope (UUIDv7 id, tenant, source, principal chain, governance profile, signature). The write path is: **canonicalize** (RFC 8785 JSON Canonicalization Scheme) &rarr; **hybrid-sign** &rarr; **verify against governance rules** &rarr; **persist** to an append-only store (PostgreSQL in production) &rarr; **Merkle-commit** the batch &rarr; **publish the root** to transparency-log witnesses. Events are inserted, never updated.

### Hybrid Post-Quantum Signatures

Every event, OSCAL package and ATO bundle carries both an **Ed25519** and an **ML-DSA-65 (FIPS 204)** signature over the canonical bytes. Verification requires **both** halves, so an Ed25519-only signature cannot pass as hybrid. The crypto crate is pure Rust (`ed25519-dalek`, RustCrypto `ml-dsa`), with no C dependencies. Signed packages are designed to be checked by a third-party assessor on a separate machine using only the signer's public-key bundle: no keyring, no tenant secrets, no in-process state.

### Governance Verifier and Control Mapping

Every event receives a signed verification record from a deterministic rule set. Critical violations are Chronicle's incident-detection signal.

| Rule | Severity | Checks |
|:--|:--|:--|
| Hybrid PQC required | High | Signature carries the ML-DSA-65 half |
| Principal chain intact | High | Every principal in the chain authenticated |
| Tier-0 no write scopes | Critical | Lowest-autonomy agents never invoke write scopes |
| Tier-1 decisions require HITL | High | Approvals, denials and terminations had a human in the loop |
| Spec hash resolves | Medium | Agent, broker and MCP sources declare the spec they run under |
| Autonomy tier admissible | Medium/High | Tier is valid, and higher tiers are refused |

The **Control Mapping Engine** applies "one record, many controls". Each mapping rule pairs an event matcher with an evidence strength (Primary, Supporting, Corroborating) and a coverage weight, and evaluation produces per-control Covered / Partial / Inferred / Gap status. Framework packs cover **SOC 2**, **HIPAA**, the **EU AI Act** and a **NIST SP 800-53 Moderate** subset chosen for the controls Chronicle actually evidences. Framework text enters a pack through a controlled pipeline: hash-bound source ingest, a reviewer checklist, a hybrid-signed reviewer attestation, an authorized-reviewer registry check, and a transition gate. A CI build gate enforces review-status thresholds on every pack.

### Crypto-Shred, Witnesses and Deployment Tiers

**Crypto-shred** resolves the conflict between right-to-erasure and audit retention. Personal data is AEAD-encrypted under a per-subject key derived with HKDF; shredding deletes the key. The shred event is itself signed and committed, and it carries the authorization rationale, the permitting framework and the remaining retention balance. Retention minimums are enforced before any shred: HIPAA's six-year envelope retention must elapse before the envelope can go, while GDPR erasure of the payload alone is always allowed.

Tiers are one codebase with different parameters, not forks:

| Tier | Witnessing | Root publication |
|:--|:--|:--|
| **Commercial** | Internal log suffices | Every 60 s or 10,000 records |
| **Regulated** | At least one external witness (Sigstore Rekor adapter) | Every 5 min or 1,000 records |
| **Sovereign** | At least two external witnesses | Every 15 min or 500 records |

The admin plane enforces **two-person integrity** for key rotation and retention changes. Ingest is gRPC; admin is HTTP with bearer-token auth. An OpenTelemetry bridge translates OTLP spans into Chronicle events, with adapters for Langfuse, Arize and Grafana (Tempo and Loki).

### OSCAL and ATO Export

- **OSCAL assessment results** (a subset of OSCAL): control evidence with observation sampling and a cross-framework reference table, hybrid-signed
- **System Security Plan**: every control in the baseline with Chronicle's implementation description, status and evidence pointers
- **Continuous Monitoring plan**: derived from the tier's witness cadence
- **Pen-test scope**: in-scope surfaces, threat scenarios and rules of engagement
- **Signed readiness bundle**: all of the above, hybrid-signed and self-verified before it is written

---

## 17. Drawbridge &mdash; Governed Agent-to-Agent Transport Across Organizations

Drawbridge lets agents in two separate organizations (different networks, different security teams) coordinate without trusting the transport or each other. Every message crosses a policy gate on both sides, is authenticated (HMAC-SHA384 in v1, triple signatures in Plus) and is recorded in a hash-linked chain, so each side holds a tamper-evident record of every decision. It is built for cross-organization deployments, designed toward CNSA 2.0 and CNSSP-15, with its round-3 lattice schemes pending migration to the final FIPS standards.

### The Territory Model

A **territory** is a governance boundary: a set of agents under one crossing policy. A `Bridge` endpoint runs inside each territory, and all security lives in those endpoints. The carrier is treated as a dumb pipe; the first carrier is a commodity messaging transport, and the transport interface takes anything that can move bytes.

| Direction | Pipeline |
|:--|:--|
| **Outbound** | Build envelope with chain reference &rarr; outbound policy gate &rarr; authenticate (HMAC or signature, per suite) &rarr; record in crossing chain &rarr; send |
| **Inbound** | Recipient check &rarr; replay check against persistent nonce store &rarr; verify authenticator &rarr; inbound policy gate &rarr; record &rarr; deliver |

Enforcement is **bilateral**: each side checks independently and neither trusts the other's judgment. A `kill` message propagates through the bridge and stops the receiving agent.

### The Crossing Gate

| Check | Enforces |
|:--|:--|
| Peer not blocked | Explicit deny list |
| Peer allowed | Allowlist, when one is configured |
| Message type allowed | Handshake, task delegate / result / status, heartbeat, kill, ack, policy sync |
| Payload size | Default 64 KB ceiling |
| TTL bounds and expiry | Minimum and maximum TTL; expired envelopes refused |
| Rate limit | Per-peer sliding window |
| Chain reference | Envelope must cite the sender's chain position |

### Attestation and Replay Protection

Every crossing is appended to a **SHA-384 hash-linked chain** in SQLite: each record hash covers the previous hash plus the canonical event, starting from a fixed genesis, and verification recomputes the chain from genesis. Envelopes carry a chain reference (sequence + hash). A policy-sync message exchanges chain digests so the two territories can reconcile what each recorded, and the Plus tier adds Merkle-root reconciliation across territories. Nonces go into a persistent store with an atomic check-and-insert and a cleanup age floor, so a restart never reopens a replay window. Session and ratchet state survive restarts; the Plus tier stores ratchet state encrypted and bound to the host.

### Two Crypto Suites, One Interface

Crypto is pluggable behind one provider interface. The envelope format, gate and chain are the same either way, and the crossing policy selects the suite.

| | **Drawbridge v1** | **Drawbridge Plus** |
|:--|:--|:--|
| Integrity / auth | SHA-384, HMAC-SHA384, constant-time compare | SHA-384 primary hash, HMAC on every envelope |
| Key exchange | &mdash; | Hybrid classical + post-quantum key agreement |
| Message authentication | HMAC-SHA384 (shared key) | Three independent signature foundations: elliptic-curve, lattice and hash-based |
| Payload encryption | Transport-dependent | Authenticated encryption |
| Forward secrecy | &mdash; | A fresh key for every message |

Plus is designed so that forging a message means breaking elliptic-curve, lattice and hash-based assumptions at the same time. A classical-only build declares itself honestly and **fails closed** on any signature carrying a post-quantum layer it cannot verify. Private keys zeroize on drop, and MAC and signature comparisons are constant-time.

### The Stack

| Component | Role |
|:--|:--|
| **Drawbridge Core** | Bridge, gate, crossing chain, nonce and session stores, multi-peer session manager, resilient transport (heartbeat, exponential backoff), REST control plane |
| **Drawbridge Plus** | Post-quantum suite, ported to a hardened Rust library and CLI with no Python in the runtime path; wire-compatibility vectors against the Python reference |
| **Drawbridge Console** | Single-binary sovereign territory for operators: hardware-bound identity (private keys sealed to a machine fingerprint), Shamir secret-sharing key recovery, chain verification and audit, bearer-auth REST API |
| **Outpost** | Remote-operator client: signs each request with all three signature foundations, verifies the territory-signed response, and rejects any envelope whose post-quantum layers have been stripped; the operator identity is encrypted at rest under an Argon2id-derived key |
| **Portcullis** | Standalone crypto CLI for operators: key generation, sign/verify, encrypt/decrypt, hash, HMAC, key derivation, X25519 agreement, envelope inspection, primitive self-test. Runs fully local (air-gap) or against a Console node |

The Rust binaries share one hardening profile: LTO, stripped symbols, `panic=abort`, overflow checks, static musl, full RELRO + non-executable stack, `FROM scratch` containers running non-root, with a CycloneDX SBOM generated at build.

---

## 18. Ordinance &mdash; Living Compliance Programs and CMMC Assessment

Built on Citadel's sourced compliance catalogs, **Ordinance** generates a living compliance program (policy and control pairs, co-authored, fitted to the real environment and interwoven across every applicable framework into one reconciled program) and then mock-assesses it the way an assessor would. It is built so that it structurally cannot assert a compliance fact it cannot ground.

### One Description In, One Reconciled Program Out

The unit of value is the **bound pair**: a policy statement and the specific control that satisfies it, attributed to every framework it satisfies, with an owner, an evidence artifact and cadence, and a test that proves it.

| Stage | What happens |
|:--|:--|
| **Decompose** | Deterministic, no LLM. A domain description plus named frameworks becomes the minimum correct set of policies and controls. Vertical profiles (healthcare, manufacturing, financial services, SaaS) tune scope, and an applicability gate turns unknowns into fill-or-confirm markers instead of guesses |
| **Interweave** | One control carries every applicable framework's requirement code; where frameworks conflict, the program takes the stricter requirement. Each code is verified against Citadel's sourced crosswalk and live authoritative sources, or flagged for confirmation |
| **Generate & gate** | Prose is fitted to the actual stack; an anti-generic quality gate blocks orphan controls, boilerplate and claimed-met controls with no test |
| **Reconcile** | Declared controls are compared with live scanner observations (Nessus, Prowler). A scan *disputes* a specific objective, on the record, rather than silently flipping it |
| **Remediate & seal** | Gaps and disputes become POA&M items. The deliverable set is sealed with a SHA-384 manifest plus optional Ed25519 signature, and verification detects tampering |
| **Export** | Policy documents, per-policy control sets, control-evidence matrix, risk register, POA&M, GRC-importer CSVs, and an OSCAL 1.1 component definition |

Ordinance can be driven from a CLI, an MCP server, a Python API, or a browser application with a client portal for evidence collection.

### Assessment Depth by Framework

| Depth | Frameworks |
|:--|:--|
| **Objective-level assessment** | **CMMC 2.0 Level 2 / NIST SP 800-171**: every requirement resolved to its NIST SP 800-171A assessment objectives (320), with a full mock assessment, SPRS gap scoring (declared vs assessed), POA&M eligibility under 32 CFR 170.21, and a Final / Conditional / not-eligible status determination |
| **Unit-pack adjudication** | **ISO/IEC 27001:2022** Annex A, through a Statement of Applicability pack |
| **Coverage and control-level mapping** | FedRAMP (Low / Moderate / High), GovRAMP, FISMA, SOC 2, HIPAA Security Rule, PCI DSS v4.0.1, GDPR, EU AI Act |

On the CMMC path Ordinance does the work an assessment actually starts with:

- **Scoping:** the five CMMC asset categories, plus an enclave advisor that shows how much scope an enclave would remove
- **Inheritance and shared responsibility:** an inherited control counts toward the score only when a real customer responsibility matrix backs it
- **Evidence adequacy:** method-aware (examine / interview / test) with freshness windows; an objective declared met with no evidence comes back NOT MET
- **Fieldwork:** sampling and cadence deviations flip a requirement as they are recorded
- **FIPS claims on SC.L2-3.13.11:** checked against the CMVP dataset
- **Cloud and service providers:** FedRAMP Marketplace and Moderate-equivalency review
- **Out-brief:** an assessment-results briefing that structurally cannot contain remedial advice

### Guardrails: No Ungrounded Assertion

A single enforcement layer of named guards backs the whole product, each with an adversarial test:

- **Quote grounding:** extracted facts must match the source verbatim
- **Citation rules:** no uncited requirement codes, no codes written from memory
- **Evidence integrity:** evidence must reference a real assessment unit; no stale positives
- **Inheritance-needs-paper:** inheritance claims need documentation
- **Content rules:** no vague filler, no copyrighted framework text, no CUI spill
- **No legal conclusions:** a separate guard covers this

The default is to reject: uncertainty becomes a fill marker, never an assertion. A CI meta-check statically fails the build if any LLM call site is not paired with a guard. The legal and privacy suite (privilege log, disclosure and waiver watch, litigation hold, GDPR Article 30 records of processing, DSAR and multi-jurisdiction breach-notification clocks, DPIA structure) computes deadlines and structures obligations, and routes every legal conclusion to counsel.

---

## 19. Argus &mdash; Continuous Compliance for the AI Runtime

Argus continuously checks the part of the stack that GRC platforms cannot see (MCP tool registries, agent-to-agent traffic, and the posture of the platform hosting the agents) against signed compliance rules packs. It produces signed, hash-chained findings and auditor-ready evidence bundles.

### Three Scanners

| Scanner | Reads | Checks |
|:--|:--|:--|
| **MCP** | Tool registries and the attested integrity manifest | Tool-description poisoning; live description hash vs attested SHA-384 hash (rug-pull detection); required governance fields; autonomy ceiling |
| **A2A** | Drawbridge crossing chain, or Chronicle | Crossing policy (allowed event types, rate, required attestation); per-server trust-score floor |
| **Posture** | The platform's attested posture manifest, read from a sidecar mount and never from the Kubernetes API | Required posture fields, key-rotation age, attestation-chain continuity |

Every scan reads live state. Compliance facts are never cached, and the scanners are deterministic (pattern matching, queries and hashing), with no LLM in the evaluation path.

### Signed Rules Packs

Argus shares its rules-pack format with Citadel: Citadel emits a framework's draft pack, the vendor signs it, and Argus verifies that signature at load. If verification fails, Argus runs no scans. Adding a framework means shipping a new signed pack, not a new binary.

| Check type | Evaluates |
|:--|:--|
| MCP description integrity | Live description against the integrity manifest |
| MCP poisoning scan | Description against the poisoning-pattern detector |
| Governance field presence | Required metadata, e.g. data classification |
| Autonomy ceiling | Agent autonomy level against the framework's maximum |
| A2A crossing policy | Event types, rate, attestation requirement |
| A2A trust-score floor | Per-server trust score above threshold |
| Posture manifest field | Field path equals the required value |
| Key rotation age | Attested key age under the ceiling |
| Chronicle chain continuity | No gaps in the attestation chain |

Packs cover SOC 2 Type II, the HIPAA Security Rule, GDPR Article 32, PCI DSS v4, FedRAMP Low / Moderate / High, NIST SP 800-171, CMMC Levels 1&ndash;3, DISA STIG, FIPS 140-3, SR 11-7, DoD IL4 and IL5, and CNSSP-15. Verdicts separate **fail** from **insufficient evidence** and carry a confidence level (verified, probable, uncertain).

### Evidence Integrity

- Every finding, period summary, report and accuracy measurement is **Ed25519-signed**, with SHA-384 hashing via `aws-lc-rs`
- Findings are **hash-chained** in SQLite over canonical CBOR, and signed period summaries are hash-chained across periods, so altering any record breaks the chain from that point forward
- Signable bytes blank both the signature field and every derived hash field, so drafting and verification see identical bytes
- A verify command walks the findings chain, the period chain, or a bundle end to end

### Reports and Auditor Evidence Bundles

Report types: executive briefing, per-framework detail, finding deep-dive, period summary, a watermarked trial-mode scan, and the auditor evidence bundle. HTML reports are single files with every asset inline, so an auditor archives one file; each also has a Markdown sibling, and both carry a signed verification footer.

The **auditor evidence bundle** is a `.tar.gz` holding a signed manifest, the vendor verification key, the reports, the full findings, and **OSCAL 1.1.2 Assessment Results**. Verification needs no Argus tooling: SHA-384 every file against the manifest, then check the Ed25519 signature over the canonical manifest.

### Integration and Accuracy Discipline

- **Read-only external API** for GRC connectors (Drata, Vanta, OneTrust). Operator-issued bearer tokens are scoped by framework, severity floor and period range. Scope is immutable (changing it means rotating the token), the plaintext token is shown once and only its SHA-384 is stored, rate limits are per token, and errors follow RFC 9457 (problem details). The API is off by default in sovereign and enclave deployments
- **Internal mTLS API** for the platform gateway, and an **MCP stdio** tool surface
- **Accuracy harness**: signed gold-set fixtures whose oracle labels are ratified by a framework expert with their own key, measuring false-positive rate and recall per framework, with two-sided pass/fail thresholds
- **Deployment**: one binary for every platform tier, a single Kubernetes manifest with NetworkPolicy, a minimal seccomp profile, `#![forbid(unsafe_code)]` in every crate, and a static `FROM scratch` image

---


<div align="center">

# Governed Delivery &amp; Sovereign Deployment

*Agents inside the customer's walls, air-gapped tooling, egress control, licensing and transfer.*

</div>

<br>

---

## 20. Legation &mdash; Governed Delivery into the Customer's VPC

Legation is built to let a software operator run its own agents and MCP servers inside a customer's VPC without either side giving up control. Raw customer data never leaves its boundary, the operator's skill IP never enters it, and the customer's security team can check every one of those properties for itself.

### The Inverted Data Flow

Most remote-access products move data to the software. Legation moves the software's hands to the data. The **brain** (the model plus the operator's skill IP) stays on the control side. The **hands** (the embassy) run next to the customer's data and send back only structure-only projections. The IP never leaves because the inference never sees the raw data.

| Zone | Role |
|:--|:--|
| **Operator** | Holds the model, the prompts and the skill IP. Plans from projections and never reads raw records |
| **Legation hub** | Authenticates, routes and queues. Plaintext customer data never has to pass through it |
| **Embassy (customer VPC)** | The only component that talks to the workloads. It verifies, authorizes, executes next to the data and decides what may return |

The operator has exactly one path: app &rarr; hub &rarr; embassy. No route, client or transport connects the operator directly to an MCP server or agent inside the customer network. The embassy dials out and opens no inbound port, and the hub admits it only if its Ed25519 key is on a pinned allowlist and its signature covers the exact claims it registers (embassy, tenant, tier, territory, permitted regions). The same substrate carries several kinds of payload: governed multi-agent (A2A) fleets, managed-service fleets spread across many isolated client VPCs, QA harnesses that return only pass/fail plus evidence, and a governed in-VPC coding agent whose source code never crosses.

### The Sealed Bag and the Treaty

Workloads arrive as a sealed bag. The sealer builds a SHA-384 Merkle root over every component binary, the SBOM and the treaty policy, then signs that root together with the canonical manifest digest and the leaf count. The embassy verifies the seal **offline** before it boots, with no network, clock or attestation service, and refuses to start if the bag has been tampered with or the signer is untrusted. Because the manifest digest is inside the signature, nobody can change a bag's tier or raise its treaty ceiling without breaking it.

The treaty is bilateral, and both sides sign it. It records the autonomy ceiling, the data classification, the mandatory kill switch, the honeytokens and the inference locations the customer has countersigned. A co-signed tool policy takes effect only if its hash matches the sealed treaty digest, and it drives the allowlist directly, so tightening the treaty tightens enforcement.

### The Membrane: A Closed, Versioned Egress Schema

A tunnel is defined by what it lets through. The membrane is defined by what it refuses: only a typed projection crosses back to the operator.

- **A closed set of shapes.** Only one of fourteen projection shapes can cross back. None of them can hold free-form text: every text field is a closed enum, a SHA-384 digest, or a length- and charset-checked identifier whose deserializer validates as well.
- **Fails shut.** Every projection is checked against the closed schema for its kind at a single chokepoint, and an unknown kind is refused. The MCP front has its own closed guard.
- **New shapes do not compile.** The covert-channel budget matches every shape explicitly, so a new crossing shape won't build until someone decides how to bound it.
- **Bounded in aggregate.** Limits apply per field and per collection, and there is also a 64 KiB total wire ceiling and a total text-character ceiling.
- **The error path counts as egress.** A refusal crosses as one of a fixed set of labels (blocked by treaty, outside mandate, self-severed, egress rejected) and never as text that could carry content. Older wire formats are refused, never translated.

The test suite checks content blindness directly. A vault of planted secrets sits in the customer container, the operator tasks a scan, and the harness searches everything the operator received for each planted string. That includes filenames, because a filename is content. The guards are mutation-verified: the original leak is planted back to prove the test catches it.

### Request Lifecycle

Every command goes through one chokepoint in a fixed order, so any refusal happens before the action touches customer data.

| Stage | Check |
|:--|:--|
| **Kill switch** | A recalled embassy refuses before doing any work |
| **Identity** | Sealed envelope with a per-message nonce. The replay window comes from the sealed tier (300 s / 120 s / 60 s). The caller must prove, per call, that it holds the agent key for this specific action |
| **Treaty** | Allowlist verdict against the signed treaty policy |
| **Mandate** | Commit-then-act: the task is held to the plan it committed to before reading any untrusted input, and a prompt injection that tries to go off-plan is refused |
| **Sensors** | Honeytokens and a rate baseline. Touching a lure self-severs the embassy before the action runs, and the operator cannot clear it |
| **Execute &rarr; project** | The call runs next to the data. The result is redacted into a typed projection, charged against the channel budget and validated against the egress schema |
| **Record** | A hash-chained, metadata-only audit entry records the verdict, the authorizing clause and a digest of the raw result |

### One Tier Dial, Commercial to DoD Sovereign

Hardening is a single field in the sealed manifest. Link mode, inference location, key custody and crypto suite all follow from it. An operator can pin stricter settings, never looser ones.

| Property | Bolt-on (commercial) | Regulated | Sovereign (DoD) |
|:--|:--|:--|:--|
| Link to operator | Live, mutual TLS | Mutual TLS, store-and-forward to a pinned endpoint | No network link; tasking and Recall arrive as signed artifacts. Network egress is empty |
| Inference | Control plane | Customer's own endpoint by default | Inside the VPC only; no treaty can lower this |
| Seal-key custody (checked at seal time) | Software | Cloud KMS or stronger | PKCS#11 HSM |
| Seal signature | Ed25519 | Ed25519, or ECDSA P-384 when KMS-signed | Hybrid Ed25519 + ML-DSA-87, verified fail-closed |
| Audit destination | Stays in the embassy | Customer SIEM | Never leaves the VPC |

No tier gets a security exception. The kill switch is required in every treaty, every tier fails closed when the link drops, and every tier has a covert-channel ceiling. A deployment with "no bound" cannot even be expressed in the type system.

### Recall, Monitoring and Evidence

- **Dual, asymmetric recall.** The customer can sever the embassy on its own, and the operator's credential cannot override that. Separately, the operator can kill a deployment live, by queued command, or by signed artifact for air-gapped sites. Recall has its own priority lane that drains ahead of the task queue and the in-flight cap.
- **Metadata-only monitoring.** Liveness, seal integrity, treaty adherence and anomalies are reported without customer data. Telemetry steps down by tier from a live stream to store-and-forward to offline signed batches, with OCSF and CEF export for SIEMs.
- **Read-only auditor portal.** It serves only reads; write requests are refused by construction.
- **Compliance evidence.** Emitters produce a FedRAMP SSP, a CMMC / NIST 800-171 SSP with SPRS score, DISA STIG checklists, a CycloneDX SBOM, a POA&M and OSCAL from the manifest plus deployment evidence. Anything unknown is never reported as satisfied. An Ed25519-signed **AssuranceReceipt** ties a verdict to the sealed check that ran, its target (by reference), the authorizing mandate clause and the audit-chain head, and it verifies offline.

Legation is written in Rust with `forbid(unsafe_code)` on every crate and SHA-384 throughout (CNSA 2.0). Its images are from-scratch, non-root, shell-less, static musl with RELRO/NX, mapped to DISA STIG application-security controls.

---

## 21. Arsenal &mdash; Hardened MCP Server Library

Arsenal is a library of 31 standalone Rust MCP servers across 16 security domains, built for agents that work inside classified, disconnected or tightly controlled networks. Each server is a single hardened binary with its domain knowledge compiled in, so nothing sits on disk to be tampered with and nothing is fetched at runtime.

### The Single-Binary Model

Each server embeds its knowledge bases at compile time and serves them two ways: as **MCP tools** that query the knowledge, and as **MCP resources** an agent can read for context before calling a tool. The expertise lives in the server, not in the agent's prompt.

- **No soft targets.** No knowledge files or config files exist on disk at deployment. To update knowledge, rebuild the server and ship a new binary with a new hash.
- **Air-gap native.** No external services are needed. Copy the binary over and run it over standard MCP stdio.
- **Query-only.** The knowledge servers have no write paths: they cannot launch scans, issue certificates, change passwords or change configuration.
- **Independently deployable.** Each binary can be signed and verified on its own. Operators pick servers from the library and add them to a fleet manifest.

### The 16 Domains

| Domain | Servers | Coverage |
|:--|:--|:--|
| **Compliance** | STIG compiler, ATO package, CMMC, CMMC Level 3, control crosswalk, evidence, ITAR, FDA SaMD, AI governance, FFIEC, assessment, privacy, posture, POA&M, vendor risk | RMF artifacts, control mapping, readiness scoring |
| **Threat Intelligence** | STRIDE/DREAD | Threat models mapped to MITRE ATT&CK, CAPEC and CWE; threat-actor TTPs; attack-surface scoring |
| **Orchestration** | IR Playbook | NIST 800-61 playbooks, DoD notification matrices, regulatory deadline timers, CJCSM-format SITREPs, STIX 2.1 IOC patterns |
| **Behavioral** | Threat Behavior | Insider-threat indicators, social-engineering analysis, pre-exfiltration profiling, Trusted Workforce 2.0 signals, counterintelligence indicators |
| **Zero Trust** | ZTA | Maturity across the seven DoD pillars, NIST 800-207 controls, migration planning |
| **Crypto** | CNSA Compliance, COMSEC | CNSA 2.0 and post-quantum migration timelines, algorithm validation, key lifecycle; EKMS and crypto-custodian procedures |
| **Forensics** | DFIR | Disk, memory, network and mobile procedures; chain of custody and evidentiary rules for military justice |
| **Cross-Domain** | CDS | Guard configuration, transfer-policy validation, content-filter rules |
| **ICS** | SCADA Security | NIST 800-82, Purdue-model mapping, Modbus / DNP3 / OPC UA protocol security |
| **Identity** | Personnel Security | Investigation tiers, adjudicative guidelines, SF-86, continuous evaluation, reciprocity |
| **Endpoint** | Mobile Security | Mobile STIGs, MDM configuration, Knox / iOS hardening, app vetting, BYOD risk |
| **Network** | DNS Security | DNSSEC, DoH / DoT, sinkholing, DNS log analysis |
| **Email** | DMARC | SPF / DKIM / DMARC validation, BOD 18-01, phishing defense |
| **Supply Chain** | SBOM | CycloneDX / SPDX analysis, NTIA minimum elements, CISA KEV lookup, VEX generation |
| **Incident** | Incident Response | Incident classification, notification checklists, HIPAA breach assessment, IR-plan review |
| **Intelligence** | GitHub Intelligence | Compiled-in intelligence-tradecraft methodology (ACH, Diamond Model, kill chain) for GitHub signals: maintainer trust, supply-chain attack patterns, MCP threat patterns, sanctions screening; works air-gapped |

### What a Compiler Server Does

The STIG compiler doesn't scan; scanning is a separate job. It **compiles** a system profile into a complete remediation plan: the applicable findings, fix scripts in PowerShell, bash or Ansible, CCI-to-NIST 800-53 mappings, baseline deltas between STIG versions, and a POA&M with milestones. The ATO package server does the same for authorization: SSP templates, control selection with overlays, SAR templates, eMASS field validation, go/no-go readiness scoring and continuous-monitoring requirements. The servers are built to chain. For example, ATO control selection &rarr; STIG checklist compilation &rarr; ATO readiness score gives one end-to-end package workflow an agent can drive.

### Shared Hardening Layer

Every server is built on one shared hardening crate, so the controls behave the same across the library.

| Control | Mechanism |
|:--|:--|
| **Classification banner** | Each server prints its CUI // NOFORN banner at startup (NIST AC-8) |
| **Kill switch** | At startup each server checks for an operator kill file. If one is present, it emits a critical audit event and refuses to start (SI-17, IR-4) |
| **Audit** | Every tool call emits paired invoke and complete events with timing, an RFC 3339 timestamp, a UUID and the classification, as JSON, CEF (ArcSight / Splunk) or RFC 5424 syslog (AU-2, AU-3, AU-8) |
| **Crypto** | SHA-384 and HMAC-SHA384 come from one shared module (CNSA 2.0); servers never import hash crates directly |
| **Knowledge parser** | Section extraction, column-specific and full-text table search, code-block extraction and cross-knowledge-base search |
| **Knowledge quality checks** | Tests confirm every knowledge base can be queried and contains no unfinished placeholder markers |

### Hardened Build

The workspace release profile enables LTO, a single codegen unit, `panic = abort`, stripped symbols and overflow checks. One container recipe, parameterized per server, builds a static-musl binary with full RELRO, BIND_NOW and a non-executable stack. It ships it `FROM scratch` as a non-root user with an audit volume mount. There's no OpenSSL anywhere, and `cargo deny` covers advisories, bans, licenses and sources. Every server ships with its own CycloneDX SBOM.

---

## 22. Hydra &mdash; Governed AI Egress Gateway

Hydra sits between tools and model providers. For each request it decides whether the prompt may leave the boundary at all, which model runs it, and what proof gets recorded. It is built DoD-first: under its built-in CUI floor, external model egress is denied by default, and any crossing needs a human approval tied to the exact routing decision.

### The Governed Hot Path

Every request, whether from the CLI or the proxy, runs the same fail-closed pipeline.

| Step | What happens |
|:--|:--|
| **Classify** | A deterministic scan looks for private keys, cloud and API keys, tokens, JWTs, connection strings, SSNs, card numbers and PHI indicators, then derives a data class. It can only raise the class, never lower it |
| **Calibrate** | Sets a capability floor from task signals. Ambiguity raises the tier, so the cheapest model can't win a task it isn't fit for |
| **Route** | Picks the cheapest model that clears **both** the capability gate and the compliance gate. Compliance is checked before cost, and every rejected candidate is recorded with its reason |
| **Policy &rarr; approval &rarr; budget** | Allow / block / requires-approval, then a decision-bound approval for external egress, then a per-job budget hard stop |
| **Execute** | Live provider adapter (Ollama, OpenAI, Anthropic, Gemini), buffered or streamed |
| **Validate** | Output gate: non-empty, no leaked errors, no secrets echoed back, well-formed JSON when the task requires it. Strict mode fails closed |
| **Meter, attest, prove** | Ledger entry, attestation to Seneschal (or a local audit log), and hash-manifested evidence records |

### Data Classes and Egress Posture

Data is classed from Public through Internal, Confidential, CUI, Regulated and Restricted, up to Secret/unsupported. A request can go to a local model, an approved external model, a human-approval hold, or be blocked. The built-in **DoD CUI floor** denies external egress by default. It requires classification, provenance, audit, a per-step policy check and human approval for egress, and it caps what may ever leave at *Internal*. Anything above that is blocked whatever the approval says. Citadel-compiled profiles relax this posture for HIPAA, PCI DSS, SOC 2, ISO 27001, FedRAMP, CMMC and NIST 800-171 workloads.

Example: a prompt marked Internal that contains an AWS key and an SSN is raised to Regulated before routing, so no external model can receive it.

### An Approval Bound to the Exact Decision

When a request needs approval, Hydra stores a pending approval and stops. Each approval carries a SHA-384 hash over the profile, the effective data class, the selected executor and the request's intent. To use the approval, the re-run must hash to the same value. The same request executes; the same approval replayed against a different prompt is **refused**. Approvals are single-use (a conditional update stops two concurrent consumers from both succeeding) and expire after a fixed window.

### Drop-In OpenAI-Compatible Proxy

Tools point their `base_url` at Hydra and change nothing else. `POST /v1/chat/completions` (buffered or SSE streaming) and `/v1/models` run the full governed path in the hot path. Governance is steered by request headers (class, task type, budget, latency, approval, strict validation), so request bodies stay standard. The client's `model` field is only advisory, because Hydra makes the final choice. Responses carry an extra metadata block with the requested and selected model, the data class, the calibrated tier, the route reason and the cost.

| Condition | Response |
|:--|:--|
| Route blocked by policy | 403 |
| Approval required | 403, with the bound approval id |
| Over budget | 402; mid-stream, the stream is cut off at the budget line |
| Strict validation failure | 422 |
| Storage or audit unavailable | 500 |
| Latency budget exceeded | 504 |

No path returns ungoverned model output. An MCP doorway, compiled through Charlotte rather than hand-written, exposes two tools that forward to the gateway and cannot bypass it.

### Evidence, Keys and Build

- **Evidence package per job:** per-kind records (classification, route, policy, ledger, validation, controls, egress), a report, and a manifest with a SHA-384 digest over every artifact hash. Offline verification recomputes it and flags altered artifacts.
- **Control crosswalk:** each decision records the controls it applied, mapped to NIST 800-53 (AC-3, AC-4, AU-2/3/6/10, CM-7, IA-5, RA-2, SC-7/12/28, SI-10).
- **Egress receipts:** an HMAC-SHA384-tagged receipt for every boundary crossing, recording provider, model, data class and transport (direct or over Drawbridge).
- **BYOK keyring:** provider keys are sealed at rest with ChaCha20-Poly1305 and zeroized in memory. They are never logged, returned, placed in prompts or passed to tools.
- **Composes the fleet:** profiles come from Citadel, model rankings from Augur (with a static cost table as fallback), and policy and attestation from Seneschal through the governance SDK. Every bridge falls back gracefully, and the built-in CUI floor keeps a standalone binary strict.
- **Hardened build:** `forbid(unsafe_code)` in every crate. The static-PIE musl binary is checked on the real artifact for NX, full RELRO + BIND_NOW, no RPATH and stripped symbols. It runs from scratch as non-root under a default-deny seccomp syscall allowlist, with a hardened Kubernetes deployment and a default-deny NetworkPolicy. OpenSSL and native-tls are banned, and it ships with a CycloneDX SBOM.

---

## 23. Garrison &mdash; Hardened Operator Console

Garrison is a hardened console that a single operator runs to host governed agents and MCP servers on infrastructure they own, anywhere from a cloud host to an air-gapped SCIF. Its security model is a closed boundary: no plugin marketplace, no third-party install path, and no action reaching enterprise systems without passing a deterministic gate.

### Architecture

| Component | Role |
|:--|:--|
| **Gateway** | Operator ingress (axum). Requires a CORS allowlist, per-IP rate limits and body limits, and won't start without its signing and admin keys |
| **Operator auth** | CAC/PIV smart-card and WebAuthn login for the operator |
| **Executor** | Runs the agent loop and sends every dispatched action through the Seneschal policy gate |
| **Provider routing** | Anthropic, OpenAI, Gemini or Ollama, chosen per conversation |
| **State** | Session checkpoints encrypted with AES-256-GCM using per-checkpoint HKDF-SHA384 keys |
| **Crypto** | One crypto module: CNSA 2.0 hashing, MAC, encryption and key derivation (SHA-384, HMAC-SHA384, AES-256-GCM, HKDF-SHA384) plus Ed25519 signatures |
| **Operator CLI** | `garrison init` (offline trial bundles), `garrison attest` (transparency log), `garrison bundle` (air-gap tarballs) |
| **Web console** | A separate Next.js tier, so Node never enters the hardened Rust binary. It uses an HMAC-authenticated session cookie and fail-closed secrets, and its WebSocket proxy passes the operator identity in an HMAC-SHA384 token |

### The Closed Allowlist

| Layer | Control |
|:--|:--|
| **Images** | The release pipeline signs every image with cosign and attaches a CycloneDX SBOM attestation. Air-gap installs verify every image against an embedded trust root before any container starts |
| **Skill servers** | A compiled-in allowlist. The server name the model supplies is used only as a lookup key, never as a path or argument, and processes are launched directly with no shell. A second, independent lookup at the transport layer also fails closed |
| **Child environment** | Spawned skill servers start with a cleared environment plus an audited allowlist of variables, so no secret is inherited |
| **Tool descriptions** | At startup a poisoning scanner checks every tool description for embedded directives, exfiltration URLs, hidden or direction-override characters, self-promotion, cross-server shadowing and stealth registration. A critical finding stops startup |
| **Trust** | Each skill server has a trust score that decays over time, and dispatch is refused below the threshold |
| **Admission** | Governance admission leases renew on use, but a recalled node cannot renew itself back into service |

### Deployment Tiers

| Tier | Connectivity | Inference | Entitlement lease ceiling |
|:--|:--|:--|:--|
| **Hosted** | Full internet | Operator's choice of provider per conversation | 24 h |
| **Stronghold** | On-premises, customer-hosted | Operator's choice of provider per conversation | 7 d |
| **Enclave** | Restricted network, intermittent sync | Local Ollama or an operator-supplied endpoint; models pre-downloaded into the bundle | 30 d |
| **Sovereign** | Full air-gap (SCIF), no phone-home | Local only | 90 d |

`garrison bundle build --tier sovereign|enclave` produces a single tarball that is carried in on physical media. Its installer shows the classification banner, runs the signature check, and only then applies the manifests. Every workload runs under Pod Security `restricted` with a default-deny NetworkPolicy, as a non-root user, on a read-only root filesystem, with all capabilities dropped, seccomp `RuntimeDefault` and no automounted service-account token. Cosign signatures are content-addressed, so they travel with the images into the customer's own registry mirror.

### Runtime Defenses

- **Confused-deputy guard:** the acting identity is derived on the server from the authenticated operator session. A mismatch returns 403 and records a signed block event.
- **Approval-token replay cache:** a bounded nonce store with TTL eviction refuses resubmitted approvals.
- **Channel webhooks:** Slack and Teams ingress is HMAC-verified with a replay window. These routes are mounted only when their signing secret exists.
- **Loop invariants:** three consecutive tool failures halt the agent loop, and the reasoning trace is capped at 4 KB per turn.
- **Kill switch:** one call halts every session.
- **SCIF amendment channel:** a Unix-socket receiver for governance amendments verifies HMAC-SHA384 on every frame.
- **Metadata-only workspace watcher:** it reports counts and a one-way fingerprint, never filenames. It never reads content and never follows symlinks.
- **Hygiene:** credential-shaped log fields are redacted, and WebSocket slots are capped and released on drop.

### Verifiable Audit

The gateway's event tail is a SHA-384 hash chain over canonical JSON. `garrison attest publish` mints HMAC-SHA384-sealed period summaries, each chained to the previous one by its hash back to an all-zero genesis record. The organization is published only as a hash. `garrison attest verify` recomputes every record locally and never trusts the gateway's own verify endpoint.

### Garrison Mail: A Governed Workload

Garrison Mail shows what a workload built for Garrison looks like. The agent never gets mailbox authority. It works through a closed action type (list headers, read sanitized, search metadata, request attachment, create draft, request send, quarantine, report phishing) that has no variant for raw IMAP, SMTP or Graph access. Every message passes an adversarial MIME-disarm pipeline outside the agent's trust domain. Outbound mail passes DLP checks for spillage, PII, markings and secrets, and sending requires human approval. Every action lands in a hash-chained, Ed25519-signed audit log. Providers include Microsoft 365 Graph (including GCC-High and DoD) and on-premises Exchange.

Garrison's hardened build profile applies throughout: LTO, stripped, `panic = abort`, overflow checks, `FROM scratch`, static musl, RELRO+NX, STIG-aligned.

---

## 24. Key-Server &mdash; Licensing and Entitlement Backbone

Key-Server is the licensing and revocation service for Garrison and the fleet's compiled binaries. It issues signed license tokens and device-attested entitlement leases, signs revocation events for cross-region sync, and supports fully offline issuance for air-gapped sites. Token signing runs behind an HSM signer interface, and the in-memory development signer refuses to start without an explicit opt-in.

### Two Credential Paths

| | License tokens | Device-attested entitlement leases |
|:--|:--|:--|
| **Format** | JWT, Ed25519 only; any other algorithm header is rejected | Domain-tagged canonical CBOR, built from one wire-contract crate shared with the client verifier and pinned by golden byte vectors |
| **Signature** | Ed25519 | Hybrid Ed25519 + ML-DSA-87; the client requires both |
| **Binding** | License ID; Sovereign tokens bound to an attested device-root ID | TPM attestation-key quote, pinned at enrollment, plus an advancing rotation counter |
| **Lifetime** | Expiry plus grace period | Per-tier ceiling: Hosted 24 h, Stronghold 7 d, Enclave 30 d, Sovereign 90 d |
| **Lifecycle** | Activate, check in, renew, revoke, trial-to-paid conversion | Enroll, rotate, register a governance key (all challenge-response) |

### Check-In and Cross-Region Revocation

- **Signed, replay-bound answers.** Check-in returns active, grace period, trial, revoked or expired, plus the license's SKU tier. The response is signed with a dedicated check-in key over the raw body, and it echoes the client's single-use nonce, license ID and server time inside the signed payload.
- **Revocation.** One admin action writes the append-only audit log, updates the Redis revocation cache (the fast lookup path; Postgres stays the source of truth), and publishes an Ed25519-signed sync event to peer regions over AWS SNS. A receiving region rejects any event that fails signature verification.
- **Key separation.** Four distinct signing keys (token, audit, revocation, check-in) prevent a signature from one protocol being replayed in another.

### Sovereign Offline Tokens

For SCIF and air-gapped deployments, admins issue offline tokens that the target validates cryptographically against a pinned Key-Server public key, with no network. Issuing one requires the target machine's **attested device-root ID**, so the token is bound to that hardware. Garrison's verifier refuses an unbound token at the Sovereign tier. Each issuance is recorded in its own table.

### Device Attestation and Issuance Transparency

- **Server-owned nonce.** Enrollment and rotation are challenge-response exchanges. The server checks the device's TPM quote against the nonce it issued itself, and the device's echoed copy of the nonce has no way into verification.
- **Pinned keys.** The attestation key is pinned at enrollment. Rotation is checked against that pinned key and an advancing counter. Registering a governance key takes a fresh quote plus an Ed25519 proof of possession.
- **Production refusal.** The software lease signer runs only with an explicit development opt-in. Otherwise the lease endpoints fail closed while the license-token endpoints keep serving.
- **Transparency log.** Every lease is committed to an append-only SHA-384 Merkle log **before** it is signed, using a two-phase leaf commit, and the leaf reference is stamped into the signed body. Clients fetch an O(log N) inclusion proof and a signed tree head, then verify against a pinned transparency key. That proves the server logged the exact lease without having to trust its word.
- **Client half, in Garrison.** The lease verifier requires both signatures, checks expiry and refuses placeholder keys. A TPM 2.0 device root provides an NV counter, seal/unseal, an attestation ID and a device-bound resident key, and it refuses hardware tiers on a software root, both at enrollment and at boot.

### Admin Surface and Hardening

| Control | Mechanism |
|:--|:--|
| **Admin credential** | HS384 bearer token with a pinned audience and zero clock leeway. The account is re-resolved against the admin directory on every request, and if the secret isn't set the surface returns 503 |
| **Authorization** | Mutating routes require MFA and an issuing role; the read-only role reaches only the audit query. Audit rows are attributed to the authenticated admin, and a conflicting admin field in the request body is refused |
| **Rate limits** | Applied per TCP peer: activation, revocation lookup, the check-in family and the admin surface each have their own ceiling, plus a per-license check-in throttle |
| **Audit log** | Append-only, enforced by database rules that discard updates and deletes |
| **Residency** | Separate tables for EU-resident customer data and GDPR access/erasure audit |
| **Build** | axum on Postgres + Redis, rustls with aws-lc-rs, no OpenSSL, no `unsafe` code |

---

## 25. Cutout &mdash; Sovereign Post-Quantum File Transfer

Cutout moves files and ephemeral chat directly between two machines over a post-quantum, forward-secret channel. There's no account and no directory, and no service holds a key or a copy. It is built for legal, regulated and government users who can't afford to have an intermediary become the thing an adversary or a court goes after.

### Identity and Pairing

Each peer holds a **hybrid post-quantum identity**: Ed25519 and ML-DSA-87 signatures, ML-KEM-1024 key exchange alongside X25519, and SLH-DSA-256s for backup-root signatures. Peers pair once, out of band. The identity fingerprint is SHA-384 truncated to 88 bits and shown as 8 BIP-39 words that people read aloud. `cutout pair` runs the confirmation ceremony, and `cutout verify` re-checks it later with a constant-time verdict.

| Control | Mechanism |
|:--|:--|
| **Hardware binding** | A TPM 2.0 keystore seals the identity under a passphrase-bound authorization value. `--hw auto` picks the TPM when one is present, and existing software identities can be migrated to hardware |
| **Software keystore** | Argon2id wrap (256 MiB) with a 12-character minimum passphrase. Key material is zeroized after use |
| **Rotation** | `cutout rotate` creates a new identity and signs an old-to-new transition record with the **old** hybrid key, and peers apply it to their pin |

### The Session

- **Handshake.** The peers exchange fingerprint-pinned long-term keys plus fresh ephemeral X25519 and ML-KEM-1024 shares. Both the Ed25519 and the ML-DSA-87 signature are verified over the canonical transcript. The hybrid secret goes through an SP 800-56C combiner into HKDF-SHA384, salted with the transcript, to produce one key per direction. Because every session runs a fresh ephemeral exchange, compromising the long-term keys does not decrypt past sessions.
- **Frames.** Each manifest, data chunk, ACK and chat message is sealed with AES-256-GCM under a single-use key from a per-direction symmetric ratchet, which gives per-message forward secrecy. The associated data binds a session key, the frame type and the frame counter, and out-of-order delivery aborts the session.
- **Receive path.** Files land atomically, each frame has an idle timeout, and a hash-chained audit log can be checked end to end with `cutout audit verify`.

### Rendezvous Without a Trusted Middle

The sender gets a multi-word transfer code to share over any channel. Both clients briefly contact a **switchboard**, and a SPAKE2 PAKE keyed by the code seals everything they exchange there.

| What the switchboard handles | What it sees |
|:--|:--|
| Introducing the peers | A hashed mailbox ID, public PAKE messages and sealed blobs. It never sees the file, the filename, the identities or the advertised addresses, and it cannot brute-force the code offline |
| Direct session | Nothing. The data path runs peer to peer |
| Relay fallback (only when every direct path fails and both peers agreed inside their sealed blobs) | Sealed frames with no key. It cannot read, alter or impersonate anything, but it does see the session's size and duration. The client reports the path as relayed, and a flag or administrator policy turns the relay off |

The switchboard is a small, separate binary that any organization can run itself, and `cutout listen` lets a peer act as its own switchboard, which removes that observer entirely.

### Endpoint, Duress and Administrator Policy

- **Sealed at rest.** The peers store and the audit log are sealed under a key derived from the identity, so the social graph does not survive a disk image.
- **Duress.** `cutout burn` crypto-shreds the identity, stores, configuration and staging area (`--now` skips confirmation). An amnesia profile turns off receipts by default, `--ephemeral` receives into RAM only, and chat is RAM-only and padded to fixed size buckets.
- **Administrator policy.** One admin-owned file at a fixed location, with no environment or flag override, controls chat, required receipts, burn, the relay and a requirement for FIPS peers. An unknown key, a malformed file or an unreadable file turns **every** restriction on. The policy is enforced in the library on every entry point.

### FIPS Build and Supply Chain

An optional FIPS build runs the transfer path (ML-KEM-1024, HKDF-SHA384, AES-256-GCM, SHA-384, the DRBG), identity key generation and signatures, and the at-rest store inside the AWS-LC FIPS module. It refuses to start unless the module's self-test passes, and it wraps identities with PBKDF2-HMAC-SHA-384 and AES-256-GCM. Each HELLO carries a signed FIPS flag that policy can require. Parity tests show the module and the default pure-Rust build agree byte for byte, so the two builds interoperate. The default build has no OpenSSL, rustls, ring or aws-lc, sets `forbid(unsafe_code)` on every crate, and is checked with `cargo deny` and `cargo audit` plus a locked-dependency, SBOM-freshness CI check. Fuzz targets cover the peer-frame decoder, the switchboard request decoder and the license-token parser.

---

## 26. Spyglass &mdash; Governed Local Browser for Agents

Spyglass gives agents a web browser that runs on the customer's own hardware instead of a cloud browser service, so browsing for DoD, SCIF, on-premises and air-gapped sites stays inside the boundary. Every navigation and action passes governance before it reaches the browser, and every call is recorded in a hash-linked attestation chain.

### Six Tools, Three Autonomy Classes

| Tool | Class | Effect |
|:--|:--|:--|
| `session_start` | 2 | Opens a browser session bound to the caller's allowlist and a fresh attestation chain |
| `session_end` | 1 | Closes the session, flushes attestations and clears page storage |
| `navigate` | 2 | Goes to a URL only after the scheme, SSRF and allowlist checks pass |
| `observe` | 2 | Returns a redacted DOM summary and accessibility tree (read-only) |
| `act` | 4 | Click, type, scroll or keypress. This is the mutating tool, and each call is attested with a post-action screenshot hash |
| `extract` | 2 | Returns page content after a PII-redaction pass |

The classes map directly onto Castellan autonomy ceilings: 1 = trivial, 2 = read-only, 4 = mutating with attestation. No tool performs autonomous mutation without attestation. Consumer agents declare their per-tool ceilings at compile time. For example, a research agent gets the read-only set, with `act` denied, and an allowlist of vendor documentation sites.

### Governance Before the Browser

| Check | Mechanism |
|:--|:--|
| **Session binding** | Every call after `session_start` must reference a live session owned by the caller |
| **Allowlist** | `navigate` refuses any host outside the consumer's domain allowlist |
| **SSRF guard** | Blocks RFC 1918, link-local, loopback, cloud-metadata endpoints and non-HTTPS schemes. Deployments can add CIDR ranges to deny, or explicitly allow specific internal networks |
| **Forbidden actions** | `act` input is Unicode-normalized (NFKC) and checked against forbidden phrases such as submitting payment, transferring funds, deleting an account or confirming a purchase. Each framework adds its own phrases |
| **Action ceiling** | A per-session cap on `act` attempts (counted as attempts, not successes) |
| **PII redaction** | Auth headers and cookies, SSNs, email addresses, phone numbers, government IDs and Luhn-checked card numbers. The strict profile adds name and address heuristics |
| **Attestation** | Each call, including each policy denial, appends an event to a hash-linked chain built over RFC 8785 canonical JSON, so the hashes stay reproducible across redeploys |

### In-Browser Enforcement

The Chromium backend drives a local browser over the Chrome DevTools Protocol, with one persistent browser per process and one page per session. Some checks only the page driver can run, and they run there: every redirect hop is re-checked against the SSRF rules, so a redirect cannot land on an internal address; `Authorization` and `Cookie` headers are stripped from cross-origin requests, and the main-frame HTTP status is captured so audit records show real outcomes. The default build ships without any Chromium dependency, which keeps air-gap and CI builds free of a browser binary until the operator enables one.

### Framework Profiles

| Framework | Default session TTL | `act` ceiling | Strict PII required | Extra forbidden phrases |
|:--|:--|:--|:--|:--|
| **SOC 2** | 30 min | 50 | &mdash; | &mdash; |
| **HIPAA** | 30 min | 50 | Yes | PHI disclosure |
| **FedRAMP High** | 15 min | 25 | Yes | &mdash; |
| **DoD IL5** | 5 min | 10 | Yes | Exfiltration, classification downgrade |
| **CNSSP-15** | 5 min | 10 | Yes | Exfiltration, classification downgrade, cross-domain transfer |

The strict frameworks override any caller request to skip redaction.

### Compiled, Not Hand-Written

Spyglass is a Citadel-compiled artifact. The Citadel Conductor pipeline compiles the MCP specification separately for SOC 2, HIPAA, FedRAMP High, DoD IL5 and CNSSP-15. Each bundle carries an HMAC manifest, a Seneschal registration, a Vigil behavioral baseline, a command-channel configuration, a provenance record and a framework-specific knowledge bundle. Charlotte generates the Rust MCP server from that specification. The tool bodies and governance live in a separate runtime crate, so regenerating the server never overwrites the security logic. By design, Spyglass does no fingerprint randomization, proxy rotation or captcha solving, and no tool exposes JavaScript evaluation.

---


<div align="center">

# Agentic Product &amp; Delivery

*The product organization, built as software &mdash; read-only by construction where it reads, approval-gated where it writes.*

</div>

<br>

---

## 27. Chancery &mdash; AI Chief Product Officer

Chancery turns raw product input (voice transcripts, Slack threads, meeting notes, stakeholder emails) into a scored, compliance-aware 13-section PRD. In Architect mode it breaks a customer scenario down into the smallest correct set of agents and MCP servers, each with its own governance bundle. The language model plays the CPO. Deterministic code owns the gates, the scoring and the compliance obligations, so the model cannot skip a gate or grade its own work.

### Phase-Gate Workflow, Enforced in Code

| Phase | What happens | Gate |
|:--|:--|:--|
| **0 · Assessment** | "Should we build this?" Competitive landscape, signal strength, timing and effort-to-impact produce proceed, caution or kill | A kill stays on the record even when the user overrides it |
| **1 · Discovery** | Input classified into 8 types by deterministic regex, compliance signals detected, competitive claims researched live, stakeholder conflicts surfaced, assumptions challenged | **Gate 1:** the user approves the product definition. Blocking conflicts and unowned assumptions prevent compilation |
| **2 · The Spec** | 13-section PRD compiled, self-reviewed against a 30-item checklist, scored 0&ndash;100 | **Gate 2:** the user approves. Below 70, no build artifacts generate |
| **3 · Build path** | Traditional handoff, in-process SDD package, Citadel fleet specs, AI-engine instructions or an Architect bundle | **Gate 3:** the user picks the path. There is no default |

The gates live in a state machine as `if` statements, not as prompt instructions. A tool called out of order raises a typed error, and an illegal phase transition is rejected. Approval counts only on a message that is nothing but an approval phrase, so "Approved. Now compile…" does not pass a gate.

### Compliance and Bias Detection

- **17 frameworks detected from the input itself:** PCI DSS, HIPAA, GDPR, EU AI Act, NIST 800-53, COPPA, SOC 2, FedRAMP, HL7 FHIR, FINRA, GLBA, FFIEC, SOX ITGC, SR 11-7 and CMMC Levels 1&ndash;3. Detection is keyword-based and deterministic: two or more triggers activate a framework. Each framework routes to a Citadel compliance profile.
- **Domain interrogation branches:** healthcare, financial services, federal, AI products and consumer privacy each add targeted questions and default non-functional requirements (PHI encryption, access logging, FIPS cryptography, SSP initiation, right to erasure). More than one branch can fire on the same input.
- **Scoring enforces the obligation:** the checklist fails a PRD that leaves out the compliance NFRs or skips the compliance decision in its log. Industry templates double the weight of compliance items, so a healthcare PRD without HIPAA controls cannot reach threshold.
- **Citadel bridge:** live scanner findings can become PRD NFRs, and unsatisfied controls become PRD risks.
- **Seven cognitive-bias detectors** (sunk cost, confirmation, IKEA effect, planning fallacy, survivorship, anchoring, scope creep) run on every input as deterministic regex. Each finding becomes a CPO challenge, and the decision log must record how it was resolved.

### Deterministic Quality Scoring

The 30-item checklist runs 21 checks in code, among them:

- a named user population instead of "users"
- metrics that state a measurement method
- MoSCoW priorities applied
- no "works correctly" and no TBD
- rollback triggers with thresholds

Semantic judgments, such as whether the problem is a user problem or the acceptance criteria are testable, go to the model. The same PRD always gets the same structural score.

Every assumption has an owner and a tracked lifecycle: hypothesis, then research, then evidence, then validated or invalidated. Sessions checkpoint atomically after every gate and resume with open items first. Chancery versions every PRD, diffs versions section by section with score deltas, and appends every event to a JSONL audit log.

### Architect Mode: Agent and MCP Fleet Decomposition

Given a scenario such as "a law firm needs agents and MCP servers," Chancery asks only questions whose answers change the architecture: at most four per round, over at most two rounds. It then records each component, policy gate, human-in-the-loop point, compliance boundary, agent-to-agent trust relationship and topology choice. Locking the architecture:

- rejects any design with more than six agents (the small-agents rule: merge them or justify each one)
- checks every component against Charlotte's tier floors and Castellan's prompt floor, read from the live compilers rather than hardcoded
- writes a fleet bundle: GOVERNANCE, ARCHITECTURE and README at the root; CONSTITUTION, SPEC, PLAN, TASKS, HANDOFF, QUALITY_SUMMARY and a compiler-ready spec for each component; six dense knowledge files for each MCP server

The generated specs validate cleanly in Charlotte and Castellan. When Augur is installed, it supplies the model and provider choices, and each spec records them in a provenance block (composite score, runner-up, rationale, sources). Every bundle names Tessera as the behavioral-conformance control for each compliance boundary. Chancery writes the files but never runs the compilers, so the build stays a separate, reviewable step. Architect mode also ships as a standalone Claude Desktop Project.

### Outputs and Integrations

| Output | Contents |
|:--|:--|
| **Traditional** | PRD plus a governance package: decision audit trail, compliance attestation, assumption log, risk register |
| **SDD package** | CONSTITUTION, SPEC, PLAN, TASKS, HANDOFF, README and QUALITY_SUMMARY, rendered in-process with quality, buildability and security-scan reports |
| **Fleet** | PRD → Citadel component dissection → Charlotte and Castellan specs with governance artifacts |
| **AI build** | Instruction files for Claude Code, Cursor, Codex, Copilot, Gemini, Windsurf and Devin, each traced to PRD sections |

- **Live team context:** Chancery opens the Verity and Steward stores read-only and adds their top findings to the PRD as risks. A store that exists but can't be read is reported as broken, not treated as missing.
- **Epic-ready PRDs:** the PRD structure requires every story to name the objective it serves and every requirement to stand on its own. Author's PRD → epic compiler reads exactly that structure.
- **Project Mode:** packages a compiled skill or knowledge corpus as a Claude Desktop Project or an OpenAI Custom GPT bundle, with Charlotte's combined token floor enforced.

### Surfaces and Hardening

- **CLI and MCP server:** every command can emit JSON. The MCP server exposes its tools over stdio or SSE using the same handlers and gate enforcement as the CLI. Durable sessions are keyed by a validated session ID, so any server instance can serve any request.
- **Passthrough-first:** runs on Claude Code passthrough by default, with one subprocess call per user message. Chancery's own actions travel as tagged JSON and are parsed with a real JSON decoder. Malformed actions are dropped before they are dispatched.
- **Path safety:** session IDs and knowledge references are checked against strict patterns at every persistence entry point, which closes path traversal for CLI and MCP callers alike. Output directory names are sanitized and length-capped.
- **Fleet drift audit:** a `doctor` command checks Chancery against the live Charlotte block catalog, Castellan's prompt floor, Citadel's profile coverage and the fleet's default model.

---

## 28. Augur &mdash; AI Center of Excellence as Code

Augur encodes the work of an AI Center of Excellence as versioned, hash-pinned catalogs and structural verifiers. Every model, framework and use-case recommendation is reproducible and cites its evidence. When the evidence isn't there, Augur refuses to recommend. It serves two roles: the engine behind an AI strategy engagement, and the optional evidence backbone that other fleet compilers consult instead of hardcoded model defaults.

### Four Catalog MCP Servers

| MCP Server | What it holds |
|:--|:--|
| **Model Catalog** | 20 models across frontier, open-weights and small/on-device classes. Each is scored on eight dimensions: tool-use quality, multi-turn reliability, MCP support, RAG fit, cost per decision, deployment surface, license posture and agentic-loop behavior. Red lines are checked before any adopt recommendation: a research-only license in a commercial deployment, a vendor refusing a required BAA or DPA, or a model card that observed behavior contradicts |
| **Framework Catalog** | 10 orchestration frameworks (LangChain, LangGraph, LlamaIndex, AutoGen, CrewAI, the Anthropic, OpenAI and Google agent SDKs, MCP, A2A). Each carries governance overlays: audit-trail support, lock-in risk, compliance friendliness, deployment portability, MLOps fit |
| **CoE Playbook** | Intake gates, a three-axis ROI rubric (business value 0.5, implementation cost 0.3, feasibility 0.2), governance scorecards, model-risk classification and a regulatory landscape at the level of individual articles |
| **Use Case Library** | 21 patterns with confidence labels (synthetic seed, pilot-validated, production-validated), ship status, ROI ranges explicitly labeled as estimates, and documented pitfalls with mitigations |

Every catalog entry records a SHA-384 hash, source URL, fetch timestamp and scorer version. Charlotte compiles the servers. They read only local catalog files, which makes them safe for air-gapped use, and they speak MCP over stdio, so non-Python applications can use the same catalog.

### The Engagement Workflow

| Mode | Output |
|:--|:--|
| **Discovery** | A 39-question structured intake across eight sections (identity, compliance, use case, readiness, constraints, stakeholders, prior art, decision context) feeds a Use Case Brief with provenance |
| **Shortlist** | Confirm posture, query the catalog, check red lines and, for Tier 1 and Tier 2 deployments, run a live Forge evaluation. The result is adopt or reject with the full evidence trail |
| **Translate** | BRD, FRD, user stories and a data map that records source, sensitivity, regime, retention and access control for every element |
| **Govern** | Governance scorecard, model card (SR 11-7 and EU AI Act Article 11 where they apply), risk register and ROI scorecard, drawing on the Citadel compliance engine |
| **Present** | Workshop deck, 12-slide executive presentation and a POC scaffold with promotion criteria |

**Refusal is a deliverable.** If the organization's readiness composite falls below 4.0, or any intake section scores under its threshold, Augur declines to write a Discovery brief and issues a structured refusal recommending a Foundations Pilot. Before verification, a curated alias table maps customer phrasing ("SOC 2", "Helpdesk", "C-Suite") to catalog terms. Ambiguous terms are deliberately left out of that table, so the operator has to be explicit.

### Anti-Hallucination Guardrails

Every recommendation passes structural verifiers, 27 verifier classes in all, before it returns. The core set:

| Verifier | Catches |
|:--|:--|
| **Catalog integrity** | A catalog file that changed since its SHA-384 hash was recorded |
| **Catalog residence** | A model, framework or use-case ID that is not in the catalog |
| **Score** | A composite score that can't be reproduced from the per-dimension scores |
| **Citation** | A source URL that is not among the catalog entry's own sources |
| **ROI** | A dollar figure outside the documented range or missing its estimate label |
| **Compliance** | A regulatory regime or article not in the landscape reference. The reference holds 42 regimes, each with a governance, talent and infrastructure cost multiplier |
| **Output** | Agent prose whose values differ from the structured result it summarizes |
| **Candor** | A deliverable without substantive Limitations, Uncertainties and Assumptions sections |
| **Override discipline** | A stakeholder override presented as "the catalog adopts" |

The refusal templates (evidence absent; below the 0.5 confidence threshold) are deterministic. No model sits in the refusal path.

### Provenance, Audit and Signed Distribution

- **Replayable audit log:** every call appends its inputs, outputs, catalog hash, scorer version and verifier result, sealed with a SHA-384 record hash. Running the same inputs against the same catalog hash must produce the same answer.
- **Sealed catalog bundle:** consumers load a sealed archive instead of the operator's working files. It holds 18 seed catalogs, a manifest of per-catalog SHA-384 hashes and an HMAC-SHA384 tag checked when the bundle is opened. Consumers pin a compatible catalog version. While a bundle is active, every read comes from its in-memory snapshot, which rules out both tampering and drift between environments.
- **Eval evidence ledger:** an append-only, hash-bound record of Forge evaluation runs (tool selection, parameter extraction, multi-step behavior, JSON failure rate, latency) that grounds catalog scores in measured behavior. A new model starts with scores conservatively inherited from its predecessor, and they change only when evidence arrives.
- **Curated refresh:** refreshers pull candidates from HuggingFace and vendor documentation, and a person reviews each one before it enters the canonical seed. Every catalog change bumps a semantic version.

### The Fleet's Evidence Backbone

Citadel's spec generators, Chancery's Architect mode, Charlotte, Castellan, Aegis and Forge each carry an Augur bridge. When Augur is installed, their model, provider, framework and runtime-tier choices come from the catalog. Each choice is written into the generated spec as an audit block (composite score, runner-up, rationale, scorer version, sources). When Augur is absent, each tool keeps its existing defaults. Augur is optional and additive, never a hard dependency.

### Compliance Posture and Runtime Tiers

Augur is built against the EU AI Act high-risk obligations as its primary framework. ISO/IEC 42005 and SR 11-7 / OCC 2011-12 model-risk overlays can be added per engagement. The agent and the MCP servers compile through Charlotte and Castellan from Citadel-generated specs; none of the agent code is hand-written. They compile into two runtime tiers:

- **Frontier:** Claude via Claude Code passthrough.
- **Local quantized:** Ollama, for air-gapped or sovereign engagements where strategy data cannot leave the boundary.

An air-gap switch disables every network call, and Augur persists no customer data.

---

## 29. Verity &mdash; Scrum Master and Delivery Intelligence

Verity reads every system a delivery team uses (Jira, Confluence, GitHub, Bitbucket, Slack, Teams) and correlates the signal. It then tells a Scrum Master, Kanban lead or project manager which conversations to have today, with the evidence behind each one. Verity never writes to the board or the code host, pseudonymizes people when data is stored, and every Slack, Teams or email message is a human-approved draft, except factual notifications a fail-closed policy can auto-send.

### Structural Safety Model

| Property | How it is enforced |
|:--|:--|
| **Read-only ingest** | The shared Atlassian read client exposes only GET methods. It has no write method at all, so prompt injection or model misbehavior has nothing to write with |
| **Identity minimization** | The store scrubs every payload on insert: emails are removed, and names, logins and account IDs become salted SHA-256 pseudonyms. Without a real per-install salt, the store refuses raw identity rather than hash it with a default. The salt never enters the database |
| **Human approval** | Outbound drafts are forced to pending in the store, and dispatch reads only approved rows. A Slack or Teams button click is an HMAC-verified, replay-protected *request*, never a state change |
| **Hardened web UI** | axum with in-process rustls TLS, Basic Auth with constant-time comparison and per-IP lockout, CSRF origin checks on every state-changing route, and security headers. It refuses to start on a routable address without credentials unless explicitly told to |
| **Private career log** | ChaCha20-Poly1305, keyed by Argon2id from a passphrase the operator holds and a per-install salt |
| **Scoped queries** | Every read takes a team scope. Adaptive weights are partitioned per team, with no learning across customers |

### Correlation and 23 Antipattern Detectors

No finding surfaces on a single signal. The correlation engine sorts evidence into independent categories (board, code, docs, comms). Corroboration across categories counts in full, corroboration within one category is discounted, and each detector has its own confidence floor. The engine itself enforces the floor: it re-checks every finding against the detector's declared minimum and vetoes violations, so a new detector cannot bypass it.

| Set | Detectors |
|:--|:--|
| **Scrum (12)** | silent_burndown, estimation_drift, scope_creep_theater, velocity_cliff, blocker_theater, pr_stacking, zombie_branches, review_roulette, lgtm_culture, commit_and_run, retro_deja_vu, demo_spike |
| **Review quality (3)** | rubber_stamp_review, domain_mismatch_merge, orphaned_path_merge |
| **Kanban (8)** | wip_flood, column_clog, expedite_abuse, cycle_time_drift, class_of_service_collapse, pull_starvation, batch_bursts, aging_inventory |

Each team profile declares a methodology:

- **Scrum:** the 12 Scrum detectors plus the 3 review-quality detectors.
- **Kanban:** the 8 Kanban detectors.
- **Scrumban:** all 23, with relaxed floors on the sprint-boundary detectors.
- **PM:** cross-source discovery only (DORA, cycle time, bus factor, reviewer fit).

Code reports back to the board. Every pull request and commit carries the ticket keys it refers to, each with a confidence that depends on where the key appeared: a branch name scores highest and a passing mention scores lowest. Only links above a fixed threshold count as movement, so "waiting on PROJ-12" is not mistaken for work on PROJ-12. DORA metrics are measured to production from releases, deployments and CI. Each number states its basis and is marked *estimated* where it is one.

### Ceremony Pipelines

| Ceremony | What the brief contains |
|:--|:--|
| **Standup** | Overnight signal changes and the top three conversations to drive, with a 72-hour window on Mondays |
| **Planning** | Velocity percentiles from recent sprints, true carry-over, unrefined top-of-backlog items, cross-team dependencies |
| **Review** | A demo agenda built from completed stories joined to merged PRs, with done-but-no-PR items flagged as tentative |
| **Retro** | Action-item completion across recent retros, recurring patterns and a retro format matched to the dominant pattern |
| **Refine** | Stale backlog, dependency-blocked stories and estimation outliers compared with similar past work |

A daemon fires each brief on the team's cadence, using sprints, goals and velocity pulled from the team's Jira boards. Briefs land ready for the operator to review.

### Signal Observability

The brief never hides what it does not know:

1. **Per-source ingest manifest:** error class, signal delta and staleness recorded on every run.
2. **Health header:** every brief opens with HEALTHY, DEGRADED or NO DATA before any finding.
3. **Stale-signal watermark:** each finding shows the age of its oldest supporting signal against a per-source threshold.
4. **Doctor watch mode:** continuous background health checks with persisted state.
5. **Alerts:** source failures and recoveries push fleet events and send diagnostic email.

### Reports, Delivery and Bounded Autonomy

A report writer composes nine report kinds (status, exec brief, retro summary, escalation, postmortem and more) from dictated intent, pulling cited findings from the store automatically. Private kinds such as one-on-one prep cannot be sent. Delivery runs through one provider interface (SMTP, Slack Block Kit, Teams Adaptive Cards) behind per-provider rate limits and channel allowlists.

Exactly one class of action, factual finding notifications, can be approved automatically, and only under a written policy for that engagement:

- The policy loader fails closed: any invalid field means draft-only. Every load is audited with the policy's hash.
- Every bound must pass: channel allowlist, daily cap, quiet hours and minimum finding confidence.
- A check written in code, not configuration, forces draft-only whenever a message refers to a person.
- Every automatic approval and send is a hash-chained audit event that names the policy rule that allowed it.
- A gate violation, an audit-chain failure, a send-rate breach, or a draft citing a finding that no longer exists demotes the class automatically. The demotion persists across restarts and alerts the operator, and only the operator can re-arm it.

An **assignee lens** answers the Scrum Master's question about one person's work at the level of that person's work items. It is off by default and only the holder of the pseudonym salt can enable it. It filters findings without ever producing a score, audits every use under the pseudonym alone, and cannot be reached from any send path.

### Architecture and the Suite Launcher

Verity is a single Rust binary built on shared crates for storage, correlation, detectors and ceremonies. Its per-source integration crates (Jira, Confluence, GitHub, Bitbucket, Slack, Teams and more) are compiled by Charlotte from Citadel-generated specs. Each one is pinned with SHA-384 tool-integrity hashes that are checked at startup. An in-process agent runner answers questions through eight prompt-defined analyst agents. Model calls go through Claude Code passthrough by default, and an air-gap switch forces local Ollama.

The `cpo-csm` launcher brings up Verity, Steward, Reeve and Author bound to one engagement:

- one credentials file, fanned out to each service through per-service allowlists, with values masked by default
- an isolated data store per engagement, switched atomically
- a tenant binding that refuses to start against a different upstream tenant
- a supervisor that restarts crashed services and names port conflicts
- a verified end-of-client purge with a residue scan

---

## 30. Steward &mdash; Product Owner Intelligence

Steward is Verity's sibling for Product Owners. It reads Jira, Confluence, Slack and Teams, and imports code signals read-only from Verity. From that it surfaces roadmap drift, backlog quality, stakeholder dynamics and progress against stated outcomes. It shares Verity's structural guarantees: no write capability against any system of record, pseudonymization when data is stored, and no external send without explicit approval.

### Shared Safety Model

- **Read-only by construction:** Steward uses the same GET-only Atlassian client. The suite has one GitHub ingest: instead of fetching GitHub a second time, Steward opens Verity's store with a read-only database handle and copies only code signals it hasn't already imported.
- **Engine-enforced two-signal floor:** every finding is re-checked against its detector's declared minimum. Detectors that legitimately work from a single structural fact, such as a missing outcome or an unstated sprint goal, declare that openly.
- **Pseudonymization when data is stored,** with a fail-closed salt. Stakeholder-dynamics findings never name individuals, and the individual-mirror agent accepts data in and lets nothing out.
- **Steward never auto-sends.** Every report, notification and prioritization proposal stays a draft until the PO approves it.

### 22 PO Antipattern Detectors

| Area | Detectors |
|:--|:--|
| **Roadmap and outcomes** | roadmap_drift, epic_graveyard, orphan_epic, feature_factory, value_vacuum, unstated_outcome, outcome_drift |
| **Backlog quality** | backlog_bloat, refinement_desert, acceptance_theater, split_debt, estimation_blackout, tech_debt_burial, sprint_goal_absent, done_without_dod |
| **Stakeholders and decisions** | stakeholder_silent_veto, priority_whiplash, decision_evaporation, customer_proxy_gap |
| **Delivery risk** | dependency_blindness, scope_amnesia, release_anxiety |

Detectors that claim delivery activity need real code evidence: a merged PR or commit that is *about* the story above the confidence threshold, not a passing mention. When Jira holds story points but no business-value field, the value detectors do not read points as value.

### Cadences

| Cadence | Frequency | Produces |
|:--|:--|:--|
| **Roadmap review** | Weekly | Planned vs delivered by epic, drift score, at-risk features |
| **Backlog health** | Daily | Top-of-backlog readiness, AC completeness, refinement staleness |
| **Stakeholder pulse** | Biweekly | Engagement patterns, quiet stakeholders, priority conflicts |
| **Release readiness** | Per release | Completion, open blockers, scope added since freeze, which stories are done under the team's Definition of Done |
| **Outcome review** | Monthly | Shipped features against their key results and recorded readings |
| **Acceptance review** | On demand | Each story's acceptance criteria verbatim, beside the merged PRs, CI result and Definition of Done evidence that cite them. It reports "cited" or "no cited evidence" and never declares a criterion met; acceptance stays with the PO |

### The Outcome Loop

- **Goal registry:** every initiative carries a stated outcome, counter-metrics and rollout gates, each with an owner. Key results hold a numeric baseline and target, a direction (up, down or hold), a cadence and a target date, and dated readings are recorded against them. outcome_drift fires when a key result lags its linear pace or falls behind its baseline, or when an outcome or gate passes its date still open.
- **Definition of Done:** the team declares its rules (merged PR, CI green, acceptance criteria cited), and Steward checks every done story against them using imported code signals.
- **Sprint goal:** a goal that is blank, a placeholder, a copy of the sprint name or a single word is flagged by the detector and refused when set.
- **PRD landing:** a Chancery PRD lands as epic rows, DoR-scored story drafts and one goal per objective. Each goal row carries the PRD's provenance (SHA-384 hash, title, score), so outcome tracking has ground truth from day one.
- **Estimates and priorities:** estimates are recorded against a ceremony (planning or refinement), never against a person. Prioritization proposals are drafts and never reorder the backlog on their own.

### Story Authoring

Before writing stories, an authoring session with a CPO persona questions the PO, grounded in the team's own findings, decision history and estimation accuracy. Its two gates are enforced in code: the model can announce a gate but cannot cross it. The session has three modes:

- **Create:** write a story set for an epic.
- **Slice:** vertical decomposition, walking skeleton first.
- **Refine:** rewrite a weak story.

Grading uses the suite's single authoring engine, shared with Author: INVEST, a 20-item Definition-of-Ready rubric and seven cognitive-bias detectors. A ranked sprint-candidate list sorts stories into Ready, One Gap (with the specific fix) and Not Ready, and fills capacity with estimated stories only. Exports cover Jira CSV, Confluence page and Markdown.

### Surfaces

- **CLI:** scriptable, with JSON output on every command.
- **Web UI:** local, with rustls TLS, Basic Auth with lockout, CSRF origin checks and security headers. SVG views show roadmap timelines, stakeholder networks, backlog heatmaps and confidence distributions.
- **Reports:** nine PO report kinds (roadmap update, release notes, trade-off memo, quarterly review and more), with voice-initiated publish whose intent parser works without a model.
- **Observability:** the same five-layer signal observability as Verity.
- **Agents:** an in-process runner with eight prompt-defined PO analyst agents backed by curated knowledge bundles.

The suite launcher starts Steward alongside its siblings under one engagement.

---

## 31. Reeve &mdash; Governed Atlassian Administration

Reeve is the only component in the suite that writes to Atlassian. It turns plain-language administration intent ("a QA workflow with code review and security sign-off") into Jira, Jira Service Management and Confluence configuration. Every write sits behind a write switch that is locked by default, a single-use approval token, a pre-change snapshot and a tamper-evident audit log. An unattended or compromised caller cannot change a tenant without passing governance.

### The Write-Governance Chain

| Control | Mechanism |
|:--|:--|
| **Kill switch** | A single fleet write switch is LOCKED by default and checked before any network call. An unlock can carry an expiry, and an expired or unparseable expiry means locked. It can also carry a project allowlist, and a write that can't be tied to an allowed project is refused |
| **Approval token** | Write methods require a governance token that is single-use, has private fields and has no public constructor. Only the approval engine mints one, and only after an approved audit row exists. The client validates the token against the store and fails closed |
| **Blast radius** | Impact analysis uses read-only calls to find which projects reference a workflow or scheme. A change to a shared object whose dependents can't be resolved is classified High by default, and two or more referencing projects also means High |
| **Approval gates** | Interactive mode asks for approval at the terminal and rejects when no terminal is attached. The JSON gate approves Low and Medium and hard-rejects High and Critical. The audit records which gate approved |
| **Snapshot and rollback** | Before every mutation, Reeve captures the before-state and a restore recipe, and the change is refused if that capture fails. Rollback sends the restore through the governed client under its own approval and audit, and reports each object as restored, failed or skipped |
| **Audit** | Every approval, refusal and write outcome (verb, path, status, response ID) is appended to a log hash-chained with SHA-384. Verifying the chain detects tampering, deletion and inserts made outside the chain |
| **One write client** | The suite has a single canonical Atlassian write client, and a guard fails the build if a second one appears |

### Agents and MCP Servers

| MCP Server | Tools | Scope |
|:--|:--:|:--|
| **jira-config** | 36 | Workflows, fields, screens, permissions, boards, issue types, schemes, components, versions, automations, projects |
| **jira-reporting** | 18 | JQL, dashboards, gadgets, filters, EazyBI, Advanced Roadmaps |
| **jsm** | 16 | Request types, queues, SLAs, portals, customer groups, calendars, knowledge base |
| **confluence-admin** | 16 | Spaces, pages, templates, Jira macros, labels, attachments |
| **plugin-governance** | 16 | Marketplace evaluation, install and uninstall, ScriptRunner, licensing, health |

Every tool runs in two phases. The plan phase returns a change request for governance review, and the execute phase runs only after approval.

| Agent | Role |
|:--|:--|
| **Configuration Architect** | The single entry point. It breaks intent into typed tasks (model-assisted, with a keyword fallback for air-gapped use), orders them by dependency and adds up the risk |
| **Reporting Analyst** | Deterministic JQL patterns, plain-language-to-JQL translation, dashboard and EazyBI design |
| **Hygiene Enforcer** | 20 coded detectors (permission leaks, orphaned schemes, shared-scheme modification, security-level gaps, global automation overreach, status-category drift and more), plus drift and consistency scoring |
| **Process Optimizer** | Workflow complexity scoring; bottleneck, cycle and dead-end detection; Confluence process documentation |

Twelve knowledge files capture Atlassian administration expertise:

- the configuration object model and the permission model
- enterprise workflow patterns and JQL recipes
- the JSM SLA model
- ScriptRunner and EazyBI patterns
- migration paths and plugin compatibility
- thirty configuration anti-patterns, each with detection queries and remediation

### Governed Hand-offs from Author

- **Issues:** Author hands each story to Reeve as a change request. Reeve renders the description in Atlassian Document Format, with acceptance criteria and business value as structured content, and sets the priority. It sends a parent only when the parent is a valid issue key. It also records a delete recipe, so a rollback removes the created issue through the governed client.
- **Field pre-flight:** before any approval is recorded or token minted, Reeve reads the tenant's field configuration. If the configured story-points field doesn't exist or isn't on the create screen, it refuses and names the field, and nothing is sent.
- **One Confluence page per PRD:** pages are published idempotently by space and title. An update replaces the page in place as the next version, with a recipe that restores the previous body. The write lock is checked before even the lookup, so a locked fleet makes no call at all.

The full chain runs end to end in a scripted QA harness: Chancery PRD, then Author epic tree, then Reeve-governed issues and page, then rollback. The harness uses a recording mock Jira that enforces Jira's document-format and parent rules.

### Deployment

The same binary runs hosted, on-premises connected, or air-gapped with local models. Model calls go through Claude Code passthrough by default, with no API key. The audit-by-construction design is mapped to SOC 2 audit-trail and access-control expectations and to the EU AI Act's transparency and human-oversight requirements.

---

## 32. Author &mdash; Story and Epic Coaching

Author drafts epics and user stories and refuses to ship any that fail its deterministic quality gates. The model generates; pure-Rust code grades and refuses, with no model in the grading loop. Author compiles a Chancery PRD into a gated epic tree and sends it to Jira only through Reeve's governed chain. Every external write is locked by default.

### The Grading Stack

| Layer | What it enforces |
|:--|:--|
| **INVEST scorer** | Six criteria, each scored 0&ndash;1 with its own rationale. A pass needs a composite of at least 0.75 and no criterion below 0.5. The Valuable criterion grades how measurable the value is: full credit for "currently X, target Y", less for "from X to Y", percentages and per-unit savings, least for a bare "improve" |
| **Definition of Ready (7 checks)** | Outcome-shaped title, problem captured, at least three distinct testable acceptance criteria, measurable business value, an estimate, dependencies declared explicitly (an empty list is valid, silence is not), parent link |
| **15 anti-pattern detectors** | vague_acceptance, testable_in_words_only, no_outcome_link, epic_too_big, hidden_dependencies, orphan_story, story_too_big, ac_count_wrong, business_value_vague, dependency_overload, implementation_lockin, story_not_story, action_without_outcome, too_many_actors, description_redundant |
| **Shared rubric** | A 20-item Definition-of-Ready rubric and seven cognitive-bias detectors, part of the single authoring engine Steward also uses |
| **Gold signatures** | Studying an exemplar story saves its profile, and later scores flag close matches to the operator's own bar |
| **Adaptive tuning** | When the operator repeatedly forces past a detector, its soft penalty decays. The hard refusal on Critical and High findings never moves |

Export refuses a story that fails INVEST, fails any DoR check, or carries a high or critical finding. A forced export warns and records the override. Calibration tests against a pinned benchmark corpus run with the test suite, so a scoring regression fails the build.

### Epic Quality Gates

Epics start from an outcome: you cannot create one without stating its outcome, and adding a child requires a written reason why it is a separate story. Each gate returns a named result with cited evidence and a fix:

| Gate | Checks |
|:--|:--|
| **Outcome stated** | A solution restated as the goal fails, and the result cites the offending word |
| **Measurable done** | The outcome is measurable enough to pass INVEST's Valuable check |
| **Children decompose the parent** | A coverage matrix from epic intent to children: intent no child covers is a gap, a child that covers none of the intent is scope creep, and an epic with no children is a lump |
| **Dependencies, non-goals, why-now, split justification** | Each must be stated |
| **Goal-registry link** | The epic ties to an outcome registered in Steward |

A set-level critique also catches horizontal slicing, duplicate outcomes and dependencies between sibling stories. Children of an epic that fails a hard gate do not ship.

### PRD → Epic Compiler

A deterministic compiler reads all thirteen sections of a Chancery PRD and maps them onto the gates above:

- Objectives become sub-epics. Key results become the stated outcome, with baseline, target, direction, cadence and owner carried as structured data.
- Counter-metrics and rollout gates become registry entries of their own kinds.
- User stories become children with their Given/When/Then criteria, and each story's business value names the key result it moves.
- Every functional requirement attaches to the story it serves. One that serves no story is reported as an orphan; it is never turned into an invented story.
- Out-of-scope and won't-have items become non-goals. Risks phrased as dependencies become declared dependencies.
- Estimates are never invented, and the PRD's SHA-384 provenance travels with the tree.

### Governed Hand-off to Jira

`author epic handoff` refuses on any hard gate, then works through Reeve:

1. When a Confluence space is given, it publishes the PRD as one page first, and refuses the whole run if the PRD is missing.
2. It creates one Jira Epic per objective.
3. It creates each story under the epic key that Jira returned.

Unready stories are skipped and named, never sent thin. A refinement mode admits stories whose only gap is an estimate and labels them for planning. Every created issue carries a rollback recipe in Reeve's audit log. Storing the returned keys gives a chain of custody from PRD to epic to story to Jira issue. Both write paths stay locked until explicitly enabled, and credentials are redacted from all error output.

### Generation and Surfaces

- **Three model backends:** Claude Code passthrough first, then local Ollama, then a keyword skeleton that produces structurally valid drafts with no model at all. Author never blocks on the network.
- **Grader-aware generation:** the drafting prompt encodes every detector rule and gate, and drafts repair themselves automatically before they are shown.
- **Nine domain packs:** legal, healthcare, fintech, federal and AI products, plus packs for Verity, Steward, Reeve and Author itself. Author picks the pack from the seed text.
- **Read the team:** scan an existing backlog (a file or live JQL) for structurally broken stories and rewrite the worst ones. Other tools include a five-persona refinement council, story study, draft diff and a watch daemon.
- **Three surfaces on one store:** the CLI (JSON on every command), a stdio MCP server exposing four deterministic tools (score, scan, study, council review) with no model and no network, and an axum web UI.

---


<div align="center">

# Field Tools

*What an undocumented estate actually contains, and what a codebase needs tested &mdash; established from evidence, not from the README.*

</div>

<br>

---

## 33. DayZero &mdash; Evidence-Graded Estate Comprehension

**Point it at a set of git repositories and it builds one graded, provenance-stamped model of what is actually there, then renders that model as web reports, a queryable store and an MCP server.**

DayZero is for anyone handed an estate with no reliable documentation, such as a consultant, an acquirer's diligence team or a new CTO. Its governing rule is that **every claim carries an evidence grade, and nothing unchecked is ever presented as a result.** A claim it cannot back is shown as UNCHECKED, out loud, every time. It never becomes a quiet zero or an empty list that reads as a clean result.

### Twelve Survey Lanes, One Model

Each repository passes through twelve survey lanes: git history, dependencies, topology, infrastructure, delivery/CI, domain and API, tests, AI context, secrets posture, docs and prose, structure (tree-sitter imports, symbols and call edges), and agent inventory (MCP servers, A2A cards, agent tools and models). The output is a content-addressed dossier per repository, rolled up into one company model. The scanner is the only writer, and every page, query and MCP answer reads from that store. **A view reads a fact; it never produces one.** Each lane reports EVIDENCED, PARTIAL, UNCHECKED or FAILED. A partial lane names the cap it hit and the setting that lifts it, and reports its figures as a floor, not a total.

### The Evidence Model

| Mechanism | What it enforces |
|:--|:--|
| **Four query states** | EVIDENCED, NOTHING-FOUND, PARTIAL and UNCHECKED, enforced at the type boundary. Reading the rows of an UNCHECKED result throws, and serialization emits `null`, never `[]` |
| **Five confidence grades** | PROVEN > STATIC > INFERRED > CLAIMED > UNKNOWN, combined downward so the weakest input wins. PROVEN is reserved for something observed running, and a build guard refuses any PROVEN grade on a surface that executes nothing |
| **Five-step provenance chain** | Every claim on every page opens to *claim → model node → lane → file:line excerpt read at render time → commit*. A claim missing a step renders hatched and names the missing step |
| **Absence names its denominator** | "Looked and did not find it" is only stated over the set actually searched, and the sentence names that set |
| **Staleness relations** | A page may not be older than the code that rendered it or describe a model the store no longer holds, and the store must have been built by the current lane code. Content addressing makes these relations checkable |

### The Security Read

- **Routes and their guards.** Every HTTP route the parsers can see (NestJS, Express-style, Next.js app and pages routers, JAX-RS) is joined to the guard on its method, its class or a global binding. Conventionally public paths are counted separately. *Absence of a decorator is not absence of a check*, and the page says where such a check usually lives.
- **Secrets across every repository.** Token shapes, private-key blocks and passwords inside connection strings are found, with test trees graded lower. Paths, kinds and counts are stored; a value never is.
- **Governance the estate carries.** CODEOWNERS is read as structure: an empty file is distinguished from a missing one. The scan also reads the SECURITY.md disclosure route, dependency updaters, secret scanners and pre-commit hooks. Each becomes evidence for a control theme, or a named gap.
- **Agents.** Declared MCP servers and agent cards are inventoried with their transport, host and credential *names*. Modules that combine an HTTP client with filesystem or process access are listed as a co-occurrence of capabilities.
- **Ship verdict.** Any critical finding gives DO NOT SHIP and any high finding gives SHIP CONTINGENT. Thin coverage gives INCONCLUSIVE, never SHIP. A ranked "first hour" list gives the twenty leads to walk first, each with a file to open and a question to answer.

### What It Delivers

The output is a fixed-scope assessment of a named set of repositories, delivered as self-contained HTML with no server, no external assets and no live event handlers, so every page opens offline. The documents are an executive one-screen, a day-zero brief, the master narrative report, a risk board, operations and DevOps training, outside-facing contracts (HTTP, events, CLI, errors, config and agent interfaces), and an **auditor pack**. The auditor pack carries a manifest holding a SHA-256 over every file plus a root checksum. It never computes a score over control states, and every control marked not-applicable carries a written reason and the name of whoever scoped it out. An appendix maps code evidence to SOC 2, ISO 27001 and GDPR control themes and adds onboarding, C4/ER/deployment diagrams, a module graph and test-to-code verification. Conditional pages appear when their input exists: archaeology, change intelligence, contract drift against a baseline, application training from Gherkin, and architecture fitness rules. A structured query layer and a read-only investigator that cites file:line answer follow-up questions.

### Securing the Tool Itself

- **No secret values are read.** File-reading tools refuse sensitive paths (.env files, private keys, Terraform state) by name, before checking whether the file exists, and symlinks cannot rename their way past. Excerpts withhold values, and a test battery fails any rendered page that carries a credential shape. Contributor emails are pseudonymized at rest by default.
- **The MCP server is read-only and pinned to a single tenant.** It uses realpath guards and caps on every read, listing and grep; it refuses runaway grep patterns before they run and puts a deadline on every search. A governed bundle compiled by **Charlotte** adds Castellan agent authentication, scope enforcement and a kill switch. It labels repository content as *data, never instructions*: instruction-shaped text in a scanned file is reported as a finding about that file.
- **Sandboxed execution or none.** The only path to PROVEN is a sandboxed runner. It works on a copy of the source, as an unprivileged user, with a read-only root, all capabilities dropped, no-new-privileges, and memory, CPU and process limits. It has no host code path; if containment cannot be guaranteed, it refuses.
- **Clean retirement.** Ending an engagement enumerates every location holding that client's data before anything is removed.

### Run on Public Estates

DayZero has been run end to end on open-source estates: **Cal.com** (the reference estate), **Keycloak** (Java, JAX-RS), **NATS** (the nats-io estate across Go, C#, Java, TypeScript, C, Python and Rust) and **Pallets/Flask** (Flask, Werkzeug, Jinja, Click). On Cal.com, for example, the onboarding page reports that the estate's own READMEs declare its Docker repository archived and its docs repository obsolete, quoting the line and commit for each. Anyone can clone the repositories and check the same lines.

<div align="center">

`12 Survey Lanes` · `5-Step Provenance Chain` · `UNCHECKED Out Loud` · `Read-Only MCP Server` · `Offline HTML Deliverables`

</div>

<br>

---

## 34. Stratum &mdash; Architecture Extraction, Test Generation & Quality Gates

**A unified toolkit that extracts architecture from a codebase, generates unit tests, API tests and documentation from it, and validates everything through deterministic quality gates before handoff.**

Static analysis uses tree-sitter for Python, TypeScript, JavaScript, Go, Rust and Java, plus Cython. Generation runs on Claude with prompts compiled by **Charlotte**. The gates themselves make no model calls, so their verdicts are reproducible, and Stratum never auto-fixes: it finds problems and people decide.

### The Pipeline

| Stage | Failure policy | What it does |
|:--|:--|:--|
| **Extract** | Fatal | Tree-sitter parsing (Python, Cython, TypeScript, JavaScript, Go, Rust, Java), with logged regex fallbacks, plus Claude-driven synthesis into an architecture export: classes, functions, endpoints, workflows, call chains and cross-cutting concerns. Extraction quality is graded by how much was parsed structurally |
| **Unit tests** | Required | Generates pytest, Jest, JUnit and Go tests, runs them, and feeds failures back through a fix loop |
| **API tests** | Required | Contract, boundary, workflow and regression layers, rendered for pytest, Jest, Postman and REST Assured |
| **Docs** | Required | Markdown, HTML and PDF documentation, with analyzers for decision archaeology, data flow, change impact and onboarding, and document checks for accuracy, coverage, freshness, readability and links |
| **Quality gates** | Optional | The seven gates below |
| **Transparency** | Optional | A report of everything the automation could not handle |

### Seven Deterministic Gates

| Gate | What it validates |
|:--|:--|
| **Test-quality rules** | Hard gate on generated tests: the code under test is invoked; assertions test outputs, not inputs; no swallowed exceptions; every mock is verified; error paths are tested; no tautologies; no shared mutable state between tests |
| **Security scan** | CWE-mapped detectors for SQL, command and NoSQL injection, XSS, broken authentication and authorization, data exposure, hard-coded secrets, misconfiguration, unsafe deserialization, XXE, path traversal, insecure randomness, CSRF and race conditions. It generates exploit tests and remediation guidance |
| **Mutation testing** | Mutates source (arithmetic, comparison, logical, constant, return value, boundary, negation, exception removal) to prove the tests catch the change. Subprocesses run without a shell |
| **Flaky-test detection** | Finds and quarantines non-deterministic tests |
| **Quality-rules harvest** | Draws test-quality rules from external linters and analyzers into the generation prompts |
| **AI code review** | Production-readiness verdict of PASS, CONDITIONAL PASS or FAIL. It checks dependencies in three tiers (recognized package, *hallucination risk*, unverifiable) and applies a production-readiness checklist |
| **Intent verification** | Maps a specification's requirements to code and detects AI failure patterns: silent correctness, logic errors, error-handling gaps, hallucinated APIs, over-engineering, intent drift, missing guardrails and dead code |

A standalone secrets scanner works in two passes, first named patterns and then high-entropy strings, and emits SARIF. A single audit command runs every gate against configurable thresholds (maximum security severity, minimum mutation score, maximum flaky tests, maximum review verdict, minimum intent coverage) and produces one dashboard.

### Reporting What Automation Could Not Handle

A transparency tracker records every case the pipeline could not handle cleanly, such as an unrecognized boundary, an ambiguous mocking decision, a circular dependency, a complexity limit or an unsupported pattern. It reports them in a technical and an executive report. Extraction gaps are recorded, never swallowed, so a generated test suite arrives with an honest account of what it does not cover.

### Prompts, Models and Handoff

- **Instructions separated from data.** Every LLM-facing prompt is compiled by Charlotte, so the system prompt carries the instructions, domain knowledge, guardrails and evaluation checklists. The user message carries only data (function source, parameters, error output).
- **Cost-aware model routing.** Summarization goes to an economy model, standard generation to a mid-tier model, and complex generation or late fix retries to the premium model. Cost is tracked per stage.
- **Change-aware testing.** Named baselines and function-level diffs drive targeted re-testing. A risk score combining complexity, change frequency, recency, centrality, coverage and defect history decides what to test first.
- **Handoff.** The output is an HTML handoff dashboard, a software design document, generated CI configuration for GitHub Actions and GitLab CI, a GitHub Action, and badges.

<div align="center">

`Tree-sitter Extraction` · `7 Deterministic Gates` · `CWE-Mapped Security Scan` · `Charlotte-Compiled Prompts` · `No Auto-Fix`

</div>

---

<br>

---

## How They Connect

Every system is standalone. These are the paths wired between them today.

```mermaid
flowchart LR
    CI("Citadel<br/>compiles policy") --> SE("Seneschal<br/>default-deny gate")
    CI --> TE("Tessera<br/>whole-chain conformance")
    SE --> KB("KILLBOX<br/>block at the door ·<br/>refuse on the wire")
    TE --> KB
    SE -- telemetry --> VE("Vigil-Edge<br/>drift")
    RE("Recon<br/>agents you did not build") -- reconstructed spec --> CA("Castellan<br/>governed agents")
    CH("Charlotte<br/>context + MCP") --> DZ("DayZero · Stratum<br/>governed bundles + prompts")
    AU("Augur<br/>CoE catalogs") --> CI
    AU --> CA
    AU --> CH
    CHA("Chancery<br/>Architect mode") -- validated at design time --> CA
    CHA --> CH
    FO("Foreman<br/>independent supervisor") -- detonation verdicts --> CI
    FO -- cgroup containment --> AM("Ambit<br/>governed assistant")

    classDef s fill:#0F172A,stroke:#7C3AED,stroke-width:2px,color:#E2E8F0
    class CI,SE,TE,KB,VE,RE,CA,CH,DZ,AU,CHA,FO,AM s
```

### The Loops

| Loop | Path |
|:--|:--|
| **Supervision** | Agent or MCP server &rarr; Foreman (kernel sandbox, budgets inside the policy boundary, evidence-judged progress, verifier-decided completion, wave barrier) &rarr; verdict bound to the chain head &rarr; offline chain check for the auditor |
| **Detection &amp; response** | Agent action &rarr; Seneschal (block at the door) &rarr; Tessera (score the whole chain; at the Sovereign tier, refuse the rest of the chain) &rarr; one sealed, content-blind record of both decisions on KILLBOX's signed evidence spine |
| **Conversion** | Claude Code product &rarr; Postern (read, triage, plan, build, add controls, verify against a recording of the original, sign) &rarr; customer-owned system and signed evidence for their auditor |
| **Customer environment** | Operator skill IP &rarr; Legation signed, measured bag and per-task mandates &rarr; tools beside the customer's data &rarr; structure-only projection through a closed, fail-shut schema &rarr; operator. Hydra classifies every payload that leaves |
| **Agent-to-agent** | Agent A &rarr; Drawbridge (both sides' policy gates, authenticated envelope, hash-chained crossing log, replay protection) &rarr; Agent B |
| **Inbound audit** | Third-party agent artifacts &rarr; Recon (reconstruct the governance contract, sealed verdict) &rarr; reconstructed spec fed back into Castellan for a governed rebuild |
| **Product** | Chancery (discover) &rarr; Author (write) &rarr; governed hand-off through Reeve &rarr; Jira &rarr; Verity + Steward (read) |

---

<br>

<div align="center">

## Let's Talk

</div>

If your team is shipping AI agents into an environment that cannot tolerate a mistake and needs them **contained, enforced, attested and audited** &mdash; not hand-assembled and hoped for &mdash; I built the platform that does it.

**Open to:** AI Security Architect, Forward Deployed and Field CTO, and Principal / Chief Architect roles in regulated-industry, federal and defense-tier AI. Strongest fit where one person must own the *whole stack* &mdash; compilers, runtime enforcement, detection, governed transport, evidence and the customer-facing surface &mdash; rather than one layer in isolation.

> **Domain depth:** AI threat modeling · agent runtime security · MCP and A2A security · agent and MCP containment · agent identity · prompt-injection and tool-poisoning defense · runtime attestation and cryptographic evidence · post-quantum cryptography (CNSA 2.0, ML-DSA) · defense and federal compliance (FedRAMP, DoD IL4/IL5, CMMC, CNSSP-15, STIG) · OSCAL and ATO evidence automation · pre-deployment security audit · sovereign and air-gapped deployment · AI Center-of-Excellence advisory

<div align="center">

<br>

**Tim Wolfe** · Los Altos, CA

[rtwolfe@gmail.com](mailto:rtwolfe@gmail.com) · [LinkedIn](https://linkedin.com/in/timwolfe) · [Portfolio overview](README.md)

<br>

*Co-CEO, Interlocutor · 20+ years enterprise infrastructure · 2 IPOs · 5 acquisitions · Salesforce · Oracle · U.S. Air Force*

</div>
