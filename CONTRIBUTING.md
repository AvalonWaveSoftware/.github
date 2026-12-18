# Contributing to AvalonWave Software

Thanks for contributing. This guide applies to every AvalonWave Software repository that doesn't have its own contributing guide. **Our contribution standards apply to every contribution, human or AI.** (That should be obvious, but... you know.)

The instructions for you or your AI coding agent and its subagents, including the core engineering and security rules, applicable scanners and the structured handoff (with its security note) for each pull request, are in [`AGENTS.md`](AGENTS.md). Give that entire file to your AI coding agent and its subagents as their governing standard before you start.

## AI-assisted contributions

**We welcome AI-assisted contributions.** Using an AI coding tool, assistant or agent to help write code is fine, and encouraged.

What matters is how the code is made. The pipeline used to develop the software, meaning the tools, steps and checks that produce a change, needs to follow our standards. These are the stakeholder standards that our AI agent team follows in its own development pipeline. If you want to contribute AI-assisted code, your AI pipeline needs to follow them too.

The rules in [`AGENTS.md`](AGENTS.md) still apply to AI-assisted work, including its "Execution Model: Orchestrator & Subagents" and "Operating Principles" sections.

### Standards our AI agent team follows

We follow federal (NIST) standards, SEI CERT coding standards and MITRE CWE for uniformity. Everything is evaluated against the standards below.

| Group | Standard | What it covers |
| --- | --- | --- |
| Federal (NIST) | NIST SP 800-160 Vol. 1 Rev. 1 (Engineering Trustworthy Secure Systems) | Security integration across planning, development, testing, release, operation/maintenance and retirement/disposal. It replaces the withdrawn NIST SP 800-64 Rev. 2. |
| Federal (NIST) | NIST SSDF (SP 800-218, v1.1) | Preparing the organization, protecting software, producing well-secured software and responding to vulnerabilities. |
| Federal (NIST) | NIST CSF 2.0 (Cybersecurity Framework) | Overall risk framing for architectural and threat decisions. |
| Federal (NIST) | NIST SP 800-53 Rev. 5 (Release 5.2.0) | Core technical and engineering controls, including lifecycle and testing, architecture and isolation, input and resilience, cryptography and authentication, and vulnerability and supply chain controls. |
| Federal (NIST) | NIST SP 800-53A Rev. 5 (Release 5.2.0) | Assessment and evidence-gathering methods for verifying controls and requirement-to-test traceability. |
| Federal (NIST) | NISTIR 8397 (2021) | Minimum developer software verification techniques, including threat modeling, testing, analysis, secret checks, code coverage and build hardening. |
| Federal (NIST) | NIST Cryptographic & Authentication Standards: FIPS 140-3, SP 800-57 Part 1 Rev. 5, SP 800-131A Rev. 2, SP 800-52 Rev. 2, SP 800-63B-4 | Validated modules where required, key management, approved and transitioning algorithms, TLS implementations, and authentication and password handling. |
| Federal (NIST) | NIST SP 800-161 Rev. 1 | Cybersecurity supply chain risk management for dependencies, toolchains, containers, CI actions and build inputs. |
| Federal (NIST) | NIST SP 800-193 (Platform Firmware Resiliency Guidelines) | Platform firmware resiliency for changes to firmware, boot paths, bootloaders, Secure Boot or update mechanisms. |
| SEI CERT | SEI CERT Coding Standards | Language-specific secure coding rules, including for C, C++, Java, Android and Perl. |
| MITRE | MITRE CWE (Common Weakness Enumeration) | A taxonomy of software security, reliability and maintainability weaknesses. |

### How your AI pipeline needs to follow these standards

