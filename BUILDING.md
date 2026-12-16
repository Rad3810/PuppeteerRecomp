
# Building PuppeteerRecomp

This guide explains how to configure and build PuppeteerRecomp on Windows using CMake, Ninja, and GCC.

## Requirements

Install the following tools:

- **Git** – to clone the repository.
- **CMake** – build system generator.
- **Ninja** – build tool.
- **MSYS2 UCRT64** – provides GCC and G++.
- **Python 3** – used by the HLE NID generation script.
- **PS3Recomp SDK** – required to build the project.

## 1. Clone the repository

```powershell
git clone https://github.com/Rad3810/PuppeteerRecomp.git
cd PuppeteerRecomp
```

## 2. Set up the PS3Recomp SDK

Obtain the PS3Recomp SDK and extract or clone it into a separate directory.

You must know the full path to the SDK directory. It must contain its `CMakeLists.txt`, `include`, `runtime`, and `tools` directories.

For example:

```text
PS3RECOMP/
└── ps3recomp/
    ├── CMakeLists.txt
    ├── include/
    ├── runtime/
    └── tools/
```

Use a version of the SDK compatible with the current PuppeteerRecomp source.

## 3. Configure the build

Open PowerShell in the PuppeteerRecomp repository directory.

Add the MSYS2 UCRT64 tools to the PATH:

```powershell
$env:PATH = "C:\msys64\ucrt64\bin;$env:PATH"
```

Configure the project with CMake, replacing the SDK path with your actual location:

```powershell
cmake -B build -G Ninja `
  -DPS3RECOMP_DIR="C:/path/to/ps3recomp" `
  -DRECOMP_DIR="$PWD/recompiled"
```

CMake will detect the compilers, configure the PS3Recomp runtime, generate the HLE NID table when needed, and detect available PPU and SPU sources.

## 4. Build

Compile the project:

```powershell
cmake --build build -j 1
```

**Memory note:** The generated PPU source files are very large. On systems with 8 GB of RAM, using multiple parallel compilation jobs may cause GCC to run out of memory. Using `-j 1` is recommended for these systems.

## 5. Executable

After a successful build, the executable will be located at:

```text
build/PuppeteerRecomp.exe
```

## Troubleshooting

### CMake cache refers to another directory

If you copied the project from another location, an existing build directory may contain a CMake cache referencing the old path.

Configure using a new build directory instead:

```powershell
cmake -B build-clean -G Ninja `
  -DPS3RECOMP_DIR="C:/path/to/ps3recomp" `
  -DRECOMP_DIR="$PWD/recompiled"
```

Then build it with:

```powershell
cmake --build build-clean -j1 
```

