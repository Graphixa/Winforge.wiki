# WinForgeX Configuration Script Knowledge Base

This page provides detailed information on the various configuration options available in the WinForgeX INI file.

## Table of Contents

1. [System](#system)
2. [Applications](#applications)
3. [Fonts](#fonts)
4. [Office](#office)
5. [Backgrounds](#backgrounds)
6. [Registry Add](#registry-add)
7. [Registry Remove](#registry-remove)
8. [Network](#network)
9. [PowerSettings](#powersettings)
10. [SoftwareUpdates](#softwareupdates)
11. [SecuritySettings](#securitysettings)
12. [EnvironmentVariables](#environmentvariables)
13. [GoogleGCPW](#googlegcpw)
14. [Tasks](#tasks)

## System

- **ComputerName**: Desired computer name.
  - Example: `"MyComputer"`
- **Locale**: Locale code.
  - Example: `"en-US"`
  - [List of Locale Codes](https://docs.microsoft.com/en-us/bingmaps/rest-services/common-parameters-and-types/supported-culture-codes)
- **Timezone**: Timezone ID.
  - Example: `"Pacific Standard Time"`
  - [List of Time Zones](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-time-zones)

## Applications

- **Apps**: Comma-separated list of applications to install via winget.
  - Example: `"notepad++,googlechrome,vlc"`
  - Use the exact ID of the application in winget.

## Fonts

- **Fonts**: Comma-separated list of fonts to install from Google Fonts.
  - Example: `"Roboto,OpenSans,Lato"`

## Office

- **LicenseKey**: Office license key.
  - Example: `"XXXXX-XXXXX-XXXXX-XXXXX-XXXXX"`
- **ProductID**: Office product ID.
  - Examples:
    - `"ProPlus2019Retail"`
    - `"ProPlus2021Retail"`
    - `"ProPlus2016Retail"`
    - `"O365ProPlusRetail"`
- **LanguageID**: Language ID.
  - Example: `"en-US"`
- **UpdatesEnabled**: Enable or disable updates.
  - Options: `"TRUE"`, `"FALSE"`
- **DisplayLevel**: Display level.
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

## Backgrounds

- **WallpaperPath**: Path to the wallpaper image.
  - Example: `"C:\Path\To\Wallpaper.jpg"`
- **LockScreenPath**: Path to the lock screen image.
  - Example: `"C:\Path\To\LockScreen.jpg"`

## Registry Add

- **KeyName**: Registry key path.
  - Example: `"HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\System"`
- **Value**: Registry value name.
  - Example: `"DisableLockScreenAppNotifications"`
- **Type**: Registry value type.
  - Example: `"REG_DWORD"`
- **Data**: Registry value data.
  - Example: `"1"`

## Registry Remove

- **KeyName**: Registry key path.
  - Example: `"HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\System"`
- **Value**: Registry value name.
  - Example: `"DisableLockScreenAppNotifications"`

## Network

- **IPAddress**: IP address.
  - Example: `"192.168.1.100"`
- **SubnetMask**: Subnet mask.
  - Example: `"255.255.255.0"`
- **Gateway**: Gateway.
  - Example: `"192.168.1.1"`
- **DNS1**: Primary DNS.
  - Example: `"8.8.8.8"`
- **DNS2**: Secondary DNS.
  - Example: `"8.8.4.4"`

## PowerSettings

- **PowerPlan**: Power plan.
  - Example: `"High performance"`
- **SleepTimeout**: Sleep timeout in minutes.
  - Example: `"30"`
- **HibernateTimeout**: Hibernate timeout in minutes.
  - Example: `"60"`

## SoftwareUpdates

- **AutoUpdatesEnabled**: Enable or disable automatic updates.
  - Options: `"TRUE"`, `"FALSE"`

## SecuritySettings

- **UACLevel**: User Account Control (UAC) level.
- **WindowsDefenderEnabled**: Enable or disable Windows Defender.
  - Options: `"TRUE"`, `"FALSE"`

## EnvironmentVariables

- **VariableName**: Value of the environment variable.
  - Example: `"CompanyName=MyCompany"`

## GoogleGCPW

- **DomainsAllowedToLogin**: Comma-separated list of domains allowed to log in.
  - Example: `"example.com,anotherdomain.com"`
- **EnrollmentToken**: GCPW enrollment token.
  - Example: `"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"`

## Tasks

- **TaskFile**: Path or URL to the task XML file.
  - Example: `"https://www.github.com/Acme/Winforge/Tasks/autologoff.xml"`
