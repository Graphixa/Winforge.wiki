# WinForgeX Wiki

Welcome to the WinForgeX Wiki! This documentation will guide you through the features, usage, and configuration of the WinForgeX script.

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Running the Script](#running-the-script)
5. [INI File Format](#ini-file-format)
6. [Example INI File](#example-ini-file)
7. [Parameter Options](#parameter-options)
8. [Creating Your Own Apps Configuration](#creating-your-own-apps-configuration)
9. [Creating Your Own Settings Configuration](#creating-your-own-settings-configuration)
10. [Contributing](#contributing)
11. [License](#license)
12. [Acknowledgments](#acknowledgments)
13. [Disclaimer](#disclaimer)

## Overview

WinForgeX is a PowerShell script designed to simplify and enhance the process of configuring Windows machines. It provides a straightforward and efficient way to manage and apply system settings, making it easier than ever to automate your perfect setup on a fresh install through a single command line.

## Features

- **Effortless Configuration:** WinForgeX offers a user-friendly approach to configuring Windows machines, reducing complexity and saving time.
- **Single-Line Deployment:** Customize parameters so you can deploy your system settings through a single line.
- **Automation:** Automate the process of setting up your Windows Machine. Run the script, input your options, and you're done.
- **No-Download:** No need to download and install, just remote execute and include your own URLs to your own configuration files.
- **Open Source:** WinForgeX is open-source and available for you to use, modify, and contribute to.

## Requirements

- Windows 11 (Can be run on Windows 10 but Winget must be installed)
- **Winget** must be installed to install applications using the script
- Ability to run PowerShell scripts on your system - use the following to enable the running of scripts:

```powershell
set-executionpolicy bypass
