# Pymss Studio — Pinokio launcher (unofficial)

![Project preview](docs/project-preview.webp)

Upstream Pymss Studio sample workspace ([source image](https://github.com/pymss-project/pymss-studio/blob/main/images/screenshots/separate/batch/en-light.webp), AGPL-3.0); shown here to illustrate the application launched by this installer.

Unofficial Pinokio installer for [Pymss Studio](https://github.com/pymss-project/pymss-studio).

## Supported platforms

| System | Installation |
|---|---|
| Windows x64 / NVIDIA | Official CUDA portable .7z archive (about 2 GB) |
| Windows x64 | Optional small Online portable .7z archive (installs inference runtime from within the app) |
| Ubuntu / Linux x64 | **Experimental** source checkout; requires system development dependencies and Tauri compile |
| macOS | Not supported / untested |

## Install

In Pinokio use **Download from URL** and enter `https://github.com/ChrisTorng/pymss-studio.pinokio`, then select **Install** and **Start**. On Windows, choose between full CUDA and online installer. The launcher retrieves a current upstream release, verifies its published SHA-256, and installs to `app/`. If Windows built-in tar cannot extract .7z, install [7-Zip](https://www.7-zip.org/).

Linux is a source development workflow, **not** a production-ready one-click installer. Install the documented Node.js 22, pnpm 10.33.2, Python 3.12, git, Rust, Tauri/WebKitGTK development dependencies, FFmpeg and an NVIDIA driver before clicking Install. The launcher clones the upstream sources and runs `pnpm install`; Start uses `pnpm tauri dev`. Configure CUDA inference and download models from the upstream app's **Settings → Runtime**.

- Upstream Linux requirements: https://github.com/pymss-project/pymss-studio#development-and-verification
- Tauri Linux prerequisites: https://v2.tauri.app/start/prerequisites/
- Upstream releases: https://github.com/pymss-project/pymss-studio/releases

An Update action is included. The portable marker and existing model/project data are retained during binary updates, but back up your data before upgrades.

## License and tests

Launcher code: MIT; upstream Pymss Studio: AGPL-3.0. Upstream checkpoints have separate licenses. Only local mocked/smoke testing was performed so far, not installation on Windows or Ubuntu GPU machines.
