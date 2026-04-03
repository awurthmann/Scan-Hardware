# Scan-Hardware

A single-command PowerShell script that triggers Windows to scan for Plug and Play hardware changes — useful when a connected TV or monitor isn't recognized until a manual scan is performed.

## Background

TVs and monitors connected to a PC are sometimes detected as a monitor without audio until a PnP device scan runs. This script wraps `pnputil.exe /scan-devices` and automatically elevates itself to admin if needed.

## Usage

```powershell
.\Scan-Hardware.ps1
```

- Run from a user account that has **admin permissions**
- Does **not** need to be launched from an elevated shell — it will self-elevate via UAC

## What It Does

Runs `pnputil.exe /scan-devices`, which triggers Windows to re-enumerate all connected Plug and Play devices, causing previously undetected hardware (e.g., a TV's audio output) to be picked up.

## Requirements

- Windows PowerShell 5.1+
- Tested on: Windows 10.0.19042, PowerShell 5.1.19041.610

## Legal

You the executor, runner, user accept all liability. This code comes with ABSOLUTELY NO WARRANTY. This is free and unencumbered software released into the public domain. Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software, either in source code form or as a compiled binary, for any purpose, commercial or non-commercial, and by any means.
