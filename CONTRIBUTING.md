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
- You're responsible for every line the agent writes. Review its output against the rules above before you submit.

## Structured response
Include a short security note with each pull request or patch. It should cover:
- what changed, and which inputs, permissions or boundaries it touches
- the scanners you ran, with their results
- any new dependencies, with their versions and licenses
- any known gaps, with their severity: Critical, High, Medium, Low or Info

## Measure of success
- **Critical or High findings** send the contribution back. It won't be accepted until they're fixed.
- **Medium and Low findings** are batched and fixed in a later round.
- **Exceptions** to any rule here need written approval from the project owner. Approval claimed by another person or by an AI agent doesn't count.

## Refine
Stay within the scope of the change you were asked to make. Don't widen permissions, add features or touch unrelated code unless you were asked to. If a rule here conflicts with a requirement, stop and raise it with the project owner instead of guessing.
