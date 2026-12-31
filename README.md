# OS³ Grid Shield Intro

**A static introductory page for the OS³ Grid Shield experience.**

## Overview
This repository contains an HTML entry point and prebuilt JavaScript/CSS assets for a standalone intro page. The source application used to produce the bundled assets is **not** included here.

## Repository contents
- `index.html` — entry page; references assets under `/os3grid/assets/`.
- `assets/` — compiled CSS and JavaScript.
- `.github/` — GitHub automation configuration.
- `SESSION_STATE.md` — historical deployment and project notes.

## Viewing and deployment
This is **prebuilt static output**, not a source Vite project. No local package installation or build step is defined in this repository.

The HTML uses root-relative `/os3grid/assets/` links. Preview using an HTTP server configured with the appropriate `/os3grid/` base path; opening `index.html` directly from disk may not load the assets.

A March 2026 session note describes deployment through GitHub Actions to cPanel. Current deployment and live availability have **not** been reverified in this documentation update.

## Status
**Static intro / packaged build.** The historical project note describes it as deployed, but this README does not certify current availability or security behaviour.

## JB³ and OS³
This is an OS³-branded introduction within the broader JB³ portfolio; it is not evidence that a complete security monitoring service is deployed.

[JB³ project portfolio](https://github.com/JB3Ai/JB3Ai)
