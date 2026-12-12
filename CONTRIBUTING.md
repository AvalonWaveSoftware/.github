# Contributing to AvalonWave Software

Thanks for contributing. This guide applies to every AvalonWave Software repository that doesn't have its own contributing guide. **Our contribution standards apply to every contribution, human or AI.** (That should be obvious, but... you know.)

The instructions for you or your AI coding agent, including the secure coding rules, the required scanners and the security note for each pull request, are in [`AGENTS.md`](AGENTS.md). Give that file to your AI coding agent as its instructions before you start.

## AI-assisted contributions

**We welcome AI-assisted contributions.** Using an AI coding tool, assistant or agent to help write code is fine, and encouraged.

What matters is how the code is made. The pipeline used to develop the software, meaning the tools, steps and checks that produce a change, needs to follow our standards. These are the stakeholder standards that our AI agent team follows in its own development pipeline. If you want to contribute AI-assisted code, your AI pipeline needs to follow them too.

The rules in [`AGENTS.md`](AGENTS.md) still apply to AI-assisted work, including its section "If you use an AI coding agent".

### Standards our AI agent team follows

We include our federal (NIST) and ISO standards and the SEI CERT coding standards for uniformity. Everything is evaluated against the standards below.

| Group | Standard | What it covers |
| --- | --- | --- |
| Federal (NIST) | NIST system development life cycle (SDLC) guidance | Security across the stages of a system's life, from planning and development through operation and disposal. NIST's earlier SDLC publication, SP 800-64 Rev. 2, was withdrawn in 2019. |
| Federal (NIST) | NIST SSDF, SP 800-218 (Secure Software Development Framework) | Core secure software development practices that fit into any development life cycle. |
| Federal (NIST) | NIST SP 800-53 (Security and Privacy Controls for Information Systems and Organizations) | A catalog of security and privacy controls for systems and organizations. |
| Federal (NIST) | NIST CSF 2.0 (Cybersecurity Framework) | A framework for understanding, managing and reducing cybersecurity risk. |
| Federal (NIST) | NIST SP 800-161 (Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations) | Identifying, assessing and reducing cybersecurity risks across the supply chain. |
| Federal (NIST) | NIST SP 800-193 (Platform Firmware Resiliency Guidelines) | Protecting platform firmware, and detecting and recovering from firmware attacks. |
| ISO | ISO/IEC 27001 (Information security management systems) | Requirements for setting up and running an information security management system. |
| ISO | ISO/IEC 27034 (Application security) | Guidance for building security into the processes used to manage applications. |
| SEI CERT | SEI CERT Coding Standards | Secure coding rules for languages such as C, C++, Java, Fortran and Perl, and for Android. |

### How your AI pipeline needs to follow these standards

- **Follow secure coding rules.** Follow the SEI CERT rules for the language you're writing in. Run static analysis and linters, such as the scanners listed in rule 10 of [`AGENTS.md`](AGENTS.md), and fix each finding or explain why it doesn't apply.
- **Build securely.** Follow secure development practices from the SSDF: think about threats in the design, and never hard-code secrets. Run secret scanning, for example `gitleaks`, before you push.
- **Look after the supply chain.** Following SP 800-161, keep dependencies in good shape: pin versions, use known sources, check licenses, and include or update an SBOM where the project uses one.
- **Test your change.** Include tests, and make sure CI passes.
- **Keep sensitive data out of AI tools.** Never give secrets, private keys, credentials, or client or personal data to an AI tool.
- **Respect licensing.** Submit only code you have the right to license under the license of the repository you're contributing to. Don't include AI-reproduced copyrighted code that you haven't checked.
- **Take care with firmware and boot code.** Changes to firmware or the boot path need to consider the platform firmware resiliency guidance in SP 800-193.
- **Keep changes traceable.** Commit messages and the pull request should say what changed and why.
- **Include the security note** described under "Structured response" in [`AGENTS.md`](AGENTS.md).
- **Run your own checks first (preferred).** We prefer that you run your own security review and QA run before you open a pull request.
- **Review decides acceptance.** The maintainers' security review and QA testing on the final build decide whether a contribution is accepted.

### Enforcement and exceptions

Maintainers enforce these standards on AI-assisted contributions.

"We don't mind cleaning up some of your slop, if it's within reasonable quantity." A contribution is acceptable when the review finds:

- **No Critical or High findings.**
- **Only a low number of Medium and Low findings.** What counts as a low number is up to the maintainers.

Exceptions and deviations from the standards are allowed at the maintainers' discretion, decided case by case.

To ask for a deviation, request it in the pull request. Say which standard it relates to, and explain why you need it.

The maintainers may approve the deviation, ask for changes, or decline the pull request.

### AI contribution checklist

Paste this into your pull request if AI helped with the change:

```
- [ ] SEI CERT rules for the language followed; static analysis and linters run; findings fixed or explained.
- [ ] No hard-coded secrets; secret scanning (e.g. gitleaks) run before push.
- [ ] Dependencies pinned, from known sources, with compatible licenses; SBOM updated if the project uses one.
- [ ] Tests included, and CI passes.
- [ ] (Preferred) Own security review and QA run done before opening this pull request.
- [ ] No Critical or High findings; only a low number of Medium and Low findings.
- [ ] No secrets, private keys, credentials, or client or personal data given to an AI tool.
- [ ] Code can be licensed under the license of the repository it's for; no unchecked AI-reproduced copyrighted code.
- [ ] Firmware or boot-path impact considered, or not applicable.
- [ ] Commits and this pull request say what changed and why.
- [ ] Security note included (see "Structured response" in AGENTS.md).
- [ ] Deviation requested (if any): standard, and why.
```
