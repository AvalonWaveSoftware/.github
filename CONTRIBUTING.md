# Contributing to AvalonWave Software

Thanks for contributing. This guide applies to every AvalonWave Software repository that doesn't have its own contributing guide. **Our contribution standards apply to every contribution, human or AI.** (That should be obvious, but... you know.)

The pipeline instructions for you or your AI coding agent and its subagents live in [`AGENTS.md`](AGENTS.md) (the Agent Pipeline Index) and the modular role cards under [`agents/`](agents/). Do **not** load every card into a single context: for each stage, load **only** [`agents/core.md`](agents/core.md) plus the single role card for the active stage listed in [`AGENTS.md`](AGENTS.md).

## AI-assisted contributions

**We welcome AI-assisted contributions.** Using an AI coding tool, assistant or agent to help write code is fine, and encouraged.

What matters is how the code is made. The pipeline used to develop the software, meaning the tools, steps and checks that produce a change, needs to follow our standards. These are the stakeholder standards that our AI agent team follows in its own development pipeline. If you want to contribute AI-assisted code, your AI pipeline needs to follow them too.

The modular pipeline in [`AGENTS.md`](AGENTS.md) and [`agents/`](agents/) governs AI-assisted work, including the shared rules in [`agents/core.md`](agents/core.md) and the stage role cards:

- **Stage 0 / All — Team Lead (Orchestrator):** [`agents/00-lead.md`](agents/00-lead.md)
- **Stage 1 — Architect:** [`agents/01-arch.md`](agents/01-arch.md)
- **Stage 2 — Implementer:** [`agents/02-impl.md`](agents/02-impl.md)
- **Stage 3 — Security Reviewer (Fresh Context):** [`agents/03-sec.md`](agents/03-sec.md)
- **Stage 4 — QA Engineer (Fresh Context):** [`agents/04-qa.md`](agents/04-qa.md)
- **Stages 5–6 — Technical Writer & Handoff Coordinator:** [`agents/05-docs.md`](agents/05-docs.md)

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

- **Respect the Stage 1 Scope Gate and strict scope containment.** Produce a Stage 1 Scope Contract (`SDLC Stage`, `allowed_paths`, `forbidden_paths`, `allow_new_deps`, `non_goals`, `acceptance_criteria`) per [`agents/01-arch.md`](agents/01-arch.md) and obtain explicit human approval before any Stage 2 delegation or file modification ([`AGENTS.md`](AGENTS.md), [`agents/00-lead.md`](agents/00-lead.md)). Keep all edits strictly within `allowed_paths` ([`agents/core.md`](agents/core.md), [`agents/02-impl.md`](agents/02-impl.md)); out-of-scope edits are defects.
- **Follow secure coding rules.** Follow SEI CERT rules (or equivalent language-idiomatic security practices) alongside NIST SSDF `PW.4`–`PW.6`, SP 800-53 `SI-10`/`SI-11`/`SI-16`/`SI-17`, and MITRE CWE checks ([`agents/02-impl.md`](agents/02-impl.md), [`agents/03-sec.md`](agents/03-sec.md)). Run available static analysis and linters, and fix verified findings or document concrete, evidence-backed false-positive rationale.
- **Build securely and keep secrets out.** Follow SSDF practices and [`agents/core.md`](agents/core.md): produce a delta threat model for touched entry points/data flows, never hard-code secrets, credentials, or PII in code, logs, or handoffs, and run secret scanning (for example `gitleaks`) before you push.
- **Look after the supply chain.** Keep `allow_new_deps: false` by default unless explicitly justified and approved in the Scope Contract ([`agents/01-arch.md`](agents/01-arch.md)), verify lockfiles/manifests against `allow_new_deps` ([`agents/00-lead.md`](agents/00-lead.md)), and follow SP 800-161 Rev. 1 ([`agents/03-sec.md`](agents/03-sec.md)): pin versions, use known sources, check licenses, and update an SBOM where the project uses one.
- **Test your change with traceable evidence.** Run developer unit/lint/smoke checks in Stage 2 ([`agents/02-impl.md`](agents/02-impl.md)) and independent functional, negative/abuse/boundary, and regression tests tied directly to `acceptance_criteria` in Stage 4 ([`agents/04-qa.md`](agents/04-qa.md)). Back every factual claim with exact files read, diffs, raw command outputs, exit codes, or SHAs/hashes, and label anything unverified as `UNVERIFIED` ([`agents/core.md`](agents/core.md)).
- **Enforce minimum-context handoffs and keep sensitive data out of AI tools.** Never pass secrets, private keys, credentials, or personal data to an AI tool or subagent. Load only `agents/core.md` plus the active stage's role card, and never pass Stage 2 Implementer reasoning or rationalizations into Stage 3 Security or Stage 4 QA ([`agents/00-lead.md`](agents/00-lead.md)).
- **Respect licensing.** Submit only code you have the right to license under the license of the repository you're contributing to. Don't include AI-reproduced copyrighted code that you haven't checked.
- **Take care with firmware and boot code.** Changes to firmware or the boot path need to consider the platform firmware resiliency guidance in SP 800-193.
- **Keep changes traceable on a dedicated branch.** Work on a dedicated feature/fix branch, commit locally for auditability, and never push, merge to protected branches, tag, or release without explicit human authorization ([`agents/core.md`](agents/core.md)).
- **Run the verification gates on a frozen build first.** Freeze a Candidate Build (exact commit SHA / tree hash or artifact SHA-256) in Stage 2, then complete fresh-context Stage 3 Security Review ([`agents/03-sec.md`](agents/03-sec.md)) and fresh-context Stage 4 QA verification ([`agents/04-qa.md`](agents/04-qa.md)). Critical/High findings force a return to Stage 2 (capped at **3 remediation cycles**, then escalated as `Blocked`) with re-verification after any fix before opening a pull request ([`agents/00-lead.md`](agents/00-lead.md)).
- **Include the Stage 6 Final Human Handoff.** Follow [`agents/05-docs.md`](agents/05-docs.md) to include the concise Stage 6 handoff summary (`Status`, `Final Verified Build` branch + SHA/hash, `Scope Summary` vs. `allowed_paths` and `allow_new_deps`, `Verification Evidence` from Stages 3 & 4, `Open Items & Unverified`, and `Standards Evaluated` vs. N/A without claiming formal compliance or certification).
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

