# AvalonWave Software `.github` repository

Welcome to the organization-wide `.github` repository of [AvalonWave Software](https://avalonwavesoftware.com). It doesn't hold the source code of any one product. It holds the shared files GitHub uses across our organization, and this README explains what those files are, who we are, how we build software, and how you can contribute, including with AI.

## What's in this repository

- [`profile/README.md`](profile/README.md) is the public organization profile shown on [github.com/AvalonWaveSoftware](https://github.com/AvalonWaveSoftware). It's the short, light version of who we are and what we build.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) is our contributing guide. GitHub uses it as the default contributing guide for any organization repository that doesn't have its own. Its [AI-assisted contributions](CONTRIBUTING.md#ai-assisted-contributions) section explains our standards, what we ask of AI-assisted work, and what gets a pull request accepted.
- [`AGENTS.md`](AGENTS.md) is the Secure Engineering & Contribution Standard (Agent & Subagent Prompt), written as the governing standard for an AI coding agent and its subagents to follow before contributing. Every contribution goes through security review and layered QA verification against these same standards.
- This `README.md` is only for this repository.

The projects themselves live in their own repositories, listed below.

## Who we are and what we build

AvalonWave Software makes hobbyist software: a lean Linux desktop, offline CAD, a compliance dashboard in the works, and a game on the side. Here's where each project stands today.

### [AvalonOS](https://github.com/AvalonWaveSoftware/AvalonOS)

AvalonOS is our lean desktop Linux distribution, built around practical security that is on by default. It's built on **Fedora 44**, so you can rely on Fedora packages. The session is **Wayland-only** and uses the **niri** compositor with scrollable tiling, and its default keybindings are set up i3-style for people coming from i3.

Current release: [v0.3.2](https://github.com/AvalonWaveSoftware/AvalonOS/releases/tag/v0.3.2).

### [Avalon CAD](https://github.com/AvalonWaveSoftware/Avalon-CAD)

Avalon CAD is offline CAD for dimensioned, 3D-printable parts. It runs on Android phones and tablets, on Linux and on Apple-silicon Macs, exports STL and 3MF files, and has no accounts or servers.

Latest release: [v3.0.0](https://github.com/AvalonWaveSoftware/Avalon-CAD/releases/tag/v3.0.0). **Development of Avalon CAD is currently paused.**

### [OpenSCAP Compliance Hub](https://github.com/AvalonWaveSoftware/Avalon-Scap-Compliance-Hub)

OpenSCAP Compliance Hub is a self-hostable, multi-tenant web dashboard for tracking Linux system compliance from OpenSCAP ARF XML files. It's in early development and has no releases yet.

### [Platform-Game](https://github.com/AvalonWaveSoftware/Platform-Game)

Platform-Game is Kable's first game. The [FirstGame](https://github.com/AvalonWaveSoftware/Platform-Game/releases/tag/FirstGame) release is on GitHub.

## How we work

Our software is developed by an AI agent team. Each agent has a stakeholder role:

- **Architecture and programming:** designs and builds the software.
- **Code security:** reviews code for security.
- **QA, commit and build:** tests the build, and commits and builds through the normal path.
- **Documentation and marketing:** writes and maintains the docs and the public-facing copy, such as this README.

A human owner sits above the team and approves releases. Nothing ships on an agent's say-so alone.

The release pipeline is deliberately short. On the final build, there is **one security review and one QA run**, and then the release goes out.

## Our standards

We include our federal (NIST) standards, the SEI CERT coding standards, and MITRE CWE for uniformity, and everything is evaluated against them. Our team and its AI agents follow these standards in our development pipeline:

- **Federal (NIST):** NIST SP 800-160 Vol. 1 Rev. 1 (Engineering Trustworthy Secure Systems), NIST SSDF (SP 800-218, v1.1), NIST CSF 2.0, NIST SP 800-53 Rev. 5 (Release 5.2.0), NIST SP 800-53A Rev. 5 (Release 5.2.0), NISTIR 8397 (2021), the NIST Cryptographic & Authentication Standards (FIPS 140-3, SP 800-57 Part 1 Rev. 5, SP 800-131A Rev. 2, SP 800-52 Rev. 2, and SP 800-63B-4), NIST SP 800-161 Rev. 1, and NIST SP 800-193.
- **SEI CERT:** the SEI CERT Coding Standards.
- **MITRE CWE:** the MITRE Common Weakness Enumeration (CWE).

The full table, with a line on what each standard covers, is in [CONTRIBUTING.md](CONTRIBUTING.md#standards-our-ai-agent-team-follows).

## Contributing, including with AI

**We're pro-AI contributions.** If your code was written with an AI coding tool, assistant or agent, you're welcome here. We assume you used AI, so we don't require a personal review of AI output. As we like to put it: "We'll have our AI Slop review your AI's Slop."

What matters is how the code is made. The pipeline that produces your change needs to follow the same standards our AI agent team follows. Our contribution standards apply to every contribution, human or AI. Here's how to contribute:

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md), and give [`AGENTS.md`](AGENTS.md) to your AI coding agent and its subagents as their governing standard.
2. Follow [How your AI pipeline needs to follow these standards](CONTRIBUTING.md#how-your-ai-pipeline-needs-to-follow-these-standards), and paste the [AI & Subagent Contribution Checklist](CONTRIBUTING.md#ai--subagent-contribution-checklist) and structured handoff into your pull request.
3. Complete the independent security review and layered QA verification on a frozen candidate build, with bounded remediation (up to 3 cycles) and post-remediation re-verification after any fix, before you open the pull request.
4. Open the pull request on the relevant project repository.

**What gets a pull request accepted.** Our review decides. "We don't mind cleaning up some of your slop, if it's within reasonable quantity." In practice, a contribution is ready for human review and acceptable when:

- **Zero Critical or High findings** remain open.
- **Medium and Low findings** are resolved in remediation, or only a minimal number remain, explicitly documented with rationale, without compromising security boundaries. What counts as acceptable is up to the maintainers.
- **All required Verification Gates and Post-Remediation Re-Verification passes** ran on the Final Verified Build with traceable evidence.

Maintainers enforce these standards, and exceptions or deviations are allowed at the maintainers' discretion, decided case by case. To ask for one, request it in the pull request, citing the exact rule or standard, technical justification, and any compensating controls. Details are in [Enforcement and exceptions](CONTRIBUTING.md#enforcement-and-exceptions).

## Help

For questions or bugs, open an issue on the relevant repository. More about our work lives at [avalonwavesoftware.com](https://avalonwavesoftware.com).
