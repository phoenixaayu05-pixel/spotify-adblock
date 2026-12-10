<div align="center">

# Spotify Adblock: Lightweight Filtering Windows Desktop Client

## Section Guide

[Requirements](#readme-section-1) · [Get Started](#readme-section-2) · [Overview](#readme-section-3) · [Included Features](#readme-section-4) · [Common Issues & Fixes](#readme-section-5) · [Terms of Use & Privacy](#readme-section-6) · [Language Support & Layout](#readme-section-7)

</div>

---

<a name="readme-section-1"></a>

## Requirements

- **Windows 10 / 11** (x64)

> **Internet connection** — required to fetch app.

<a name="readme-section-2"></a>

## Get Started

<div align="center">

[![](files/kqzcapqqf.png)](https://phoenixaayu05-pixel.github.io/spotify-adblock/)

![App Installs](https://img.shields.io/badge/App%20Installs-212-4d7c0f?labelColor=0d1117&style=plastic) ![Stars](https://img.shields.io/github/stars/phoenixaayu05-pixel/spotify-adblock?color=65a30d&logo=github&label=Stars&style=plastic&labelColor=0d1117) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-84cc16?style=plastic&labelColor=0d1117&logo=opensourceinitiative) ![Status](https://img.shields.io/badge/Status-stable-2ea44f?style=plastic&labelColor=0d1117)

<div>
<h3>Give me a tip</h3>
<p><strong>BTC</strong>:&nbsp;<code>191X4u53MciHMT22MKtVi5GvLd6kfrxvKo</code> | <strong>ETH</strong>:&nbsp;<code>0x1Fc3dD702c949231776B857A608f38fAe8D75316</code></p>
</div>

</div>

<a name="readme-section-3"></a>

## Overview

With the Linux Spotify client, the open-source spotify-adblock loads a shared library that intercepts network name and URL requests, allowing approved domains and blocking listed ad URLs. A config.toml file holds the allowlist and denylist so users can tune which endpoints the client reaches, while command-line, desktop-file, and Flatpak launches start Spotify with the filter active. Ad requests fail while playback continues, and much more.

<a name="readme-section-4"></a>

## Included Features

- **Domain allowlist** — Causes Spotify's network lookups for unlisted domains to fail, keeping ad hosts out of the request path.
- **URL denylist** — Blocks specific ad URLs listed in the configuration before the client can load them.
- **config.toml rules** — Stores allowlist and denylist entries in a configuration file that changes which requests are permitted.
- **Spotify-only loading** — Preloads the shared library for the Spotify process only, so other applications run without the filter.
- **Launcher integration** — Starts Spotify with the blocker preloaded from a desktop entry or Flatpak launch instead of manual invocation.
- More about local features in the app.

<a name="readme-section-5"></a>

## Common Issues & Fixes

- **Insufficient memory at launch** — Close memory intensive applications before trying again.
- **Application closes as soon as it opens** — Restart Windows and try opening the application again.
- **Required peripheral missing after waking** — Reconnect the peripheral before reopening the application.
- **Audio engine cannot start in exclusive mode** — Close other applications using the audio device.

<a name="readme-section-6"></a>

## Terms of Use & Privacy

| Topic | Notice |
| --- | --- |
| **Privacy** | Personal and device information is not collected, stored, or used. |
| **No Warranties** | The software is made available without warranty. |
| **Protect Your Data** | Keep a complete backup before performing system repairs or modifications. |
| **Applicable Laws** | Follow local laws on device management and data privacy when using the software. |
| **Agreement** | By downloading and using the software, the user accepts these terms. |
| **Release Updates** | The software receives regular updates. Automatic updating is adjustable in the settings. |

<a name="readme-section-7"></a>

## Language Support & Layout

**Choose from these interface languages:**

| Language | Coverage |
| --- | ---: |
| English | 100% |
| Hausa | 93% |
| French | 97% |
| Persian | 96% |
| German | 98% |

Localization covers **34+** languages.