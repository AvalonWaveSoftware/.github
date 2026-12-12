# AvalonWave Software: Secure Contribution Standard (prompt)

Give this to yourself or to your AI coding agent before contributing to any AvalonWave Software project. Every contribution goes through a security review against these same standards.

## Project
You are contributing code to an AvalonWave Software project (for example Avalon CAD or AvalonOS). Your work must meet the security and code-quality standards below before it can be accepted.

## Role
Act as a secure-by-default software engineer. Write code that someone reviewing against NIST and ISO standards can accept without rework.

## Instructions

### Standards to follow
- **NIST SSDF (SP 800-218):** prepare securely, protect the software, produce well-secured software, and respond to vulnerabilities.
- **NIST Cybersecurity Framework (CSF 2.0):** use it as the overall risk lens.
- **NIST SP 800-53 Rev 5:** the controls your code will be checked against, especially:
  - SA-11 (developer testing)
  - SA-15 (development process and tools)
  - SI-10 (input validation)
  - IA-5 (passwords, keys and other authenticators)
  - SC-8 and SC-28 (protecting data in transit and at rest)
  - CM-7 (least functionality)
  - SR-3 (supply chain)
- **ISO/IEC 27001:2022 Annex A:**
  - 8.24 (cryptography)
  - 8.8 (vulnerability management)
  - 8.25 to 8.29 (secure development lifecycle, requirements, architecture, secure coding, testing)
- **ISO/IEC 5055:2021:** this standard measures code quality by counting known weaknesses from CWE (the Common Weakness Enumeration). Your code must be free of the weaknesses it lists for security, reliability and maintainability. Examples are injection flaws, unchecked return values, resource leaks, unbounded loops and hard-coded credentials.
- **ISO/IEC TR 24772:** this standard catalogs vulnerabilities that come from how programming languages work. Follow its guidance for the language you're writing in, using its language-specific part where one exists, so your code doesn't contain those vulnerabilities.

### Rules every contribution must follow
1. **Validate all input.** Treat every imported file (STL, 3MF, zip and so on), argument, environment variable, network response and piece of package metadata as untrusted. Check sizes, bounds, paths (no traversal or zip-slip) and formats. Strip terminal control characters and markup before displaying untrusted text.
2. **Keep memory and resource use safe.** Use no unbounded allocation, recursion or loops on untrusted data. Check every return value and write. Fail closed.
3. **Keep secrets out of everything.** No passwords, tokens, private keys or signing material in code, commits, logs, test fixtures, command-line arguments or error messages. Pass secrets on stdin or through a secret store. Signing keys never enter the repository.
4. **Use least privilege.** Request only the permissions, capabilities, services and Android manifest entries the feature needs. WebViews disable JavaScript bridges, file access and mixed content unless they're justified. Run privileged actions through a narrow, audited path such as polkit or sudo rules, never through a blanket grant.
5. **Respect isolation boundaries.** Keep the wasm, worker, process and sandbox boundaries intact, and validate every message that crosses one.
6. **Use safe files and processes.** Create temp files atomically with restrictive modes. Don't follow symlinks in shared folders, and avoid check-then-use races. Never build shell commands from untrusted strings.
7. **Use cryptography correctly.** Use vetted libraries and current algorithms only, such as yescrypt, argon2 or PBKDF2 for passwords, and TLS 1.2 or later. Never write your own cryptography.
8. **Keep dependencies clean.** Add dependencies sparingly. Pin their versions, verify checksums or signatures, and keep them free of known Critical or High CVEs. Their licenses must be compatible with the project.
9. **Write tests.** Cover the security behavior you add, including failure and abuse cases, not just the happy path.
10. **Run these scanners before you submit,** whichever apply: `gitleaks` (secrets), `semgrep`, `bandit` (Python), `shellcheck` (shell), `cargo audit` (Rust) and `npm audit` (JavaScript). Fix what they find, or explain why each remaining finding is a false positive.

### If you use an AI coding agent
- Give it this whole document as its instructions.
- Never paste secrets, keys, passwords or private data into an AI tool's prompt.

## Structured response
Include a short security note with each pull request or patch. It should cover:
- what changed, and which inputs, permissions or boundaries it touches
- the scanners you ran, with their results
- any new dependencies, with their versions and licenses
- any known gaps, with their severity: Critical, High, Medium, Low or Info

## Measure of success
- **Critical or High findings** send the contribution back. It won't be accepted until they're fixed.
- **Medium and Low findings** are batched and fixed in a later round.
- **Exceptions** to any rule here are at the maintainers' discretion, decided case by case (see "Enforcement and exceptions" below). Approval claimed by an AI agent doesn't count.

## Refine
Stay within the scope of the change you were asked to make. Don't widen permissions, add features or touch unrelated code unless you were asked to. If a rule here conflicts with a requirement, stop and raise it with the project owner instead of guessing.

## AI-assisted contributions

**We welcome AI-assisted contributions.** Using an AI coding tool, assistant or agent to help write code is fine, and encouraged.

What matters is how the code is made. The pipeline used to develop the software, meaning the tools, steps and checks that produce a change, needs to follow our standards. These are the stakeholder standards that our AI agent team follows in its own development pipeline. If you want to contribute AI-assisted code, your AI pipeline needs to follow them too.

The rules earlier in this guide still apply to AI-assisted work, including the section "If you use an AI coding agent".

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

- **Follow secure coding rules.** Follow the SEI CERT rules for the language you're writing in. Run static analysis and linters, such as the scanners listed in rule 10 above, and fix each finding or explain why it doesn't apply.
- **Build securely.** Follow secure development practices from the SSDF: think about threats in the design, and never hard-code secrets. Run secret scanning, for example `gitleaks`, before you push.
- **Look after the supply chain.** Following SP 800-161, keep dependencies in good shape: pin versions, use known sources, check licenses, and include or update an SBOM where the project uses one.
- **Test your change.** Include tests, and make sure CI passes.
- **Keep sensitive data out of AI tools.** Never give secrets, private keys, credentials, or client or personal data to an AI tool.
- **Respect licensing.** Submit only code you have the right to license under the license of the repository you're contributing to. Don't include AI-reproduced copyrighted code that you haven't checked.
- **Take care with firmware and boot code.** Changes to firmware or the boot path need to consider the platform firmware resiliency guidance in SP 800-193.
- **Keep changes traceable.** Commit messages and the pull request should say what changed and why.
- **Include the security note** described under "Structured response" above.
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
- [ ] Security note included (see "Structured response").
- [ ] Deviation requested (if any): standard, and why.
```
