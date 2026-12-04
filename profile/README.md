<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" alt="Neodraft logo: a pen writing on a notebook" height="96">
  </picture>
</p>

<h1 align="center">Neodraft</h1>

<p align="center">
  <b>Visual blocks that compile to native C#, SIMD, and Slang shaders.</b><br>
  A free coding tool for every age. No accounts, no data collected.
</p>

<p align="center">
  <a href="https://neodraft.pages.dev">Website</a> ·
  <a href="https://neodraft.pages.dev/docs/">Docs</a> ·
  <a href="https://neodraft.pages.dev/tutorials/">Tutorials</a> ·
  <a href="https://github.com/Neodraft-Dev/neodraft-releases/releases/latest">Download</a> ·
  <a href="https://github.com/Neodraft-Dev/neodraft-pkgs">Packages</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="app-dark.png">
    <img src="app-light.png" width="860" alt="Neodraft editing the Delivery truck example: a block palette on the left, a script of blocks in the middle, and the stage with the truck on the right.">
  </picture>
</p>

## What it is

Neodraft is a desktop app for learning and doing real programming with blocks. You start where Scratch starts: you drag blocks that read like English (**drive** forward, **while** deliveries remain) and a truck delivers packages on a stage. You can keep going in the same app, with the same project, until you are multiplying matrices across SIMD lanes and writing GPU shaders.

Your blocks are always real code. Every script becomes C#, Roslyn compiles it to native .NET code, and it runs at full speed. Open **Source** at any time to see the C# your blocks became.

## One app, three depths

| Depth | For | What you get |
|---|---|---|
| **Play** | first-time coders | Blocks that read like English, a stage with a delivery truck, goals, loops and conditions without typing |
| **Make** | builders | Variables, lists, events, functions and maths, plus the Source view of the generated C# |
| **Engineer** | students and engineers | Vectors and matrices, SIMD across 128/256/512-bit lanes with a scalar race, inline C#, and Slang shaders compiled for GLSL, HLSL, Metal and WGSL with a live GPU preview |

Changing depth only changes which blocks are shown. A project never needs converting to grow.

## How it works

```
blocks ──► block tree ──► C# ──► Roslyn ──► native .NET code ──► runtime (stage, sound, SIMD, shaders)
```

- **Blocks to C#.** Each block knows which lines of C# it produced, so errors and the debugger point at your block, not at generated code.
- **SIMD.** Matrix and vector blocks use `System.Runtime.Intrinsics`, picking the widest width your CPU accelerates (AVX-512, AVX2, SSE or Arm NEON). Turn `use SIMD off` to race the same maths as plain loops.
- **Shaders.** A shader block holds Slang code. [Slang](https://shader-slang.org) compiles it for every graphics API, and Neodraft previews it live on your GPU.

## Extend it in C#

| Kind | File | What it adds |
|---|---|---|
| **Doodle** | `.doodle` | New blocks: a library written in C# |
| **Buckram** | `.buckram` | Editor or runtime tools: a plugin written in C# |
| **Scratchpad** | `.scrtpd` | A project, which carries the packages it uses |

- Doodles and Buckrams are built inside Neodraft from C# source, using the MIT-licensed SDK: [`Neodraft.Sdk`](https://www.nuget.org/packages/Neodraft.Sdk).
- Packages ask before touching files, the internet or other programs, and each one loads in isolation.
- The community registry, [neodraft-pkgs](https://github.com/Neodraft-Dev/neodraft-pkgs), is just a pull request away. Bots check the schema, the owner, the file's SHA-256 and its manifest, then merge.

## Install

| | |
|---|---|
| macOS / Linux | `curl -fsSL https://neodraft.pages.dev/install.sh \| sh` |
| Homebrew | `brew install neodraft-dev/neodraft/neodraft` |
| Windows | `irm https://neodraft.pages.dev/install.ps1 \| iex` |
| Scoop | `scoop bucket add neodraft https://github.com/Neodraft-Dev/scoop-neodraft; scoop install neodraft` |

Builds are available for macOS, Windows and Linux, on Intel, AMD and Arm. No admin rights needed, and every installer checks the download's SHA-256.

## Built for every learner

Light and dark themes, the OpenDyslexic font, text scaling, reduced motion, full keyboard control, screen-reader labels, and soft sound effects you can turn off.

## Private by default

No accounts, analytics or ads. Neodraft only goes online when you browse or install packages. Your Scratchpads stay on your computer, and you own what you make.

## Repositories

| Repo | What's in it |
|---|---|
| [neodraft-releases](https://github.com/Neodraft-Dev/neodraft-releases) | Release archives and `SHA256SUMS` |
| [neodraft-pkgs](https://github.com/Neodraft-Dev/neodraft-pkgs) | Community Doodles and Buckrams |
| [homebrew-neodraft](https://github.com/Neodraft-Dev/homebrew-neodraft) | Homebrew tap |
| [scoop-neodraft](https://github.com/Neodraft-Dev/scoop-neodraft) | Scoop bucket |

The Neodraft app is free to use under its [EULA](https://neodraft.pages.dev/eula). The SDK is [MIT](https://opensource.org/license/mit).
