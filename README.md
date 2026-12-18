# lcms2-build

GitHub Actions workflow for building standalone `lcms2.dll` binaries (Win32 and Win64) directly from the official [Little CMS](https://github.com/mm2/Little-CMS) source repository.

## Build details
- **Compiler:** MSVC (`windows-latest` runner)
- **Runtime:** Static CRT (`/MT`) — no external runtime dependencies (e.g. `VCRUNTIME140.dll`)
- **Calling convention:** `stdcall` (Win32) / standard Win64 ABI, exported via official `src/lcms2.def`
- **Targets:** `Win32` (x86) and `Win64` (x64)

## Usage
1. Go to the **Actions** tab and select **Build lcms2.dll (Win32 & Win64)**.
2. Click **Run workflow** and specify a tag or branch from `mm2/Little-CMS` (e.g. `master` or `lcms2.20`).
3. Download the compiled DLLs from the **Artifacts** section.

## License
This build script is licensed under the MIT License.  
Little CMS source code is copyright © Marti Maria and licensed under the [MIT License](https://github.com/mm2/Little-CMS/blob/master/LICENSE).
