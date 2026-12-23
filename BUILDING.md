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

## Runner options

These change how the runner behaves without changing its default build.

- **`GCM_FIFO_KICK=0`** (environment variable, read once, on first use): the frame clock
  goes back to a plain 4 ms sleep instead of waiting on the RSX FIFO kick event. The
  kick wait is the default; set this to compare the two when testing.

  ```powershell
  $env:GCM_FIFO_KICK = "0"
  .\build\PuppeteerRecomp.exe path\to\EBOOT.elf
  ```

- **`-DPS3RECOMP_RSX_VULKAN=ON`** (CMake, off by default): builds the SDK's Vulkan RSX
  backend, and on Linux the runner presents through it. It needs the Vulkan headers
  (`libvulkan-dev` on Debian and Ubuntu, the LunarG SDK on Windows); configure stops if
  they are missing. The Windows runner always uses D3D12, so there the option only
  builds a backend it never calls.
- **`-DPORT_EXTENSIONS="a.cmake;b.cmake"`** (CMake, empty by default): build
  extensions, kept outside this tree, that add sources to the game target and
  register callbacks through `port_extension.h` (see `cmake/PortExtensions.cmake`).
  With none, the build is unchanged.

Closing the game window quits the game the way the console's Quit Game does. The
exit request goes to every system callback the game has registered, and the game has
3 seconds to end the process itself (`PS3_QUIT_GRACE_MS` sets another wait, in
milliseconds). If it hasn't, a save still being written gets up to 10 seconds more to
finish, and the runner then ends the process with status 0.

## Checking the build without the game (Linux)

The SDK can generate a small synthetic PPU program, its `ppu_recomp.h` and a
matching lifted source. Building this project against it, and booting it, checks
that the project still configures, compiles, links and runs against the SDK,
without any game files. CI runs the same steps (`.github/workflows/smoke-build.yml`).

Requirements: CMake, Ninja, clang, Python 3 and the SDL2 development files (Debian and
Ubuntu: `libsdl2-dev`), which the SDK needs off Windows. Run the commands from this repository's
directory; the SDK is cloned beside it.

```sh
git clone --branch v0.20.0 https://github.com/sp00nznet/ps3recomp.git ../ps3recomp
export CC=clang CXX=clang++

# The SDK's smoke title: build-sdk/smoke/smoke.elf and build-sdk/smoke/lift/
cmake -S ../ps3recomp -B build-sdk -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-sdk --target ps3recomp_smoke_lift

# This project, with the smoke lift as its RECOMP_DIR
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DPS3RECOMP_DIR="$PWD/../ps3recomp" \
  -DRECOMP_DIR="$PWD/build-sdk/smoke/lift"
cmake --build build

./build/PuppeteerRecomp build-sdk/smoke/smoke.elf
```

A good run exits 0 and prints `[smoke] OK: all 11 markers, in order` and
`[smoke] PASS`.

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

