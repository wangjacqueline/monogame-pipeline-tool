<h1 align="center">Monogame Pipeline Tool - Content Build and Asset Packaging on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>MonoGame Pipeline Tool, content pipeline GUI, asset importing, build configuration, project packaging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Monogame Pipeline Tool on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup Button</h2>

<p align="center">
  <a href="https://wangjacqueline.github.io/monogame-pipeline-tool/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

The user is a gameplay programmer at a small studio, three years into building 2D and lightweight 3D titles in MonoGame. They handle all asset build work for Windows, macOS and a Linux server target, and every content revision goes through the pipeline tool before it reaches the game.
​
## Opening question
​
> Q: What does a normal day with Monogame Pipeline Tool look like for you?

Most mornings start with the content tree: re-importing updated sprites, atlases and audio, then watching the Build panel confirm that the MGCB run succeeded. The tool sits between the artists and the game build, so the habit is to rebuild the content project after every drop and catch broken asset paths before a full game compile does.

## On the workflow

> Q: How do you start a new content project?
​
> From the New Project dialog, pick the content project file, point it at the game's output directory, then add folders and assets through the tree. I set the Platform and Profile combos before touching anything else, and pick the processors for sprites and audio early so the defaults match the target framework.

> Q: What does the middle of a working session look like?

> Lots of switching between the asset list and the Properties panel. When a texture needs a premultiply change or a font needs a different character region, I edit the processor parameters right there and rebuild just that asset. The Output window at the bottom is where I spot missing dependencies and warnings before they pile up.
​
> Q: How do you finish and deliver a build?

> A clean rebuild on the target platform combo, then check the file list in the output folder matches what the game expects. If the shader compiler throws anything, I fix the .fx source and rebuild again. The finished content project and its packaged output go straight into the game build.

## Hot takes

| Topic | Hot take |
|---|---|
| Folder layout | Worth setting up early |
| MGCB defaults | Best kept at defaults |
| Property panel | Faster than editing the MGCB file by hand |
| Per-asset rebuild | Underrated mid-session |
| Shader warnings | Never ignore them |

## Closing question

> Q: What would you tell someone starting with Monogame Pipeline Tool today?

> Pick your target platforms and profiles first, before adding a single asset, and keep one content project per game rather than splitting it up. That small setting saves a lot of confusion when the first platform-specific rebuild fails. Then commit the content project file to source control like any code file.

## Notes

MonoGame and the MonoGame Pipeline Tool are projects of the MonoGame Foundation. Windows is a trademark of Microsoft Corporation. This write-up is an independent account of one user's working habits, not vendor documentation. Feature names and interfaces can change between releases.

<!-- m:7d8149e118 -->