- **Follow secure coding rules.** Follow the SEI CERT rules for the language you're writing in (or equivalent language-idiomatic practices alongside NIST SSDF PW.5/PW.6 and MITRE CWE checks). Run static analysis and linters, such as the scanners listed in rule 10 ("Core Engineering & Security Rules") of [`AGENTS.md`](AGENTS.md), and fix verified findings or document concrete, evidence-backed false-positive rationale.
- **Build securely.** Follow secure development practices from the SSDF: think about threats in the design, and never hard-code secrets. Run secret scanning, for example `gitleaks`, before you push.
- **Look after the supply chain.** Following SP 800-161, keep dependencies in good shape: pin versions, use known sources, check licenses, and include or update an SBOM where the project uses one.
- **Test your change.** Include tests, and make sure CI passes.
- **Keep sensitive data out of AI tools and subagents.** Never give secrets, private keys, credentials, or client or personal data to an AI tool or subagent.
- **Respect licensing.** Submit only code you have the right to license under the license of the repository you're contributing to. Don't include AI-reproduced copyrighted code that you haven't checked.
- **Take care with firmware and boot code.** Changes to firmware or the boot path need to consider the platform firmware resiliency guidance in SP 800-193.
- **Keep changes traceable.** Commit messages and the pull request should say what changed and why.
- **Include the structured handoff and security note** described under "Structured Handoff Format" in [`AGENTS.md`](AGENTS.md).
- **Run the verification gates first.** Complete an independent security review and layered QA verification on a frozen candidate build, with bounded remediation (up to 3 cycles) and mandatory post-remediation re-verification (targeted security delta review and regression QA) after any fix, before opening a pull request (see "The Six-Stage Pipeline & Verification Loop" in [`AGENTS.md`](AGENTS.md)).
- **Review decides acceptance.** The maintainers' review of the Final Verified Build decides whether a contribution is accepted; agents prepare and verify, and human approvers decide.

### Enforcement and exceptions

Maintainers enforce these standards on AI-assisted contributions.

"We don't mind cleaning up some of your slop, if it's within reasonable quantity." A contribution is ready for human review and acceptable when:

- **Zero Critical or High findings** remain open.
- **Medium and Low findings** are resolved in remediation, or only a minimal number remain, explicitly documented with rationale, without compromising security boundaries. What counts as acceptable is up to the maintainers.
- **All required Verification Gates and Post-Remediation Re-Verification passes** ran on the Final Verified Build with traceable evidence.

Exceptions and deviations from the standards are allowed at the maintainers' discretion, decided case by case.

To ask for a deviation, request it in the pull request. Cite the exact rule or standard, explain the technical justification, and list any compensating controls. Agents cannot self-grant deviations.

The maintainers may approve the deviation, ask for changes, or decline the pull request.

### AI & Subagent Contribution Checklist

Paste this into your pull request if AI helped with the change (matching "AI & Subagent Contribution Checklist" in [`AGENTS.md`](AGENTS.md)). Mark `[x]` **only** when verified with evidence; otherwise leave `[ ]` and write `not run` or `N/A` with a concise reason:

```markdown
- [ ] Secure coding practices (NIST SSDF PW.5/PW.6, SEI CERT rules, MITRE CWE checks) followed; linters and static analysis passed or false positives documented with evidence.
- [ ] Secret scanning executed across diff and fixtures; zero secrets or private data exposed or sent to AI tools/subagents.
- [ ] Dependencies minimized, pinned, license-checked, and CVE-scanned; SBOM updated if applicable.
- [ ] Independent Security Review completed on frozen build (isolated reviewer context if multi-agent).
- [ ] Layered QA completed (full regression suite, clean-room functional, negative/abuse testing, artifact hash/integrity checks, SA-11 / SP 800-53A Rev. 5 requirement-to-test traceability).
- [ ] Post-Remediation Security Delta Review and Regression QA executed after the final code change (or N/A if zero remediation edits occurred); remediation cycles stayed within cap.
- [ ] Zero open Critical or High findings; any remaining Medium/Low findings documented for human triage.
- [ ] Final Verified Build SHA / Artifact SHA-256 recorded and matches tested output.
- [ ] Firmware, boot-path, or update resiliency impact evaluated (NIST SP 800-193) or documented N/A.
- [ ] Code licensing verified compatible with repository license; no unverified copyrighted reproductions.
- [ ] User/admin/ops documentation and draft release notes updated from verified build state; untested paths explicitly labeled.
- [ ] Structured Security Note, Defaults Applied, Open Questions, and Deviation Requests (if any) included.
```
