# WehniX

**Website:** https://wehnix.wehnit-studios.workers.dev

WehniX is a proprietary macOS application built to make running Windows apps and games on Mac feel clean, approachable, and manageable.

It is designed around the idea that Windows compatibility on macOS should not feel messy, fragile, or overly technical. Instead of asking users to manually build environments, manage command-line tools, or remember complex compatibility settings, WehniX provides a structured app experience for creating, managing, and launching isolated Windows environments on macOS.

This repository is the official public distribution point for **WehniX releases, downloads, updater delivery, release notes, and related public assets**. It does **not** contain the WehniX source code, internal development files, or private build infrastructure.

## What WehniX Does

WehniX allows users to create and manage isolated Windows runtime environments, called **bottles**, on macOS. Each bottle is intended to function as its own contained Windows environment, allowing different apps or games to be separated from one another for cleaner management, compatibility tuning, and stability.

WehniX is built to reduce the friction of Windows-on-Mac workflows by handling the surrounding structure for the user, including:

- creating and organizing bottles
- duplicating the required Wine-based runtime into external application data
- preserving installed bottles and user environments outside the `.app`
- managing compatibility settings through a graphical interface
- supporting Epic Games authentication, library browsing, installation, and launching
- maintaining a shared engine template for future bottle creation and repair
- delivering in-app updates without touching user bottle data

The goal is not just to run Windows software on Mac, but to make the full experience feel intentional, polished, and maintainable.

## Core Capabilities

### Bottle Management
WehniX provides a bottle-based environment system for Windows applications and games. Users can create isolated bottles so individual apps and games can run inside their own contained environment rather than sharing one global configuration.

This helps with:
- organization
- compatibility tuning
- cleaner per-app isolation
- safer experimentation
- easier long-term management

Existing bottle data is stored outside the main app bundle, so reinstalling or replacing the WehniX `.app` does not erase user-created bottles.

### Engine-Based Runtime Setup
WehniX includes a bundled engine template inside the application and replicates that template into the external application data directory when needed. That external engine template is then used to create or repair environments without overwriting a user’s existing bottle contents.

This means:
- the app bundle contains the master engine template
- the external directory contains the persistent working engine template
- bottles are duplicated from the external template
- existing user data is preserved across app replacements and updates

If the shared engine template is missing or outdated, WehniX can recreate or refresh it automatically from the bundled app resources.

### Epic Games Support
WehniX includes support for Epic Games account integration and Windows Epic game workflows on macOS.

This includes:
- signing in with an Epic Games account
- syncing Legendary authentication when needed
- viewing the Epic game library from inside the app
- showing real game metadata and installation details
- installing supported Windows Epic titles into the dedicated external Epic directory
- launching installed Epic games through the WehniX-managed runtime path

Epic-related data is kept outside the `.app`, in the WehniX application support directory, so it can persist across app replacements in the same way bottles do.

### Compatibility Controls
WehniX includes graphical compatibility controls for Epic game launches and environment tuning. Depending on the build and runtime path, these controls may include options such as:

- graphics translation selection
- DXVK
- DXMT
- D3DMetal
- sync mode controls such as Default, ESync, and MSync
- display options such as high-resolution mode
- Metal performance HUD toggles where applicable

These settings exist so users can tune compatibility per workflow without manually editing launch commands or environment flags.

### Launch and Runtime Handling
WehniX is built to manage launch behavior in a way that feels more like a macOS app and less like a raw command wrapper.

That includes:
- launching bottle runtimes through the app UI
- launching Epic titles through the dedicated Epic wrapper environment
- preventing accidental duplicate launches
- tracking running state
- exposing stop controls when supported
- preserving the relationship between the selected runtime settings and the launched Windows software

### Data Persistence Outside the App
A major design goal of WehniX is to keep important user data outside the `.app` bundle.

This means that:
- bottles are preserved outside the app
- Epic-related data is preserved outside the app
- shared engine templates are preserved outside the app
- replacing the `.app` with a new version does not wipe user environments

This makes updates and reinstalls much safer and more predictable for end users.

### Built-In Updates
WehniX includes an in-app update system designed to check a hosted update manifest, compare versions, download the latest release archive, verify the archive, replace the installed `.app`, and relaunch into the updated version.

The updater is designed to:
- preserve bottle data
- preserve Epic data
- avoid touching user-created application support content
- validate downloaded update archives
- verify update compatibility before install
- replace the app bundle while keeping user environments intact

The update flow is intended to work with official WehniX release archives published through public distribution channels.

## User Experience Goals

WehniX is built around a few core ideas:

- Windows compatibility on Mac should feel understandable
- environment management should not require terminal knowledge
- updates should not destroy user data
- compatibility tuning should be exposed clearly in the UI
- external data should remain persistent and stable
- users should not need to rebuild everything every time the app changes

The app is meant to bridge the gap between advanced compatibility tooling and a cleaner end-user experience.

## Website

Official website:

**https://wehnix.wehnit-studios.workers.dev**

The website is the main public-facing home for WehniX, including product presentation, downloads, and update-related distribution links where applicable.

## Repository Purpose

This repository is used for:

- official public release distribution
- release archives
- download links
- update delivery assets
- release notes
- public-facing repository metadata

This repository is **not** intended to serve as a source code repository.

## Source Code and Licensing

WehniX is **proprietary software**.

**All rights reserved.**

The WehniX source code is not open source and is not published in this repository. No permission is granted to copy, modify, redistribute, sublicense, reverse engineer, republish, or create derivative works from the software, branding, bundled assets, release archives, or repository contents, except where such rights are required by applicable law.

Any third-party frameworks, libraries, compatibility layers, or bundled components used by WehniX remain subject to their own respective licenses and terms.

By downloading or using WehniX, users acknowledge that this repository exists as an official distribution point for release materials and related public assets only.
