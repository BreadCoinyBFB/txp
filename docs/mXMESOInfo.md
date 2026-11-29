mX MESO — Independent Operating-System Engineering

Developed by The X Project (TXP)
Project status: In development

Overview

mX MESO is an independent x86-64 operating-system engineering project developed under The X Project.

Its goal is to build an operating-system foundation around TXP's own system components, including its loader, Kernel24, build tooling, and native shell.

Technical architecture

- XLoader: The project's bootloader, beginning in the x86 real-mode environment.
- Kernel24 (K24): The x86-64 kernel.
- XBuild: Build orchestration for assembling and producing the system image.
- XAS / TXP toolchain: Assembly and image-building components.
- MESO Shell: The initial in-kernel command-line interface.

Development progress

The project has implemented foundational kernel and memory-management components, alongside interrupt, protection, reliability, and shell-related work.

The development process includes dedicated work packages, source audits, and component testing.

Current limitations

mX MESO is not yet a completed operating system. Its full boot sequence remains under development, and successful native execution through TXP's VDX-cli engine has not yet been verified.

We distinguish implemented components and reported test results from unfinished integration work.

Project direction

The next objective is to continue developing the kernel, complete the remaining integration work, and establish reliable execution through TXP's own tooling.

mX MESO is part of TXP's broader commitment to independent technology development.

Never Stop Coding.
