<p align="center"><img src="assets/banner.png" alt="Tim Wolfe. Governed AI Systems for Regulated Environments. Co-CEO and architect, Interlocutor, LLC" width="100%"></p>

<p align="center">
<a href="README.md"><b>Portfolio overview</b></a> &nbsp;·&nbsp;
<a href="https://rtwolfe.github.io/portfolio/stronghold/"><b>See Stronghold</b></a> &nbsp;·&nbsp;
<a href="https://linkedin.com/in/timwolfe"><b>LinkedIn</b></a>
</p>

# How the pieces fit

Every team that ships AI agents meets the same questions at the first security review. What is this agent allowed to do? What happens when it tries something else? How do you stop it? How do you prove that all of it held?

Stronghold answers each question with a separate program. This page follows one agent from the idea to the audit, and says what each program is for.

## 1. Decide what to build

| | The question it answers |
|:--|:--|
| **Chancery** | Should this be built at all? It asks who has the problem and what it costs them today, settles how success is measured, and ends in a written product plan. |
| **Citadel** | What are the right parts? It breaks the plan into agents and tool servers, sets how much freedom each one gets, and writes the rules of the chosen standard into every part. |
| **Augur** | Which AI model fits the job? It recommends one and shows the evidence. |

**Why it matters.** Most failed AI projects were the wrong project, or five agents where one would do. A person approves the plan at three gates before the building starts.

## 2. Build it

| | What comes out |
|:--|:--|
| **Castellan** | The agent, as one compiled Rust program with its rules inside. |
| **Charlotte** | The tool servers an agent uses. Each checks who is calling, and will not start if one of its tools has been changed. |
| **Catechist** | Single prompts and small agents, with a record of why each part is there. |

**Why it matters.** Rules in a settings file can be edited, and rules in a prompt can be ignored. Here they are part of the program.

## 3. Attack it before anyone relies on it

| | What it checks |
|:--|:--|
| **Recon** | Reads the code of an agent you did not build, and maps its tools, permissions and data access. |
| **Aegis** | Audits an agent before it ships, against the OWASP Top 10 for Agentic Applications, and shows the evidence for its verdict. |
| **Foreman** | Runs an untrusted agent sealed off, and compares what it declared with what it did. |

**Why it matters.** A demo shows what an agent does when everybody is polite. These show what it does with forged orders, swapped tools and hidden instructions.

## 4. Guard it while it works

| | Its job |
|:--|:--|
| **Seneschal** | Checks each call to a tool server against the rules, and can refuse it. Its decisions are made by ordinary code, with no AI model involved. |
| **Herald** | Holds a risky action until a person says yes or no. |
| **Vigil** | Shows a person what the agents are doing, with a Kill button. |
| **KILLBOX** | Blocks a dangerous action, and spots one that is building up over several steps. |
| **Hydra** | Sends each request to the right AI model, and controls what data may leave. |
| **Drawbridge** | Carries governed messages between agents in different organizations. |

**Why it matters.** An agent should not police itself. The programs that can stop it are separate from it.

**Away from the office,** remote sites carry signed rules with them and keep working with no internet. A site can make a rule stricter, never looser.

## 5. Prove it

| | What an auditor gets |
|:--|:--|
| **Chronicle** | A signed record of what happened, mapped to compliance controls. |
| **Argus** | AI tools and agents checked against the rules of 17 standards. |
| **Ordinance** | Policies and the controls that satisfy them, written together, and CMMC Level 2 mock assessments. |
| **Assay** | Help for a consultant who reviews a company for CMMC Level 2. |

**Why it matters.** "Trust us" does not pass an audit. Evidence that somebody else can check does.

## What came out of it

**Foreman** supervises AI agents that other people built. Its record of what an agent did comes from the operating system, never from the agent's own word. It stops the run at the policy's limits, and an auditor can check the signed verdict offline.

**Postern** takes a product built inside Claude Code and turns it into a system the customer owns, with the sign-in, audit, monitoring, backup and recovery a business buyer asks for. The new system is compared with recordings of the original before Postern will sign.

**Cutout** sends files directly between two people over a post-quantum encrypted channel. There is no account to open, and no service ever holds a key or a copy.

**Verity** and **Steward** read the tools a team already works in. Verity shows project managers what is going wrong. Steward shows product owners the state of their plans.

## How I work

- **Product first.** The first question is whether it should be built.
- **Rules before code.** The standard is chosen on day one, never added at the end.
- **A person keeps the last word.** Risky actions wait for a yes, and Stop means stop.
- **Rust where a mistake would hurt.** Agents and tool servers ship as compiled programs.
- **Tested against the real thing.** Programs are run against each other, attacked and cut off in the middle of a job, not only checked on paper.

The legal side is built with it. My co-CEO, Jenifer McIntosh, is a privacy, compliance and IP lawyer (CIPP/US).

I am glad to go deeper in conversation: **[LinkedIn](https://linkedin.com/in/timwolfe)**.
