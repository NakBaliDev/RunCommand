<div align="center">

# RunCommand++

**A lightweight, supercharged command launcher for Windows — a powerful alternative to the built-in `Win + R` Run dialog.**

Developed by [**DevataKom**](https://devatakom.web.id)

![Platform](https://img.shields.io/badge/Platform-Windows%207%2B-0078D6?style=flat-square&logo=windows&logoColor=white)
![Alternative](https://img.shields.io/badge/Alternative%20to-Win%20%2B%20R-4B5563?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-orange?style=flat-square)
[![Website](https://img.shields.io/badge/Website-devatakom.web.id-1F2937?style=flat-square)](https://devatakom.web.id)

[Key Features](#-key-features) •
[Use Cases](#-use-cases) •
[Getting Started](#-getting-started) •
[Usage](#-usage) •
[Security Notice](#-security-notice)

</div>

---

## Overview

**RunCommand++** goes beyond launching standard commands and applications. It gives you full control over **execution privilege levels**, **favorite command management**, **command history**, and **instant `.lnk` shortcut creation** — all accessible from anywhere via a customizable global hotkey.

> **Note:** RunCommand++ is **not open source**. This repository does not contain
> the application's source code. It serves only as the official page for the
> application. Downloads and information are provided through the
> [Releases](../../releases) page and the
> [official website](https://www.devatakom.web.id/runcommand/).

<!-- Optional: Uncomment and replace with your own screenshot -->

<div align="center">
  <img src="docs/screenshot.png" alt="RunCommand++ Preview" width="720" />
</div>


---

## ✨ Key Features

### 1. Multi-Level Privilege Execution
Launch commands, scripts, or applications under the exact security context you need in a single click or selection:

| Privilege Level | Security Context | Typical Use |
| :--- | :--- | :--- |
| **Standard User** | Normal user privileges | Daily apps, tools, and user-level scripts |
| **Administrator** | UAC elevation (`Run as Administrator`) | System configuration, installs, and admin consoles |
| **SYSTEM** | `NT AUTHORITY\SYSTEM` | Advanced maintenance and deep troubleshooting |
| **TrustedInstaller** | Windows Resource Protection owner | Accessing or modifying protected system files and registry keys |

### 2. Instant Shortcut Creator (`.lnk`)
Convert any command — complete with its **arguments** and **privilege level** — into a standalone Windows shortcut (`.lnk`). Pin or place it on your **Desktop**, **Start Menu**, or **Taskbar** for one-click execution anytime without reopening RunCommand++.

### 3. Favorite Commands Management
Save frequently used commands, application paths, or scripts to your **Favorites** list. Skip retyping long or complex commands — simply pick an entry from Favorites and run it.

### 4. Global Hotkey (Show / Hide)
Summon or hide the RunCommand++ window instantly from anywhere on your screen using a customizable global keyboard shortcut.

### 5. Additional Productivity Features
- **Command History** — Tracks previously executed commands for quick recall.
- **Arguments & Working Directory Support** — Configure custom launch parameters and working directories per execution.
- **Quick File Browser (`Browse`)** — Pick `.exe`, `.bat`, `.ps1`, `.msc`, or document files directly via a file dialog without memorizing paths.
- **Environment Variable Expansion** — Expands standard Windows environment variables such as `%appdata%`, `%temp%`, and `%systemroot%`.
- **System Tray Mode** — Stays ready in the background with minimal memory usage for instant hotkey access.

---

## 🧭 Use Cases

- **System Administrators & IT Support**
  - Quickly launch `cmd.exe`, `powershell.exe`, `regedit.exe`, or `services.msc` with Administrator, `SYSTEM`, or `TrustedInstaller` privileges when repairing permission-locked system components.
  - Keep network diagnostic commands and routine maintenance scripts organized in Favorites.
- **Developers & Power Users**
  - Create dedicated `.lnk` files to launch build scripts, local servers, or CLI tools with specific arguments and Administrator elevation directly from the Desktop.
  - Replace the built-in `Win + R` dialog with a launcher featuring command history and organized favorites.
- **Troubleshooting & Stubborn File Removal**
  - Launch an alternative file manager or terminal as `SYSTEM` or `TrustedInstaller` to clean up leftover system files, services, or registry keys that cannot be deleted by a standard Administrator account.
- **Daily Workflow Automation**
  - Summon RunCommand++ with a hotkey, pick a favorite command (such as opening work tools or running a cleanup script), and hide it again in seconds without breaking focus.

---

## 🚀 Getting Started

### Requirements
- **OS:** Windows 7 or later (Windows 7 / 8 / 8.1 / 10 / 11)

### Installation
1. Download the latest release from the [Releases](https://github.com/NakBaliDev/RunCmd/releases) page.
2. Run the installer or extract the portable archive to a folder of your choice.
3. Launch `RunCmd.exe`.

---

## ⚡ Usage

1. Press your **global hotkey** (or click the **system tray icon**) to show RunCommand++.
2. Type a command, choose from **History** / **Favorites**, or click **Browse** to select a file.
   - Standard environment variables are expanded automatically, e.g.:
     ```text
     %systemroot%\System32\cmd.exe
     %appdata%
     %temp%
     ```
3. *(Optional)* Set custom **arguments** and a **working directory**.
4. Select the desired **privilege level** (`Standard User`, `Administrator`, `SYSTEM`, or `TrustedInstaller`).
5. Click **Run** to execute immediately, **Add to Favorites** for later, or **Create Shortcut (`.lnk`)** to export it for one-click access.

---

## ⚠️ Security Notice

> [!WARNING]
> Running processes as **`SYSTEM`** or **`TrustedInstaller`** bypasses standard Windows permission boundaries and can damage your operating system if misused. Only run trusted commands and applications under elevated privileges, and double-check paths, arguments, and registry changes before executing.

---

## Donate

If you find this project helpful and would like to support its continued development, consider buying me a coffee or making a donation via Ko-fi or PayPal.

I am currently developing this project on a PC with an **Intel Pentium Dual E2180 @ 2.00 GHz** and **4 GB RAM**, which severely limits resources for building and testing across different platforms. Every contribution goes directly toward upgrading to a new PC so I can develop faster, run proper multi-platform tests, and keep maintaining this project reliably.

<p align="left">
  <a href="https://ko-fi.com/putudedy">
    <img src="https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
  <a href="https://paypal.me/DedyAstra">
    <img src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" />
  </a>
</p>

Not able to donate? Giving this repo a ⭐ star, reporting bugs, sharing feedback. Thank you for your support!

## 💬 Feedback & Bug Reports

Have you found a bug or want to suggest a feature? Please open an [issue](https://github.com/NakBaliDev/RunCmd/issues) in this repository or visit [devatakom.web.id](https://devatakom.web.id).

*(This repository is used for releases, documentation, and issue tracking only.)*

---

## 📄 License

**RunCommand++** is proprietary (closed-source) software developed by [**DevataKom**](https://devatakom.web.id). All rights reserved.

Copyright © 2026 [DevataKom](https://devatakom.web.id). Unauthorized copying, modification, reverse engineering, or redistribution of this software is prohibited without explicit permission.
