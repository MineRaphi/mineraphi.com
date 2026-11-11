---
layout: ../../layouts/ProjectLayout.astro
title: Chatbox
description: Desktop tray app that sends 7TV emotes as an overlay to your friends' screens.
github: https://github.com/MineRaphi/Chatbox
---

## Overview

Chatbox is a small desktop app that lets you send [7TV](https://7tv.app) emotes straight onto your friends' screens. It lives in the tray (or the menu bar on macOS): press a hotkey, search for an emote, hit Enter, and it pops up on top of everyone's screen in your group for a few seconds, without stealing focus or blocking clicks.

The app connects to a separate [chatbox-server](https://github.com/MineRaphi/chatbox-server), which relays the emotes between everyone in the same group.

## What It Does

- Emote picker with search, keyboard navigation and up to 10 pinned favorites
- Transparent, click-through overlay that sits on top of everything, even fullscreen apps, on one or all screens
- Supports any 7TV emote set, just paste a 7tv.app link
- Groups: everyone with the same group code sees each other's emotes, with the sender's name underneath
- Do not disturb mode, optional on-screen and rate limits, and an offline cache of the last loaded emotes
- Reconnects to the server automatically and checks GitHub for new versions
- Runs on macOS, Windows and Linux

## Tech Stack

The app is built with [**Electron**](https://www.electronjs.org) and written in **TypeScript**, with the picker UI made in [**Svelte**](https://svelte.dev) 5 and [**Tailwind CSS**](https://tailwindcss.com).

- **Electron** — runs the app on all three desktop platforms and handles the tray, global hotkey and overlay windows
- **Svelte + Tailwind** — the emote picker and settings interface
- **Socket.IO** — real-time connection to the chatbox-server
- **7TV** — source of the emote sets
- **GitHub Actions** — builds and packages releases for macOS, Windows and Linux

## Context

Chatbox is meant for a group of friends sharing a server, not as a public service. Anyone can host their own chatbox-server and point the app at it, so each group keeps its own space.

## What I Learned

Building Chatbox taught me a lot about how Electron apps work under the hood: splitting work between Electron's main process and its renderers, passing data safely between them, and keeping all state in one place.

## Side note

Chatbox isn't signed with a paid Apple or Microsoft certificate, so both systems show a warning the first time you open it. Downloads for all platforms are available on the GitHub releases page.
