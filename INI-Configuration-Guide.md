# WinForgeX INI Configuration Guide

This page provides detailed information on the various configuration options available in the WinForgeX INI file. Each section includes examples and explanations for easy setup.

---

## Table of Contents

1. [System](#system)
2. [Activation](#activation)
3. [Applications](#applications)
4. [Fonts](#fonts)
5. [Google](#google)
6. [Office](#office)
7. [Power Settings](#power-settings)
8. [Privacy](#privacy)
9. [Registry Add](#registry-add)
10. [Registry Remove](#registry-remove)
11. [Security](#security)
12. [Services](#services)
13. [Tasks](#tasks)
14. [Taskbar](#taskbar)
15. [Theme](#theme)
16. [Tweaks](#tweaks)
17. [Windows Update](#windows-update)

---

## System

This section covers basic system configurations such as computer name, locale, and time zone.

- **ComputerName**: Set the desired computer name.  
  _Example_: `"Test-Unit01"`

- **Locale**: Set the locale for the system.  
  _Example_: `"en-US"`  
  [List of Locale Codes](https://docs.microsoft.com/en-us/bingmaps/rest-services/common-parameters-and-types/supported-culture-codes)

- **Timezone**: Specify the timezone ID.  
  _Example_: `"Pacific Standard Time"`  
  [List of Time Zones](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones)

- **DisableOneDrive**: Enable or disable OneDrive.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DisableCopilot**: Enable or disable Windows Copilot.  
  _Options_: `"TRUE"`, `"FALSE"`

---

## Activation

Use this section to activate your version of Windows.

- **ProductKey**: Your Windows product key for activation.  
  _Example_: `"VK7JG-NPHTM-C97JM-9MPGT-3V66T"`

- **Version**: The Windows version to activate.  
  _Example_: `"Pro"`

---

## Applications

This section configures which applications will be installed on the system.

- **PackageManager**: Choose between `Winget` or `Chocolatey` to manage app installations.  
  _Example_: `"Chocolatey"`

- **ChocolateyApps**: Comma-separated list of apps to install via Chocolatey.  
  _Example_: `"NotepadPlusPlus,VLC,Steam"`

- **WingetAppManifest**: Provide a URL to the JSON manifest file for Winget.  
  _Example_: `"https://example.com/appManifest.json"`

---

## Fonts

Install Google Fonts using this section.

- **Fonts**: Comma-separated list of fonts to install.  
  _Example_: `"roboto,opensans,lato"`

---

## Google

Configure Google services like Google Drive, Chrome, and GCPW.

- **InstallGoogleDrive**: Install Google Drive on the system.  
  _Options_: `"TRUE"`, `"FALSE"`

- **InstallGoogleChrome**: Install Google Chrome Enterprise.  
  _Options_: `"TRUE"`, `"FALSE"`

- **InstallGCPW**: Install Google Credential Provider for Windows.  
  _Options_: `"TRUE"`, `"FALSE"`

- **GCPW-EnrollmentToken**: Required token for GCPW enrollment.  
  _Example_: `"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"`

- **DomainsAllowedToLogin**: Comma-separated list of domains allowed to log in via GCPW.  
  _Example_: `"example.com,acme.com"`

---

## Office

Install and configure Microsoft Office.

- **LicenseKey**: Microsoft Office license key.  
  _Example_: `"NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP"`

- **ProductID**: Set the Office product ID.  
  _Examples_: `"ProPlus2019Retail"`, `"O365ProPlusRetail"`

- **DisplayLevel**: Display level during installation.  
  _Options_: `"Full"`, `"None"`

- **OfficeClientEdition**: Set the Office client edition.  
  _Options_: `"32"`, `"64"`

---

## Power Settings

Control power settings such as power plans, sleep, and hibernate timeouts.

- **PowerPlan**: Set the power plan.  
  _Example_: `"High performance"`

- **SleepTimeout**: Set the sleep timeout (in minutes).  
  _Example_: `"30"`

- **HibernateTimeout**: Set the hibernate timeout (in minutes).  
  _Example_: `"60"`

---

## Privacy

Disable data collection features for enhanced privacy.

- **DisablePersonalisedAdvertising**: Disable personalized ads.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DisableStartMenuTracking**: Disable Start Menu tracking.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DisableClipboardDataCollection**: Disable clipboard data collection.  
  _Options_: `"TRUE"`, `"FALSE"`

---

## Registry Add

Add custom registry entries.

- **Path**: Registry key path where the value should be added.  
  _Example_: `"HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"`

- **Name**: Registry value name.  
  _Example_: `"DisableLockScreenAppNotifications"`

- **Type**: Registry value type.  
  _Example_: `"DWord"`

- **Value**: Registry value data.  
  _Example_: `"1"`

---

## Registry Remove

Remove registry entries.

- **Path**: Registry key path to remove.  
  _Example_: `"HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"`

- **Name**: Registry value name.  
  _Example_: `"DisableLockScreenAppNotifications"`

---

## Security

Control security-related features like UAC, telemetry, and remote access.

- **UACLevel**: Set the User Account Control level.  
  _Example_: `"5"` (Consent for non-Windows binaries)

- **ShowFileExtensions**: Show or hide file extensions.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DisableTelemetry**: Disable telemetry data collection.  
  _Options_: `"TRUE"`, `"FALSE"`

- **EnableBitlocker**: Enable or disable BitLocker encryption.  
  _Options_: `"TRUE"`, `"FALSE"`

- **BitlockerTarget**: Specify the drive for BitLocker.  
  _Example_: `"C:\"`

---

## Services

Enable or disable Windows services and optional features.

- **Microsoft-Hyper-V-All**: Enable or disable Hyper-V.  
  _Options_: `"enabled"`, `"disabled"`

- **VirtualMachinePlatform**: Enable or disable Virtual Machine Platform.  
  _Options_: `"enabled"`, `"disabled"`

---

## Tasks

Import scheduled tasks from XML files or GitHub repositories.

- **AutoShutdownTask**: Provide a path or URL to the task XML file.  
  _Example_: `"https://example.com/tasks/AutoShutdown.xml"`

- **TaskRepository**: Provide a URL to a GitHub repository containing task XML files.  
  _Example_: `"https://github.com/Graphixa/WinforgeX/tree/main/Tasks/"`

---

## Taskbar

Customize the Taskbar features.

- **TaskbarAlignment**: Set the Taskbar alignment.  
  _Options_: `"Left"`, `"Center"`

- **DisableMeetNow**: Disable the Meet Now icon.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DisableWidgets**: Disable Taskbar widgets.  
  _Options_: `"TRUE"`, `"FALSE"`

---

## Theme

Customize the system theme.

- **DarkMode**: Enable or disable dark mode.  
  _Options_: `"TRUE"`, `"FALSE"`

- **DesktopIconSize**: Set the size of desktop icons.  
  _Options_: `"Small"`, `"Medium"`, `"Large"`

- **TransparencyEffects**: Enable or disable transparency effects.  
  _Options_: `"TRUE"`, `"FALSE"`

- **WallpaperPath**: Set the path or URL to the wallpaper image.  
  _Example_: `"https://example.com/wallpaper.jpg"`

- **LockScreenPath**: Set the path or URL to the lock screen image.  
  _Example_: `"https://example.com/lockscreen.jpg"`

---

## Tweaks

Configure miscellaneous tweaks.

- **ClassicRightClickMenu**: Enable or disable the classic right-click menu in Windows.  
  _Options_: `"TRUE"`, `"FALSE"`

- **EnableGodMode**: Enable or disable God Mode folder on the desktop.  
  _Options_: `"TRUE"`, `"FALSE"`

---

## Windows Update

Configure Windows Update settings.

- **NoAutoUpdate**: Disable automatic Windows updates.  
  _Options_: `"TRUE"`, `"FALSE"`

- **AUOptions**: Set the Windows Update behavior.  
  _Options_:
  - `1`: Never check for updates
  - `2`: Check for updates, but don’t install
  - `3`: Download updates, but don’t install
  - `4`: Download and install updates automatically

- **AutoInstallMinorUpdates**: Automatically install minor updates.  
  _Options_: `"TRUE"`, `"FALSE"`

- **ScheduledInstallDay**: Set the day for scheduled installations (1 = Sunday).  
  _Example_: `"1"`

- **ScheduledInstallTime**: Set the time for scheduled installations (24-hour format).  
  _Example_: `"3"`