Paste this into your pull request if AI helped with the change. Following the evidence-only rule in [`agents/core.md`](agents/core.md) and the Stage 6 handoff in [`agents/05-docs.md`](agents/05-docs.md), mark `[x]` **only** when verified with traceable evidence; otherwise leave `[ ]` and label `not run`, `N/A`, or `UNVERIFIED` with a concise reason:

```markdown
- [ ] Stage 1 Scope Contract (`SDLC Stage`, `allowed_paths`, `forbidden_paths`, `allow_new_deps`, `non_goals`, `acceptance_criteria`) approved by a human Approver before Stage 2 edits.
- [ ] Deterministic diff check passed (`git diff --name-only` is a strict subset of `allowed_paths`, and lockfiles/manifests match `allow_new_deps`).
- [ ] Secure coding practices (NIST SSDF `PW.4`–`PW.6`, SP 800-53 `SI-10`/`SI-11`/`SI-16`/`SI-17`, SEI CERT rules, MITRE CWE checks) followed; linters and static analysis passed or false positives documented with evidence.
- [ ] Secret scanning executed across diff and fixtures; zero secrets, credentials, or PII exposed or sent to AI tools/subagents.
- [ ] Dependencies match `allow_new_deps`, pinned, license-checked, and CVE-scanned (NIST SP 800-161 Rev. 1); SBOM updated if applicable.
- [ ] Stage 3 Security Review completed on the frozen Candidate Build in a fresh context (no Implementer reasoning passed).
- [ ] Stage 4 QA verification completed on the frozen Candidate Build in a fresh context (direct `acceptance_criteria` traceability per SP 800-53 `SA-11` / SP 800-53A Rev. 5, functional, negative/abuse/boundary, and regression tests).
- [ ] Any remediation stayed within the 3-cycle cap and completed post-remediation re-verification on the updated frozen build (or N/A if zero remediation edits occurred).
- [ ] Zero open Critical or High findings; any remaining Medium/Low findings documented with file/line and rationale for human triage.
- [ ] Final Verified Build branch, commit SHA, and/or artifact SHA-256 recorded and match tested output.
- [ ] Firmware, boot-path, or update resiliency impact evaluated (NIST SP 800-193) or documented N/A.
- [ ] Code licensing verified compatible with repository license; no unverified copyrighted reproductions.
- [ ] In-scope documentation and release notes updated strictly from the Final Verified Build; untested or unverified items explicitly labeled `UNVERIFIED`.
- [ ] Stage 6 Final Human Handoff included (`Status`, `Final Verified Build`, `Scope Summary`, `Verification Evidence`, `Open Items & Unverified`, `Standards Evaluated` vs. N/A, plus `Defaults Applied` / Deviation Requests if any — no formal compliance claims).
```
