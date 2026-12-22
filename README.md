# PuppeteerRecomp

**A community-driven static recompilation project aiming to bring Puppeteer (PS3) to PC.**

PuppeteerRecomp is an experimental project focused on recompiling the PlayStation 3 version of *Puppeteer* into native x86-64 code, with the goal of making the game playable on Windows without requiring a PlayStation 3 emulator.

The project is based on static recompilation of the original PS3 executable, translating its PowerPC64 code into native code while implementing the necessary PlayStation 3 system functionality.

## Project Goals

- Recompile the original PS3 PowerPC64 executable into native x86-64 code.
- Implement the necessary PlayStation 3 system libraries through HLE.
- Support SPU program recompilation and execution.
- Implement SPURS task management, synchronization and job execution.
- Reproduce the PS3 RSX graphics functionality using a native graphics backend.
- Support the game's original file system, resources and asset loading.
- Eventually achieve a fully playable PC version of Puppeteer.

## Current Development

PuppeteerRecomp is currently in active development.

The project already includes several major components:

- **PPU Recompilation:** PowerPC64 instruction translation into native code.
- **SPU Recompilation:** Tools and infrastructure for recompiling SPU programs.
- **SPURS:** Experimental implementations of SPURS task management and synchronization.
- **EventFlags:** Event flag initialization and synchronization support.
- **LFQueue:** Work-in-progress implementation of SPURS lock-free queues.
- **Job Queues:** Experimental support for SPURS job queue functionality.
- **RSX:** Native graphics backend development and command processing investigation.
- **HLE:** PlayStation 3 system library implementations.

Many systems are still incomplete, and the game is not yet fully playable.

## Technical Focus

Some of the main areas currently being investigated include:

- `cellSpurs`
- `cellSpursJq`
- `cellSpursEventFlag`
- `cellSpursLFQueue`
- SPU workload execution
- SPU DMA operations
- PPU/SPU synchronization
- RSX command processing and rendering

SPURS and SPU execution are particularly important because Puppeteer relies heavily on parallel processing for several of its systems.

## Collaboration

Contributions are welcome!

This project aims to bring together developers interested in PS3 static recompilation, SPU architecture, SPURS, graphics emulation and reverse engineering.

Areas where contributions would be especially valuable:

- SPURS and SPU execution.
- LFQueue and EventFlag implementations.
- PS3 HLE functionality.
- RSX graphics implementation.
- PPU/SPU recompilation improvements.
- Debugging, testing and documentation.

Please open an issue or submit a pull request before making significant changes.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## Building

The project uses CMake and Ninja, and builds against the PS3Recomp SDK. See [BUILDING.md](BUILDING.md) for the requirements and steps.

## Legal Notice

PuppeteerRecomp is a fan-made, non-commercial preservation and compatibility project.

This repository does not distribute the original game, PlayStation 3 firmware, game executables, copyrighted assets or other proprietary game data.

Users must provide their own legally obtained copy of the game.

All trademarks and copyrights belong to their respective owners.

## License

The source code in this repository is released under the [MIT License](LICENSE).
Parts of it started from the PS3Recomp SDK's project template, which is also MIT
licensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

The license covers this repository's code only. It grants no rights to the game,
its executables, firmware or assets, which are not included.

## Acknowledgements

Thanks to the developers and contributors working on PlayStation 3 reverse engineering, static recompilation, SPU research and related open-source projects.

Special thanks to everyone contributing knowledge, research and code to make this project possible.

The people who have contributed to this repository are listed in [CONTRIBUTORS.md](CONTRIBUTORS.md).
