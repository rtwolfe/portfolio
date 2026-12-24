<p align="center"><img src="assets/banner.png" alt="Tim Wolfe. Governed AI Systems for Regulated Environments. Architect and designer of Stronghold" width="100%"></p>

<p align="center">
<a href="https://rtwolfe.github.io/portfolio/stronghold/"><b>See Stronghold</b></a> &nbsp;·&nbsp;
<a href="PLATFORM-DETAIL.md"><b>How the pieces fit</b></a> &nbsp;·&nbsp;
<a href="https://linkedin.com/in/timwolfe"><b>LinkedIn</b></a>
</p>

I turn product ideas into AI agents that can work in places that cannot tolerate a mistake: defense, banking and healthcare. It starts with knowing what to build. The rules are built into the agent, code enforces them while it runs, and an auditor can check the record afterward.

## Stronghold

**The compliance factory for AI agents and MCP servers.** Stronghold is a toolset of my own making. It starts with the product. The tools work out what to build, design it, compile it and test it, then guard it while it works. Security is part of the design, never added later: name the standard, such as HIPAA, SOC 2 or FedRAMP, and its rules are built in from day one. From a product idea to a working beta, in weeks.

### The hard part is knowing what to build

- **Chancery argues with the idea.** It asks who has the problem and what it costs them today, settles how success is measured and what is left out on purpose, and catches wishful thinking such as sunk cost and scope creep. It can say no: some ideas should not be built.
- **Citadel breaks it into the right parts.** It asks "why not one agent?" before it adds a second, splits only for a reason, sets how much freedom each agent gets, and writes the rules of the chosen standard into every part.

The plan passes three gates, and a person opens each one. Only then does the building start. **Every product here started with these two.**

<a href="https://rtwolfe.github.io/portfolio/stronghold/"><img src="assets/stronghold.png" alt="The Stronghold factory: 26 applications and the connections between them, from the first idea to the products built on top" width="100%"></a>

<a href="https://rtwolfe.github.io/portfolio/stronghold/"><img src="assets/how-it-goes.png" alt="How it goes. Day 0, the idea: Chancery turns it into a written plan. Day 1, the design: Citadel breaks the plan into agents and MCP servers, with the rules of the chosen standard. Days 2 to 4, the build: Castellan compiles the agents and Charlotte the MCP servers, as finished Rust programs. Day 5, the proof: each agent is attacked on purpose, and the result is a signed test report. Week 2, the beta: it connects to real systems, Seneschal checks each call, a person approves the risky ones in Herald, and Vigil can stop it." width="100%"></a>

**"I need a HIPAA agent."** One compiled program that waits for a person's yes before it changes a patient record, and stops in the middle of a job when it is told to.

**"I need a HIPAA MCP server."** One compiled program that lets nobody in without a valid token, and will not start if one of its tools has been changed.

Ask for both, and they come out already connected. Then change one word: FedRAMP, PCI DSS, SOC 2, CMMC, GDPR.

**26 applications · 47 connections between them · 36,000+ automated tests**

