# WinForgeX INI Configuration Guide

This page provides detailed information on the various configuration options available in the WinForgeX INI file.

## Table of Contents

1. [System](#system)
2. [Activation](#activation)
3. [Applications](#applications)
4. [Fonts](#fonts)
5. [Google](#google)
6. [Office](#office)
7. [PowerSettings](#powersettings)
8. [Privacy](#privacy)
9. [Registry Add](#registry-add)
10. [Registry Remove](#registry-remove)
11. [Security](#security)
12. [Services](#services)
13. [Tasks](#tasks)
14. [Taskbar](#taskbar)
15. [Theme](#theme)
16. [Tweaks](#tweaks)
17. [WindowsUpdate](#windowsupdate)

## System

- **ComputerName**: Desired computer name.
  - Example: `"Test-Unit01"`
- **Locale**: Locale code.
  - Example: `"en-US"`
  - [List of Locale Codes](https://docs.microsoft.com/en-us/bingmaps/rest-services/common-parameters-and-types/supported-culture-codes)
- **Timezone**: Timezone ID.
  - Example: `"Pacific Standard Time"`
  - [List of Time Zones](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones)
- **DisableOneDrive**: Disables OneDrive.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableCopilot**: Disables Windows Copilot.
  - Options: `"TRUE"`, `"FALSE"`

## Activation

- **ProductKey**: Windows product key for activation.
  - Example: `"VK7JG-NPHTM-C97JM-9MPGT-3V66T"`
- **Version**: Windows version for activation.
  - Example: `"Pro"`

## Applications

- **PackageManager**: Defines the package manager to use (`"Winget"` or `"Chocolatey"`).
  - Example: `"Chocolatey"`
- **ChocolateyApps**: Comma-separated list of Chocolatey applications to install.
  - Example: `"NotepadPlusPlus,VLC,Steam,EpicGamesStore,Firefox"`
- **WingetAppManifest**: Path or URL to a JSON app manifest for Winget. Applications listed in the manifest will be installed.
  - Example: `"https://raw.githubusercontent.com/Graphixa/WinforgeX/main/appManifest.json"`

## Fonts

- **Fonts**: Comma-separated list of fonts to install from Google Fonts.
  - Example: `"roboto,opensans,lato,firasans"`

## Google

- **InstallGoogleDrive**: Whether to install Google Drive.
  - Options: `"TRUE"`, `"FALSE"`
- **InstallGoogleChrome**: Whether to install Google Chrome Enterprise.
  - Options: `"TRUE"`, `"FALSE"`
- **InstallGCPW**: Whether to install Google Credential Provider for Windows (GCPW).
  - Options: `"TRUE"`, `"FALSE"`
- **GCPW-EnrollmentToken**: GCPW enrollment token (required).
  - Example: `"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"`
- **DomainsAllowedToLogin**: Comma-separated list of domains allowed to log in.
  - Example: `"example.com,acme.com"`

## Office

- **LicenseKey**: Office license key.
  - Example: `"NMMKJ-6RK4F-KMJVX-8D9MJ-6MWKP"`
- **ProductID**: Office product ID.
  - Examples:
    - `"ProPlus2019Retail"`
    - `"O365ProPlusRetail"`
- **LanguageID**: Language ID.
  - Example: `"en-US"`
- **DisplayLevel**: Display level during installation.
  - Options: `"Full"`, `"None"`
- **SetupReboot**: Setup reboot option.
  - Options: `"Never"`, `"Always"`, `"IfRequired"`
- **Channel**: Update channel.
  - Options:
    - `"Current"`
    - `"MonthlyEnterprise"`
    - `"SemiAnnual"`
    - `"SemiAnnualTargeted"`
- **OfficeClientEdition**: Office client edition.
  - Options: `"32"`, `"64"`
- **UpdatesEnabled**: Enable or disable Office updates.
  - Options: `"TRUE"`, `"FALSE"`

## PowerSettings

- **PowerPlan**: Power plan to set.
  - Example: `"High performance"`
- **SleepTimeout**: Sleep timeout in minutes.
  - Example: `"30"`
- **HibernateTimeout**: Hibernate timeout in minutes.
  - Example: `"60"`

## Privacy

- **DisablePersonalisedAdvertising**: Disable personalized advertising.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableStartMenuTracking**: Disable tracking of programs in the Start menu.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableActivityHistory**: Disable activity history tracking.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableClipboardDataCollection**: Disable clipboard data collection.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableStartMenuSuggestions**: Disable suggestions in the Start menu.
  - Options: `"TRUE"`, `"FALSE"`

## Registry Add

- **Path**: Registry key path where the value should be added.
  - Example: `"HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"`
- **Name**: Registry value name.
  - Example: `"DisableLockScreenAppNotifications"`
- **Type**: Registry value type.
  - Options: `"String"`, `"DWord"`, `"Binary"`, `"MultiString"`, `"ExpandString"`, `"QWord"`
- **Value**: Registry value data.
  - Example: `"1"`

## Registry Remove

- **Path**: Registry key path from which the value should be removed.
  - Example: `"HKLM:\SOFTWARE\Policies\Microsoft\Windows\System"`
- **Name**: Registry value name.
  - Example: `"DisableLockScreenAppNotifications"`

## Security

- **UACLevel**: User Account Control level.
  - Example: `"5"` (Consent for non-Windows binaries)
- **ShowFileExtensions**: Show or hide file extensions.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableTelemetry**: Enable or disable telemetry.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableAutoPlay**: Disable AutoPlay and AutoRun.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableSMBv1**: Disable SMBv1 protocol.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableRemoteDesktop**: Disable Remote Desktop access.
  - Options: `"TRUE"`, `"FALSE"`
- **EnableBitlocker**: Enable or disable BitLocker encryption.
  - Options: `"TRUE"`, `"FALSE"`
- **BitlockerTarget**: Drive or partition for BitLocker.
  - Example: `"C:\"`

## Services

- **Microsoft-Hyper-V-All**: Enable or disable Hyper-V.
  - Options: `"enabled"`, `"disabled"`
- **Containers-DisposableClientVM**: Enable or disable Disposable Client VM containers.
  - Options: `"enabled"`, `"disabled"`
- **Microsoft-RemoteDesktopConnection**: Enable or disable Remote Desktop Connection.
  - Options: `"enabled"`, `"disabled"`
- **VirtualMachinePlatform**: Enable or disable Virtual Machine Platform.
  - Options: `"enabled"`, `"disabled"`
- **Microsoft-Windows-Subsystem-Linux**: Enable or disable WSL (Windows Subsystem for Linux).
  - Options: `"enabled"`, `"disabled"`
- **Containers**: Enable or disable Windows containers.
  - Options: `"enabled"`, `"disabled"`

## Tasks

- **AutoShutdownTask**: Path or URL to the task XML file for the AutoShutdown task.
  - Example: `"https://raw.githubusercontent.com/Graphixa/WinforgeX/main/Tasks/AutoShutdown.xml"`
- **TaskFile2**: Path to the second task XML file.
  - Example: `"C:\Tasks\Task2.xml"`
- **TaskFile3**: Path to the third task XML file on a network share.
  - Example: `"\\NETWORKSHARE\TASKS\Task3.xml"`
- **TaskRepository**: URL to a repository (GitHub or ZIP) containing multiple task XML files.
  - Example: `"https://github.com/Graphixa/WinforgeX/tree/main/Tasks/"`

## Taskbar

- **TaskbarAlignment**: Set Taskbar alignment.
  - Options: `"Left"`, `"Center"`
- **DisableMeetNow**: Disable the "Meet Now" icon.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableWidgets**: Disable Taskbar widgets (Weather, News, etc.).
  - Options: `"TRUE"`, `"FALSE"`
- **DisableTaskView**: Disable the Task View button.
  - Options: `"TRUE"`, `"FALSE"`
- **DisableSearch**: Disable online search in the Taskbar.
  - Options: `"TRUE"`, `"FALSE"`

## Theme

- **DarkMode**: Enable or disable dark mode.
  - Options: `"TRUE"`, `"FALSE"`
- **DesktopIconSize**: Set the size of desktop icons.
  - Options: `"Small"`, `"Medium"`, `"Large"`
- **TransparencyEffects**: Enable or disable transparency effects.
  - Options: `"TRUE"`, `"FALSE"`
- **WallpaperPath**: Path or
