# AvalonWave Software `.github` repository

Welcome to the organization-wide `.github` repository of [AvalonWave Software](https://avalonwavesoftware.com). It doesn't hold the source code of any one product. It holds the shared files GitHub uses across our organization, and this README explains what those files are, who we are, how we build software, and how you can contribute, including with AI.

## What's in this repository

- [`profile/README.md`](profile/README.md) is the public organization profile shown on [github.com/AvalonWaveSoftware](https://github.com/AvalonWaveSoftware). It's the short, light version of who we are and what we build.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) is our contributing guide. GitHub uses it as the default contributing guide for any organization repository that doesn't have its own. Its [AI-assisted contributions](CONTRIBUTING.md#ai-assisted-contributions) section explains our standards, what we ask of AI-assisted work, and what gets a pull request accepted.
- [`AGENTS.md`](AGENTS.md) is the Agent Pipeline Index. It maps each stage of our six-stage pipeline to its role card and defines the mandatory Stage 1 Scope Contract gate rule.
- [`agents/`](agents/) contains the modular rule and role cards loaded by stage: [`agents/core.md`](agents/core.md) (shared rules loaded for every stage) and the stage-specific role cards ([`00-lead.md`](agents/00-lead.md), [`01-arch.md`](agents/01-arch.md), [`02-impl.md`](agents/02-impl.md), [`03-sec.md`](agents/03-sec.md), [`04-qa.md`](agents/04-qa.md), and [`05-docs.md`](agents/05-docs.md)). Each stage loads **only** `agents/core.md` plus its single active role card.
- This `README.md` is only for this repository.

The projects themselves live in their own repositories, listed below.

## Who we are and what we build

AvalonWave Software makes hobbyist software: a lean Linux desktop, a hardened network reconnaissance MCP server, offline CAD, desktop configs, and a game on the side. Here's where each public project stands today.

### [AvalonOS](https://github.com/AvalonWaveSoftware/AvalonOS)

AvalonOS is our lean desktop Linux distribution, built around practical security that is on by default and hardened to a tailored **CIS Red Hat Enterprise Linux 10 Level 2 Workstation** profile. It's built on **Fedora 44**, so you can rely on Fedora packages. The session is **Wayland-only** and uses the **niri** compositor with scrollable tiling, and its default keybindings are set up i3-style for people coming from i3.

Current release: [v0.4.6](https://github.com/AvalonWaveSoftware/AvalonOS/releases/tag/v0.4.6).

### [netrecon-mcp](https://github.com/AvalonWaveSoftware/netrecon-mcp)

`netrecon-mcp` is a hardened, read-only network reconnaissance Model Context Protocol (MCP) server built on a digest-pinned **Fedora 44** container using GPG-verified Fedora RPM packages. It exposes six strictly bounded tools (`ping`, `nmap_scan`, `dig_lookup`, `whois_lookup`, `http_check`, and `tracepath`) with untrusted-output tagging. Intended for authorized, internal use only unless you hold an Nmap OEM license (BSD-3-Clause covers only `netrecon-mcp`'s own code). No tagged releases yet.

### [Avalon CAD](https://github.com/AvalonWaveSoftware/Avalon-CAD)

Avalon CAD is offline CAD for dimensioned, 3D-printable parts. It runs on Android phones and tablets, on Linux and on Apple-silicon Macs, exports STL and 3MF files, and has no accounts or servers.

Latest release: [v3.0.0](https://github.com/AvalonWaveSoftware/Avalon-CAD/releases/tag/v3.0.0). **Development of Avalon CAD is currently paused.**

### [Platform-Game](https://github.com/AvalonWaveSoftware/Platform-Game)

Platform-Game is Kable's first game. The [FirstGame](https://github.com/AvalonWaveSoftware/Platform-Game/releases/tag/FirstGame) release is on GitHub.

### [AW-Niri-I3](https://github.com/AvalonWaveSoftware/AW-Niri-I3)

AW-Niri-I3 holds a standalone Fedora niri desktop configuration and install script with i3-style keybindings.

## How we work

Our software is developed by a modular, six-stage AI agent pipeline indexed in [`AGENTS.md`](AGENTS.md). Every stage loads [`agents/core.md`](agents/core.md) plus only its own role card:

- **Stage 0 / All — Team Lead (Orchestrator)** ([`agents/00-lead.md`](agents/00-lead.md)): enforces stage gates, strict `allowed_paths` diff containment, minimum-context handoffs, evidence corroboration, and bounded remediation.
- **Stage 1 — Architect** ([`agents/01-arch.md`](agents/01-arch.md)): defines the smallest safe change, delta threat model, and Scope Contract (`SDLC Stage`, `allowed_paths`, `forbidden_paths`, `allow_new_deps`, `non_goals`, `acceptance_criteria`) for human sign-off.
- **Stage 2 — Implementer** ([`agents/02-impl.md`](agents/02-impl.md)): implements strictly within `allowed_paths`, runs developer checks, and freezes a Candidate Build (exact commit SHA / artifact hash).
- **Stage 3 — Security Reviewer** ([`agents/03-sec.md`](agents/03-sec.md)): audits the frozen Candidate Build in a fresh context (without Implementer reasoning) for scope compliance, security weaknesses, and static/secret scan findings.
- **Stage 4 — QA Engineer** ([`agents/04-qa.md`](agents/04-qa.md)): tests the frozen Candidate Build in a fresh context as untrusted, verifying `acceptance_criteria` traceability alongside functional, negative/boundary, and regression checks.
- **Stages 5–6 — Technical Writer & Handoff Coordinator** ([`agents/05-docs.md`](agents/05-docs.md)): updates in-scope docs strictly from the Final Verified Build and produces the Stage 6 handoff summary for human Approvers.

A human Approver sits above the team. **No Stage 2 delegation or file modification is permitted until the human Approver explicitly approves the Stage 1 Scope Contract**, and nothing is pushed, merged to protected branches, or released without human authorization.

Verification is bounded and independent: Critical or High findings force a return to Stage 2 (capped at **3 remediation cycles**, then escalated as `Blocked`), and any fix requires re-verification on the updated frozen build before the Stage 6 handoff.

## Our standards

We include our federal (NIST) standards, the SEI CERT coding standards, and MITRE CWE for uniformity, and everything is evaluated against them. Our team and its AI agents follow these standards in our development pipeline:

- **Federal (NIST):** NIST SP 800-160 Vol. 1 Rev. 1 (Engineering Trustworthy Secure Systems), NIST SSDF (SP 800-218, v1.1), NIST CSF 2.0, NIST SP 800-53 Rev. 5 (Release 5.2.0), NIST SP 800-53A Rev. 5 (Release 5.2.0), NISTIR 8397 (2021), the NIST Cryptographic & Authentication Standards (FIPS 140-3, SP 800-57 Part 1 Rev. 5, SP 800-131A Rev. 2, SP 800-52 Rev. 2, and SP 800-63B-4), NIST SP 800-161 Rev. 1, and NIST SP 800-193.
- **SEI CERT:** the SEI CERT Coding Standards.
- **MITRE CWE:** the MITRE Common Weakness Enumeration (CWE).

The full table, with a line on what each standard covers, is in [CONTRIBUTING.md](CONTRIBUTING.md#standards-our-ai-agent-team-follows).

## Contributing, including with AI

**We're pro-AI contributions.** If your code was written with an AI coding tool, assistant or agent, you're welcome here. We assume you used AI, so we don't require a personal review of AI output. As we like to put it: "We'll have our AI Slop review your AI's Slop."

What matters is how the code is made. The pipeline that produces your change needs to follow the same standards our AI agent team follows. Our contribution standards apply to every contribution, human or AI. Here's how to contribute:

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md), and configure your AI coding agent and subagents using [`AGENTS.md`](AGENTS.md) and [`agents/`](agents/). Each stage loads **only** [`agents/core.md`](agents/core.md) plus its single active role card—do not load cross-stage cards.
2. Follow [How your AI pipeline needs to follow these standards](CONTRIBUTING.md#how-your-ai-pipeline-needs-to-follow-these-standards), get human approval on the Stage 1 Scope Contract before modifying files, and include the Stage 6 handoff summary ([`agents/05-docs.md`](agents/05-docs.md)) and [AI & Subagent Contribution Checklist](CONTRIBUTING.md#ai--subagent-contribution-checklist) in your pull request.
3. Complete the fresh-context Stage 3 Security Review and Stage 4 QA verification on a frozen Candidate Build, with bounded remediation (up to 3 cycles for Critical/High findings) and re-verification after any fix, before you open the pull request.
4. Open the pull request on the relevant project repository.

**What gets a pull request accepted.** Our review decides. "We don't mind cleaning up some of your slop, if it's within reasonable quantity." In practice, a contribution is ready for human review and acceptable when:

- **Zero Critical or High findings** remain open.
- **Medium and Low findings** are resolved in remediation, or only a minimal number remain, explicitly documented with rationale, without compromising security boundaries. What counts as acceptable is up to the maintainers.
- **All required Verification Gates and Post-Remediation Re-Verification passes** ran on the Final Verified Build with traceable evidence.

Maintainers enforce these standards, and exceptions or deviations are allowed at the maintainers' discretion, decided case by case. To ask for one, request it in the pull request, citing the exact rule or standard, technical justification, and any compensating controls. Details are in [Enforcement and exceptions](CONTRIBUTING.md#enforcement-and-exceptions).

## Help

For questions or bugs, open an issue on the relevant repository. More about our work lives at [avalonwavesoftware.com](https://avalonwavesoftware.com).
