# RobRun Theme Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-dc2626?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-1d4ed8?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-e11d48?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-7c3aed?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

*Version 1.0.0* – A robust, extensible, and user‑friendly solution for handling themes in the **RobRun** ecosystem.

---

## Overview

RobRun Theme Manager (RTM) is a dedicated library and command‑line utility that streamlines the entire lifecycle of themes for the **RobRun** platform – from discovery and installation to activation, customization, and removal. The project was born out of the need for a consistent, cross‑platform approach to theme handling that respects user preferences, supports automated workflows, and integrates cleanly with existing RobRun installations.

RTM is written in **TypeScript** (compiled to modern JavaScript) and runs on **Node.js ≥ 14**. It follows a modular architecture that separates core theme logic, a flexible plugin system, and a thin CLI wrapper. This separation enables developers to embed RTM directly into their applications, while end‑users can interact with it through a straightforward terminal interface.

The repository contains:

* The **core library** (`src/`) that implements the theme model, repository handling, and validation rules.
* A **CLI tool** (`bin/rtm`) that exposes high‑level commands such as `install`, `list`, `activate`, and `remove`.
* **Plugin scaffolding** (`plugins/`) that allows third‑party contributors to add support for new theme sources (e.g., GitHub releases, private registries, local directories).
* Comprehensive **type definitions**, **unit tests**, and **documentation** to ensure reliability and ease of onboarding.

Whether you are a developer looking to embed theme support into a new RobRun extension, or a power user who wants to manage a personal collection of themes, RTM provides a clean, well‑documented API and a predictable command set that works on Windows, macOS, and Linux.

---

## Key Features

- **Universal Theme Discovery** – Scan local directories, remote Git repositories, or custom registries with a single command.
- **Version‑Aware Installation** – RTM respects semantic versioning, allowing you to install a specific version, the latest stable release, or a pre‑release tag.
- **Safe Activation & Rollback** – Activate a theme instantly, and revert to the previously active theme with a single command if something goes wrong.
- **Extensible Plugin System** – Write your own plugins in TypeScript or JavaScript to support additional sources or custom validation rules.
- **Configuration Profiles** – Store multiple theme configurations (e.g., “dark‑mode”, “high‑contrast”) and switch between them without reinstalling.
- **Batch Operations** – Install, update, or remove several themes in one execution, useful for CI/CD pipelines or bulk user provisioning.
- **Detailed Logging & Diagnostics** – All operations are logged with timestamps, severity levels, and optional JSON output for integration with monitoring tools.
- **Cross‑Platform Compatibility** – Works seamlessly on Windows (PowerShell, CMD), macOS (zsh, bash), and Linux distributions.
- **Strong Type Safety** – Full TypeScript typings ensure that developers receive compile‑time feedback on API usage.
- **Automated Tests** – Over 200 unit and integration tests guarantee consistent behavior across releases.

---

## Configuration

RTM relies on a single JSON configuration file located at `~/.rtm/config.json` (or `%USERPROFILE%\.rtm\config.json` on Windows). The file is created automatically on first run, but you can also edit it manually to fine‑tune the behavior of the manager. Below is a full example with comments explaining each field (the comments are for illustration only; JSON does not support comments, so you must remove them when editing).

```json
{
 "themeDirectory": "~/.rtm/themes", // Absolute or tilde‑expanded path where installed themes are stored.
 "defaultProfile": "default", // Name of the profile used when no explicit profile is supplied.
 "profiles": { // Collection of named profiles; each can have its own active theme.
    "default": {
      "activeTheme": "robrun-dark@2.3.1"
    },
    "high-contrast": {
      "activeTheme": "robrun-high-contrast@1.0.0"
    }
 },
 "registry": { // Built‑in registries; additional custom registries can be added.
    "official": {
      "type": "npm",
      "url": "https://registry.npmjs.org/robrun-themes"
    },
    "github": {
      "type": "github",
      "owner": "RobRunOrg",
      "repo": "theme-collection"
    }
 },
 "plugins": [ // Paths to user‑provided plugins (relative to config file or absolute).
    "./plugins/custom-source.js"
 ],
 "logLevel": "info", // Allowed values: error, warn, info, verbose, debug, silly.
 "outputFormat": "human", // Options: "human" (colored console) or "json".
 "autoUpdate": false // If true, RTM will check for newer versions of installed themes on each start.
}
```

