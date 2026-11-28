TXP Technical Evidence Register

Operation: Project MESO — MESO-004.4
Organization: The X Project (TXP)
Tagline: Never Stop Coding.
Document version: 0.1
Purpose: Record verifiable engineering progress across TXP projects.

---

1. Organization overview

The X Project (TXP) is an independent technology organization focused on software engineering, operating-system development, programming-language engineering, developer tooling, and experimental computing.

2. Project portfolio

Project| Engineering focus| Current status
mX MESO| Independent operating-system engineering| In development
A++| Programming-language engineering| In development
VDX-cli| Developer tooling and compatibility experiments| In development

3. Evidence track MX — mX MESO

MX-EV-001: Boot chain and kernel initialization

Environment: Termux on an ARM64 Android host, running an x86-64 guest through QEMU.

Build observations:

- Stage 1, Stage 2, Kernel24, and kernel-slot reported up-to-date.
- Native x86-64 XIMG executable was skipped because the host architecture is AArch64.
- Portable XIMG reference backend was used.
- Kernel24 padded size: 524,288 bytes.
- Kernel24 checksum: "0x00144A2B".
- Composed image size: 532,992 bytes.
- Image verification reported PASS.

Observed boot milestones:

1. XLoader Stage 1 entered.
2. Stage 2 entered.
3. CPU long-mode support checked.
4. A20 enabled.
5. Kernel24 loaded from disk.
6. Protected mode activated.
7. Kernel24 relocated to 1 MiB.
8. Kernel magic and checksum verified.
9. Long mode activated.
10. Kernel entry and COM1 online.
11. Boot information validated.
12. WP3 CPU detection completed.
13. WP1 memory initialization completed.
14. WP3 IDT initialization completed.
15. WP3 initialization completed.

Outstanding issue:

Execution reaches "MESO-TRACE: VM INIT START". No VM completion trace or "mX>" shell prompt was observed in the supplied run.

Classification: Boot-chain and early kernel milestones observed successfully. Virtual-memory initialization and shell activation remain unverified.

4. Evidence track A++ — Programming language

Objective: Document language architecture, syntax, implementation, compiler behavior, and self-hosting progress.

Evidence required:

- Language specification and syntax examples.
- Compiler or interpreter source inspection.
- Reproducible compilation examples.
- Function and type-system tests.
- Self-hosting implementation evidence.

Current classification: In development. Fresh source inspection and tests required.

5. Evidence track VDX — Developer tooling

Objective: Document VDX-cli architecture, command execution, debugging capabilities, trace generation, and compatibility functionality.

Evidence required:

- CLI command reference.
- Architecture and module documentation.
- Reproducible debugger demonstrations.
- Trace output and test results.
- Known limitations and supported environments.

Current classification: In development. Fresh source inspection and tests required.

6. Evidence track TXP — Organization

Objective: Establish TXP's identity, portfolio, engineering principles, and relationship between its projects.

Evidence required:

- Public organization description.
- Project portfolio documentation.
- Development principles.
- Public repository and documentation links.
- Clear distinction between implemented work and future plans.

7. Publication standard

Every technical publication must:

- Identify the project and version being documented.
- State the test environment.
- Include reproducible commands where possible.
- Distinguish actual results from intended behavior.
- Record unresolved issues.
- Avoid claiming unfinished features as completed.

---

Operation status: Active
Next objective: Collect primary implementation evidence for each project.
