# AardvarkLauncher

Native Windows launcher and installer in C++17, Win32, and GDI+. Handles
installation, signed game updates, addon management, file repair, and
verified launcher replacement. The reference backend supports Dungeon Runners.

## Build

On Windows, install PowerShell 7, Python 3, Git, Ninja, CMake 3.24 or later,
and the Visual Studio v141 x86/x64 toolset with the Windows XP support
components and 10.0.10240.0 static CRT. Then run:

```powershell
./Build/Build-WindowsInstaller.ps1
```

The build produces `build/DungeonRunnersLauncher.exe`. It fetches pinned
versions of [AardvarkManifest](https://github.com/MaxmilianBaron/AardvarkManifest),
Mbed TLS and miniz. Pass `-ManifestSourceDirectory` to build
against a local AardvarkManifest checkout.

Use `--preview-ui <directory>` to render the UI and `--licenses <file>` to
export the notices. The launcher builds with a plain theme. Pass
`-ArtworkDirectory` to supply any of `DungeonRunners.ico`, `AdBackground.png`,
`Load_01.png`, and `AdFrame_DRLogo.png` from artwork you can use.

## Adapt a build

`src/window.cpp` owns the frontend. The game package and verification rules
live in `src/install.cpp`, `src/support.cpp` and `profiles/`. The addon and
launcher release handling live in `src/addons.cpp` and `src/bundle.cpp`.
Adapting the launcher to another game involves supplying its own signed
manifest, compatibility rules, and release endpoints in those components.

[MIT license](LICENSE) · [Third-party notices](NOTICE.txt)