### Important Configuration Keys

| Key | Description | Default |
|-----|-------------|---------|
| `themeDirectory` | Directory where RTM extracts theme packages. | `~/.rtm/themes` |
| `defaultProfile` | Fallback profile name used when a command does not specify a profile. | `"default"` |
| `profiles` | Map of profile names to their current active theme. | `{}` (empty) |
| `registry` | Pre‑configured sources for theme discovery. You can add as many as needed, each with a unique identifier. | `{}` |
| `plugins` | Array of file paths to JavaScript/TypeScript modules that extend RTM’s capabilities. | `[]` |
| `logLevel` | Controls the verbosity of console output. | `"info"` |
| `outputFormat` | Determines whether logs are human‑readable or JSON‑structured. | `"human"` |
| `autoUpdate` | When enabled, RTM will automatically fetch newer versions of installed themes on start‑up. | `false` |

After editing the file, run `rtm config validate` to ensure the JSON structure is correct. RTM will report any missing required fields or type mismatches.

---

## Usage Steps

Below is a step‑by‑step guide that covers the most common workflows. All commands are executed from a terminal where `rtm` is available on the `PATH`.

### 1. Install the CLI

```bash
npm install -g robrun-theme-manager
```

> *Note*: The global install adds the `rtm` executable to your system’s command search path. On Windows you may need to restart your terminal after installation.

### 2. Initialise the Configuration

```bash
rtm config init
```

- Creates `~/.rtm/config.json` with sensible defaults.
- Prompts you for optional customizations (theme directory, log level, etc.).

### 3. Discover Available Themes

```bash
rtm search --registry official --keyword dark
```

- Queries the `official` registry for themes whose metadata contains the word “dark”.
- Results are displayed in a table with columns: **Name**, **Version**, **Description**, **Author**.

### 4. Install a Theme

```bash
rtm install robrun-dark@latest
```

- Downloads the latest version of `robrun-dark` from the configured registries.
- Verifies the package integrity using SHA‑256 checksums supplied by the source.
- Extracts the theme into the `themeDirectory`.

You can also install a specific version:

```bash
rtm install robrun-dark@2.3.1
```

### 5. List Installed Themes

```bash
rtm list --all
```

- Shows every theme present in the local directory, including version numbers and installation dates.

### 6. Activate a Theme

```bash
rtm activate robrun-dark@2.3.1 --profile default
```

- Updates the `default` profile’s `activeTheme` entry in the configuration file.
- Copies the theme’s assets (CSS, images, fonts) into the RobRun runtime directory (`~/.robrun/assets`).
- Restarts the RobRun client automatically if the `--restart` flag is supplied.

### 7. Create a New Profile

```bash
rtm profile create high-contrast
rtm activate robrun-high-contrast@1.0.0 --profile high-contrast
```

- Allows you to maintain separate theme sets for different contexts (e.g., work vs. personal).

### 8. Update Themes

```bash
rtm update --all
```

- Checks each installed theme against its source registry.
- If a newer version exists, prompts you to confirm the upgrade.

### 9. Remove a Theme

```bash
rtm remove robrun-dark@2.3.1
```

- Deletes the theme’s folder from `themeDirectory`.
- If the removed theme was active in any profile, the profile’s `activeTheme` field is cleared.

### 10. Use Plugins (Advanced)

Assume you have written a plugin `./plugins/my-source.js` that fetches themes from a private API. Register it:

```bash
rtm plugin add ./plugins/my-source.js
```

Now you can search the new source:

```bash
rtm search --registry my-source --keyword corporate
```

---
