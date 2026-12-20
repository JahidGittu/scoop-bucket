<p>
  <img src="https://raw.githubusercontent.com/JahidGittu/Git-Multiverse/main/assets/brand/logo-512.png" alt="GitMultiverse Logo" width="56" height="56" />
</p>

# GitMultiverse Scoop Bucket (`Windows`)

Official [Scoop](https://scoop.sh/) bucket for **[GitMultiverse](https://github.com/JahidGittu/Git-Multiverse)** (`gitm` CLI, `gitmultiverse-server`, and `git-interceptor`), updated automatically on each release with SHA-256 checksums.

[![Release](https://img.shields.io/github/v/release/JahidGittu/Git-Multiverse?display_name=tag&sort=semver)](https://github.com/JahidGittu/Git-Multiverse/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](https://github.com/JahidGittu/Git-Multiverse/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20(x64%20%7C%20arm64)-0078D4)](https://github.com/JahidGittu/Git-Multiverse/releases/latest)

---

## Video Walkthrough (Bangla)

https://github.com/user-attachments/assets/d8a22ead-249c-47b3-afdb-d86ba8c29442

> **Full HD (1080p):** [Download / Watch `GitMultiverse-Demo-BN-1080p.mp4`](https://github.com/JahidGittu/Git-Multiverse/releases/download/v3.0.0/GitMultiverse-Demo-BN-1080p.mp4) · বাংলা প্রোডাক্ট ওভারভিউ; বিস্তারিত ফিচার স্ট্যাটাস ও সিকিউরিটি সীমারেখার জন্য মূল [GitMultiverse README](https://github.com/JahidGittu/Git-Multiverse#feature-status-v300) দেখুন।

---

## Install on Windows via Scoop

```powershell
scoop bucket add gitmultiverse https://github.com/JahidGittu/scoop-bucket
scoop install gitmultiverse
```

Verify installation:

```powershell
gitm version
gitm doctor
```

Update later:

```powershell
scoop update gitmultiverse
```

### Included Binaries (`gitmultiverse.json`)

| Binary | Purpose |
| --- | --- |
| `gitm.exe` | Primary multi-account Git, encrypted `.env` vault, pre-AI checkpoint, and `.gmshelf` CLI |
| `gitmultiverse-server.exe` | Local API server binary |
| `git-interceptor.exe` | Opt-in experimental `PATH` Git wrapper |

Want the **Desktop Workbench GUI (`.exe` installer)** as well? Download `GitMultiverse-Windows-amd64-<version>.exe` from [GitHub Releases](https://github.com/JahidGittu/Git-Multiverse/releases/latest).
