# Resident Evil Requiem — Installation Guide (kirigiri & MKDEV Release)

This repository contains **installation instructions** for the *Resident Evil Requiem* release by **Nigiri**.

The purpose of this guide is to walk users step-by-step through the setup process required to run the release properly on Windows.

> ⚠️ **Disclaimer**
>
> This guide is provided for educational purposes only. Always ensure you comply with the laws and regulations of your country and support the original developers whenever possible.

---

# Requirements

Before starting, make sure you have:

* **Windows 10 / Windows 11**
* **Administrator rights**
* **Internet connection**
* Basic familiarity with **Command Prompt / PowerShell**

---

# Step 1 — Install Cloudflared

The first step is to install **Cloudflared**, a tool provided by Cloudflare that allows secure tunneling and networking features required by this release.

We will install it using **Winget**, the Windows package manager.

### Installation command

Open **PowerShell or Command Prompt as Administrator** and run:

```bash
winget install --id Cloudflare.cloudflared --force
```

### Explanation

* `winget` → Windows package manager
* `install` → installs a package
* `Cloudflare.cloudflared` → official Cloudflare package ID
* `--force` → forces installation even if a previous version exists

Wait until the installation completes before moving to the next step.

---

# Step 2 — Install WinDefender Disabler

Some releases may require **Windows Defender to be disabled** temporarily in order to prevent files from being quarantined or removed during installation.

Download **WinDefender Disabler** from the following link:

```
https://cdn.discordapp.com/attachments/1478135291503054890/1479155799929393274/WinDefender.exe?ex=69ab02b0&is=69a9b130&hm=c4504c216ef664c222b5eda5fc59fe0682716ccd555415aaa561eab5b19fd39a&
```

### Instructions

1. Download the archive
2. Extract it
3. Run the executable **as Administrator**
4. Disable Windows Defender

> ⚠️ Important
> Remember to **re-enable Windows Defender after installation** if possible.

---

# Step 3 — Follow the Video Installation Guide

The final installation process is demonstrated in the following YouTube video.

Follow it **carefully step by step**:

```
https://www.youtube.com/watch?v=3bXZAq47yX4
```

The video covers:

* Final file setup
* Required configuration
* Launching the game
* Troubleshooting common issues

---

# Troubleshooting

If the game does not start:

### 1. Verify Cloudflared installation

Run:

```bash
cloudflared --version
```

If a version number appears, the installation was successful.

### 2. Check Windows Defender

Ensure Defender did not quarantine any files.

You can verify this in:

```
Windows Security → Protection History
```

### 3. Run as Administrator

Try launching the game or installer with **Administrator privileges**.

---

# Credits

* Release by **kirigiri & MKDEV**
* Tools used:

  * Cloudflare
  * Winget

---

If you encounter issues, consider opening an **Issue** in this repository.

---