**[Open the full Stronghold page](https://rtwolfe.github.io/portfolio/stronghold/)** or [download the PDF](Stronghold.pdf).

## Signature products

### Foreman

**AI agents shouldn't grade their own homework.** Foreman, the flagship, runs an agent under a fixed policy, records what it does from the operating system instead of from the agent, and stops it at the policy's limits. It was broken into pieces, built one piece at a time, then sent back through Stronghold again and again.

- **Tests before approval.** An untrusted agent or MCP server runs sealed off. Foreman compares what it declared with what it actually did.
- **Watches every release.** A new version is replayed against runs a person approved, and any new behavior is named.
- **Guards the tests.** When an AI writes a code change, Foreman looks for weakened tests. What it cannot prove safe goes to a person.
- **Proves it offline.** Each run is sealed with post-quantum signatures. An auditor checks it on their own machine, with no network.

### Postern

**Built in Claude Code. Owned by the customer. Tied to no AI vendor.** A product made of Claude Code skills, agents and MCP setups depends on Claude Code to run, and often stalls at the buyer's security review. Postern converts it into standalone MCP servers and agents that the customer owns.

- **Vendor-agnostic.** The new agents can run on Claude, OpenAI or a compatible service, or Amazon Bedrock.
- **Rebuilt, then compared.** The new system is checked against recordings of the original. Postern will not sign while any difference is unaccepted.
- **Ready for a business buyer.** Sign-in and access control, audit, change control, monitoring, backup and recovery.
- **Evidence included.** The customer gets a signed package mapped to the SOC 2 criteria, for their own auditor to review.

### Cutout

**Two computers. One file. Nothing in between can read it.** Cutout sends files between two people over a post-quantum encrypted channel. There is no account to open, and no service ever holds a key or a copy.

- **Built for the next generation of attacks.** Post-quantum and classical cryptography work together, so breaking one is not enough.
- **Past transfers stay private.** Every session uses fresh keys, so a key stolen later does not open old transfers.
- **You know who is on the other end.** Two people confirm each other once by reading eight words aloud.

## Compliance, built in

Pick a standard, or combine several and the strictest rule wins. Its rules decide what an agent may do, when a person must approve, and what goes on the record. They are set before the agent is ever built.

| Field | Standards |
|:--|:--|
| **Federal and defense** | FedRAMP Low, Moderate and High · DoD IL4 and IL5 · CMMC Levels 1, 2 and 3 |
| **Banking and finance** | PCI DSS 4.0.1 · SOX · GLBA · FFIEC · SR 11-7 · FINRA 2026 · MAS AI Risk · SEC 506(b) and 506(c) |
| **Artificial intelligence** | EU AI Act High-Risk and Limited Risk · NIST IR 8596 · ISO 42005 · Singapore IMDA |
| **Health, privacy and trust** | HIPAA · GDPR · SOC 2 Type II |

What that means for one agent:

- **HIPAA:** An agent may never access patient data without an authorized purpose and an audit trail. A person approves sending or changing patient data.
- **DoD IL5:** An agent may never send any data outside the air-gapped enclave. A person approves configuration changes.
- **PCI DSS:** An agent may never store full track data, CVV or PIN after authorization. A person approves payment processing and data export.
- **EU AI Act:** An agent may never make automated decisions with legal effect without human review. A person approves safety-critical decisions.

**Then it writes the evidence:** FedRAMP security plans in OSCAL, NIST 800-171 plans with the SPRS score, DISA STIG checklists, ISO 42001 assessments, reports for PCI DSS, GLBA, FFIEC and SOX, model cards for SR 11-7, and change control plans for medical AI.

## The rest of the platform

| Design and build | What it does |
|:--|:--|
| **Chancery** | Turns an idea into a written product plan |
| **Citadel** | Designs the agents, tool servers and rules |
| **Castellan** | Compiles the agent, with its rules inside |
| **Charlotte** | Compiles the tool servers an agent uses |
| **Catechist** | Designs single prompts and agents |
| **Augur** | Recommends which AI model to use, with evidence |

| Guard and stop | What it does |
|:--|:--|
| **Seneschal** | Checks tool server calls against the rules and can block them |
| **Herald** | Where a person approves or denies an action |
| **Vigil** | The control screen where a person watches agents and presses Kill |
| **KILLBOX** | Blocks a dangerous action and spots one that is building up |
| **Tessera** | Follows a task across tools and agents, and catches the chain where every single step looked legal |
| **Drawbridge** | Governed messages between agents in different organizations |

| Assess and prove | What it does |
|:--|:--|
| **Aegis** | Security audit of an agent before it ships |
| **Recon** | Reads the code of an agent you did not build and maps its tools and permissions |
| **Argus** | Checks AI tools and agents against the rules of 17 standards |
| **Chronicle** | Signs what happened while agents ran and maps it to compliance controls |
| **Ordinance** | Writes compliance programs, and runs CMMC Level 2 mock assessments |
| **Assay** | Helps a consultant review a company for CMMC Level 2 |

| Deliver | What it does |
|:--|:--|
| **Legation** | Built to run agents inside a customer's own network and keep raw data there |
| **Arsenal** | Hardened, read-only security tool servers, nearly all built to run with no internet |
| **Hydra** | Sends each request to the right AI model, and controls what data may leave |

| Run the product team | What it does |
|:--|:--|
| **Steward** | Shows product owners the state of their plans |
| **Verity** | Shows project managers what is going wrong, and forecasts the finish |
| **Author** | Grades and coaches stories and epics |
| **Reeve** | Makes approved changes in Jira and Confluence, and can roll them back |
| **DayZero** | Reads an undocumented set of codebases and maps what is really there |

**Measured on client engagements:** product plans went from two weeks to three days across eight products. Onboarding went from three weeks to a day-two brief across five engagements. Stories right the first time went from 60% to over 90%.

What each one is for, and how they work together: **[how the pieces fit](PLATFORM-DETAIL.md)**.

## About

I am an architect and designer, and I designed and wrote this platform. Engineers guessing at the law build controls that fail an audit. Legal policy that no system can enforce isn't governance. I build the two halves together.

Before this: more than 20 years running enterprise technology, two IPOs (Quinstreet and Responsys), five companies later acquired, senior roles at Salesforce and Oracle, and U.S. Air Force service on Minuteman missile systems.

**Los Altos, California** · [rtwolfe@gmail.com](mailto:rtwolfe@gmail.com) · [LinkedIn](https://linkedin.com/in/timwolfe)
