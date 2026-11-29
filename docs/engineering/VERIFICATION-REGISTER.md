TXP Engineering Verification Register

Organization: The X Project (TXP)
Last updated: November 29, 2026
Purpose: Track engineering verification and outstanding validation work.

1. Verification Levels

Level| Meaning
Implemented| Functionality has been developed in source code.
Built| The relevant build process completed successfully.
Tested| A defined test was executed and passed.
Runtime Verified| The software executed successfully in its intended environment.
Completed| Defined acceptance criteria have been satisfied.

A higher level must not be assumed from a lower level.

2. Project Verification Records

mX MESO

Version: MESO.0.0.8
Status: In Development

Item| Current evidence
XAS assembly| Build passed
Kernel padding| Build passed
Kernel checksum| Verification passed
Image composition| Build passed
Final image verification| Passed
VDX-cli runtime boot| Not yet verified
Physical hardware boot| Not yet verified

Evidence: "../more/TXP-mX-MESO-evidence-4.7.zip"

Next verification target: Successfully boot the MESO image through VDX-cli.

A++

Status: Stage 1 in Development

Item| Current evidence
Compiler and toolchain development| In progress
Stage 1 completion| Not achieved
Native Windows execution| Not verified
Native macOS execution| Not verified

Next verification target: Establish the current Stage 1 requirements and record test results for each requirement.

VDX-cli

Status: Development Postponed

VDX-cli development has been temporarily postponed while TXP prioritizes mX MESO development.

Item| Status
M6.6 milestone| Technically accepted
Native boot command| Implemented
Further development| Postponed
mX boot compatibility| Not yet verified

Resumption: To be determined.

VDX-cli remains a TXP project. Its postponement does not mean abandonment or project failure.

3. Evidence Requirements

Every new verification record should include:

- Project and version.
- Test objective.
- Environment and tool versions.
- Exact command or procedure.
- Actual output or result.
- Pass/fail status.
- Known limitations.
- Date of verification.

4. Verification Integrity

TXP follows these principles:

1. Never report an unexecuted test as passed.
2. Never describe an unverified feature as functional.
3. Preserve relevant build logs and test output.
4. Distinguish build success from runtime success.
5. Update this register when new evidence becomes available.

5. Update History

- November 29, 2026 — Initial public verification register created.

---

The X Project (TXP)
Independent Technology Organization
Never Stop Coding.
