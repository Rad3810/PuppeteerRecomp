# Contributing to PuppeteerRecomp

Thank you for your interest in contributing to PuppeteerRecomp!

PuppeteerRecomp is a community-driven experimental project focused on bringing the PlayStation 3 version of *Puppeteer* to PC through static recompilation.

The project is still under active development. Contributions, testing, reverse engineering research, documentation, and bug reports are welcome.

## Getting Started

Before contributing, make sure you have:

- A working C/C++ development environment.
- CMake and Ninja.
- Git.
- The PS3Recomp SDK used by this project (currently based on PS3Recomp 0.20.0).
- A legally obtained copy of the game and its required files.

The PS3Recomp SDK is maintained separately and is not included in this repository.

Build instructions and environment configuration may evolve as development progresses.

## Areas Where Contributions Are Welcome

We are particularly interested in contributions involving:

- **PPU recompilation:** PowerPC64 instruction handling and runtime compatibility.
- **SPU recompilation:** SPU instruction support and execution.
- **SPURS:** Task management, synchronization, job queues, and event flags.
- **HLE implementations:** PlayStation 3 system library functions and NID handlers.
- **RSX graphics:** Rendering, command processing, and GPU resource management.
- **Filesystem:** Game resource loading and data access.
- **Documentation:** Technical research, implementation notes, and setup instructions.
- **Testing:** Reproducing issues and verifying fixes.

## Development Guidelines

Please follow these guidelines when modifying the project:

1. Keep changes focused and avoid unrelated modifications.
2. Follow the existing code style and project structure.
3. Do not commit generated build directories, logs, or temporary files.
4. Do not include copyrighted game files, executables, firmware, or extracted game assets.
5. Avoid introducing placeholder implementations without clearly documenting their limitations.
6. Preserve existing functionality whenever possible.

For experimental implementations, explain what is implemented, what remains incomplete, and any known limitations.

## Reporting Issues

Use the issue templates for bug reports, proposals and research findings. Report security problems privately, as [SECURITY.md](SECURITY.md) describes, not in a public issue.

When reporting a bug, please include:

- A clear description of the problem.
- Steps to reproduce it.
- Relevant console output or logs.
- Your operating system and development environment.
- Any additional information that could help investigate the issue.

For technical issues involving SPURS, SPU execution, or synchronization, include relevant task, queue, event flag, and execution information whenever possible.

## Pull Requests

Before submitting a Pull Request:

1. Make sure your changes are focused and clearly documented.
2. Test your changes whenever possible.
3. Check that no unrelated or generated files are included.
4. Provide a clear description of the problem and the proposed solution.
5. Mention any known limitations or untested behavior.

Pull Requests should target the `main` branch unless otherwise specified.

## Research and Reverse Engineering

Technical research is an important part of this project.

Contributions containing disassembly analysis, function identification, NID research, SPU findings, or documentation of PlayStation 3 behavior are welcome.

Please include enough context and supporting evidence so that findings can be independently reviewed.

## Legal Notice

PuppeteerRecomp is an unofficial, non-commercial fan project.

Contributors must not submit copyrighted game files, firmware, executable files, or extracted game assets.

All intellectual property remains the property of its respective owners.

---

Thank you for helping make PuppeteerRecomp possible!