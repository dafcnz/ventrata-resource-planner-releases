# Resource Planner for Ventrata: releases

Windows downloads for the Resource Planner, a local add-on for Ventrata that plans resources, departures,
closures and staff from your Ventrata account.

This repository only holds **release files** (`.exe`, checksums and a signed update manifest).
The app checks this repository for updates and installs them after verifying the release signature.

## Install
1. Download `ResourcePlanner-<version>-win-x64.exe` from the latest release.
2. Run it. Windows may show "Windows protected your PC" because the app isn't code-signed yet:
   click **More info → Run anyway**.
3. Your browser opens the app. Enter your Ventrata API key (Account Settings → API Keys) and choose a password.
   The key is stored encrypted on this computer only.

## Updates
Settings → **Check for updates**. The app downloads the new version, verifies its signature and restarts.
