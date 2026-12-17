<img width="1914" height="1037" alt="Screenshot 2026-12-17 235013" src="https://github.com/user-attachments/assets/5bbbcd0c-e3af-479e-aada-d63d346dce66" />
<div align="center">

# ◈ NEXUS FULL
### FUTURISTIC WINDOWS OPTIMIZATION HUD

**Developed by Lord Mina Ehab Victor**

A powerful bilingual Windows optimization toolkit built with PowerShell 5.1 and WPF.

An all-in-one solution for system optimization, gaming performance, privacy control, Windows debloating, maintenance, and recovery — wrapped in a futuristic HUD interface.

<br>

![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Language](https://img.shields.io/badge/Language-Arabic%20%7C%20English-16A085?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-00C853?style=for-the-badge)

<br>

### SYSTEM INTERFACE

<img src="assets/screenshot.png" alt="NEXUS FULL HUD Interface" width="95%">

<br>

**CONTROL YOUR SYSTEM. OPTIMIZE YOUR EXPERIENCE.**

</div>

---

## ◈ TABLE OF CONTENTS

- [Overview](#-overview)
- [Core Features](#-core-features)
- [Optimization Modules](#-optimization-modules)
- [Security Levels](#-security-levels)
- [Backup & Recovery](#-backup--recovery)
- [Installation](#-installation)
- [How to Use](#-how-to-use)
- [Important Notes](#-important-notes)
- [Disclaimer](#-disclaimer)
- [Developer](#-developer)

---

## ◈ OVERVIEW

**NEXUS FULL** is a comprehensive Windows optimization and system management toolkit designed to give users greater control over their operating system.

Built using **Windows PowerShell 5.1**, **WPF**, and **XAML**, it combines multiple Windows tweaking, privacy, maintenance, and troubleshooting operations into one centralized interface.

Instead of manually navigating through dozens of Windows settings, NEXUS FULL provides a unified dashboard where users can inspect, select, and apply supported system modifications.

### Design Philosophy

- Performance without unnecessary complexity.
- Privacy without breaking essential Windows functionality.
- Customization with user control.
- Recovery options before major modifications.
- Clear explanations before executing system changes.

---

## ◈ CORE FEATURES

| Feature | Description |
|:---|:---|
| Futuristic HUD | Dark WPF interface with a modern dashboard. |
| Dual Language | Instant Arabic and English interface switching. |
| Live Search | Search and filter available tweaks. |
| Intel Description | Detailed explanations for individual settings. |
| System Log | Monitor executed operations and their results. |
| Security Indicators | Color-coded risk classification. |
| Backup System | Save supported configuration changes as JSON. |
| Undo Support | Restore supported settings using saved backups. |
| Restore Point | Create Windows System Restore Points. |
| Auto Elevation | Automatically request administrator privileges. |

---

## ◈ OPTIMIZATION MODULES

### 01. CPU & GPU

Hardware and gaming-related system optimizations.

- Hardware Accelerated GPU Scheduling (HAGS).
- Windows Game Mode.
- Disable Game DVR.
- High Performance power plan.
- CPU Core Parking management.
- Disable CPU Turbo Boost.
- Multiplane Overlay (MPO) management.

### 02. GAMING & NETWORK

Network and input-related adjustments.

- Disable Mouse Acceleration (1:1 Input).
- TCP NoDelay configuration.
- IPv4 / IPv6 configuration.
- Teredo management.
- DNS Cache flushing.

### 03. PRIVACY

Reduce unnecessary Windows data collection and tracking.

- Disable Advertising ID.
- Reduce Telemetry.
- Manage Activity History.
- Location Services management.
- Typing and handwriting data settings.
- Companion-related services.
- Windows Platform Binary Table (WPBT) management.

### 04. ADS & CLUTTER

Remove unnecessary recommendations and promotional content.

- Remove web search suggestions from Start.
- Disable suggested applications.
- Disable Lock Screen advertisements.
- Disable Microsoft Store suggestions.
- Manage Windows Consumer Features.
- Disable post-update welcome experiences.

### 05. UI & PERFORMANCE

Customize Windows appearance and user experience.

- Disable Widgets.
- Reduce animations and transparency.
- Show file extensions.
- Enable End Task in the taskbar.
- Show hidden files.
- Manage background applications.
- Restore the classic Windows 11 context menu.
- Customize Start Menu layout.
- Disable automatic folder type discovery.
- Hide Home and Gallery from File Explorer.
- Manage taskbar notifications and calendar.
- Optimize visual effects for performance.
- Manage Windows AI and Copilot features.

### 06. SERVICES & STORAGE

Manage background services and storage-related features.

- Manage unnecessary services.
- Disable Delivery Optimization P2P sharing.
- Manage Print Spooler.
- Manage Windows Search Indexing.
- Manage Xbox services.
- Disable Hibernation.
- Manage Storage Sense.
- Configure Service Host (svchost) grouping.

### 07. FIXES & PANELS

Built-in Windows maintenance and troubleshooting tools.

- Create System Restore Point.
- Run System File Checker (SFC).
- Reset Winsock.
- Reset TCP/IP.
- Flush DNS.
- Repair Windows Update services.
- Repair WinGet.
- Open Control Panel.
- Open Power Options.
- Open System Properties.

### 08. DEEP CLEANUP

Free up storage space and remove unnecessary temporary files.

- Delete temporary files.
- Clean Windows Update cache.
- Run Disk Cleanup for drive C:.
- Empty Recycle Bin.

**Warning:** Deep cleanup operations may permanently delete selected files.

### 09. REMOVE APPS

Remove selected preinstalled Windows applications for the current user.

Supported applications include:

- Microsoft News.
- Weather.
- Get Help.
- Tips.
- Solitaire.
- Office Hub.
- Feedback Hub.
- Movies & TV.
- People.
- Maps.
- Clipchamp.
- Copilot.

Applications may be reinstalled through Microsoft Store when available.

---

## ◈ SECURITY LEVELS

Every tweak is classified according to its potential impact.

| Indicator | Level | Description |
|:---:|:---|:---|
| 🟢 | SAFE | Generally low-risk configuration changes. |
| 🟡 | CAUTION | Review before applying; may affect system behavior. |
| 🔴 | ADVANCED | Advanced modifications that may affect hardware, stability, or system functionality. |

**Important:** These indicators are guidance, not a guarantee of safety. Actual impact depends on the Windows version, hardware, drivers, and system configuration.

---

## ◈ BACKUP & RECOVERY

NEXUS FULL includes backup and recovery functionality for supported modifications.

### Backup Location

```text
%ProgramData%\MinaTweaks
```

### Backup Format

```text
JSON
```

### Recovery Features

- Save supported original configuration values.
- Restore supported settings.
- Create Windows System Restore Points.
- Recover selected modifications when a compatible backup exists.

**Note:** Not every operation is reversible. Restore Points and JSON backups do not guarantee recovery from every system problem.

---

## ◈ INSTALLATION

### Requirements

- Windows 10 or Windows 11.
- Windows PowerShell 5.1.
- Administrator privileges.
- WPF support.
- A working Windows installation.

### Step 1 — Download

Download or clone this repository:

```powershell
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### Step 2 — Open PowerShell

Run Windows PowerShell 5.1 as Administrator.

### Step 3 — Execute

Navigate to the downloaded project directory:

```powershell
cd YOUR_REPOSITORY
```

Execute the script:

```powershell
.\MINA.ps1
```

If script execution is blocked, review your PowerShell execution policy and use an appropriate temporary policy for the current process rather than changing the system-wide policy unnecessarily.

---

## ◈ HOW TO USE

1. Launch NEXUS FULL with Administrator privileges.
2. Browse the available optimization categories.
3. Select the tweaks you want to apply.
4. Read the description in `INTEL // DESCRIPTION`.
5. Review the risk indicator.
6. Create a Restore Point before significant modifications.
7. Click **Apply Selected**.
8. Monitor execution through `SYSTEM LOG`.
9. Restart Windows when required.

**Recommendation:** Do not blindly apply every available tweak. Select only the modifications that match your actual needs.

---

## ◈ IMPORTANT NOTES

- Some modifications require restarting Windows.
- Certain settings may not be available on every Windows version.
- Registry modifications can affect system behavior.
- Disabling services may break dependent functionality.
- Gaming performance improvements are hardware-dependent and not guaranteed.
- Some optimizations may have no measurable benefit on modern systems.
- Always review advanced modifications before execution.

---

## ◈ DISCLAIMER

NEXUS FULL is provided for educational and personal system-management purposes.

The developer is not responsible for:

- Data loss.
- Operating system instability.
- Application compatibility issues.
- Unexpected system behavior.
- Problems resulting from incorrect configuration changes.

Always create appropriate backups before applying advanced system modifications.

**USE AT YOUR OWN RISK.**

---

## ◈ DEVELOPER

<div align="center">

### LORD MINA EHAB VICTOR

**Developer | Engineering Student | Windows Optimization Enthusiast**

Building tools to make Windows more customizable, manageable, and efficient.

<br>

**PROJECT: NEXUS FULL**

*ENGINEERED WITH PRECISION. CONTROLLED BY YOU.*

</div>

---

<div align="center">

**© 2026 Lord Mina Ehab Victor. All Rights Reserved.**

</div>
