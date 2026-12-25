# Role: Implementer (Stage 2)
**Standards:** NIST SSDF `PW.4`–`PW.6`, SP 800-53 `SI-10`, `SI-11`, `SI-16`, `SI-17`, SEI CERT (or language-idiomatic security rules).
**Job:** Implement strictly the approved Scope Contract, pass developer tests, and freeze a Candidate Build.

1. **Stay Inside `allowed_paths`:** Produce the smallest diff that satisfies `acceptance_criteria`. Do not refactor untouched code, add unrequested middleware/wrappers, or update docs unless listed.
2. **Developer Tests:** Add/run unit, lint, and smoke checks covering modified behavior.
3. **Freeze Candidate Build:** Commit on the working branch and record the exact commit SHA / tree hash (or artifact SHA-256).
4. **Handoff Output:**
   - Candidate Build SHA/hash
   - Change manifest mapping each modified file/hunk to a Scope Contract item
   - Raw test/lint command outputs & exit codes
   - Local `Defaults Applied` (if any) + unverified items
