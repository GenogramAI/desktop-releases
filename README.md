# GenogramAI Desktop — Native Mac App for Genograms & Ecomaps

> **Free download for macOS.** A clinician-grade [genogram software](https://genogramai.com) and [ecomap maker](https://genogramai.com/ecomap) that runs natively on your Mac. Your client data stays on your machine. Works offline. Apple Silicon and Intel Mac supported.

[![Latest release](https://img.shields.io/github/v/release/GenogramAI/desktop-releases?label=latest&color=4f46e5)](https://github.com/GenogramAI/desktop-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/GenogramAI/desktop-releases/total?color=22c55e)](https://github.com/GenogramAI/desktop-releases/releases)
[![macOS 12+](https://img.shields.io/badge/macOS-12%20Monterey%2B-black?logo=apple)](https://github.com/GenogramAI/desktop-releases/releases/latest)
[![Apple Silicon · Intel](https://img.shields.io/badge/arch-arm64%20%7C%20x64-blue)](https://github.com/GenogramAI/desktop-releases/releases/latest)
[![Signed & Notarized](https://img.shields.io/badge/Apple%20Developer-Signed%20%26%20Notarized-success)](#verification)

[**↓ Download for Mac**](https://github.com/GenogramAI/desktop-releases/releases/latest) · [Web app](https://app.genogramai.com) · [Product page](https://genogramai.com/desktop) · [Pricing](https://genogramai.com/#pricing)

---

## What is GenogramAI Desktop?

A native macOS application for **clinical social workers**, **family therapists**, **counselors**, and **case managers** who need to build [family genograms](https://genogramai.com/what-is-a-genogram) and [ecological maps (ecomaps)](https://genogramai.com/ecomap) without sending sensitive client information to the cloud.

Unlike browser-based [genogram makers](https://genogramai.com/best-genogram-software), the desktop app saves everything locally to `~/Documents/GenogramAI/` — **your client data never leaves your computer**. That makes it a fit for HIPAA-conscious practice, institutional deployments, and anyone who can't (or won't) put case files behind a third-party login.

Built on the same canvas engine as the [GenogramAI web app](https://app.genogramai.com) — same shortcuts, same export quality, same [Hartman 1978 ecomap conventions](https://genogramai.com/ecomap-history-hartman-1978) — just packaged as a real Mac app.

## Download

| Platform | Download | Size |
|---|---|---|
| **Mac · Apple Silicon** (M1, M2, M3, M4) | [`GenogramAI-1.0.2-arm64.dmg`](https://github.com/GenogramAI/desktop-releases/releases/download/v1.0.2/GenogramAI-1.0.2-arm64.dmg) | 95 MB |
| **Mac · Intel** (2017–2020 Macs) | [`GenogramAI-1.0.2.dmg`](https://github.com/GenogramAI/desktop-releases/releases/download/v1.0.2/GenogramAI-1.0.2.dmg) | 102 MB |
| Windows 10 / 11 | _Coming soon_ — [join the waitlist](https://genogramai.com/desktop) | — |

**Not sure which Mac you have?** Click  → About This Mac. "Apple M1/M2/M3/M4" → pick **Apple Silicon**. "Intel Core i5/i7/i9" → pick **Intel**. Or just visit [genogramai.com/desktop](https://genogramai.com/desktop) and the right one will be served automatically.

## Install

1. Open the downloaded `.dmg`
2. Drag **GenogramAI** to your **Applications** folder
3. Launch from Applications, Spotlight, or Launchpad
4. Sign in with the email tied to your [Pro or Clinical plan](https://genogramai.com/#pricing) — we send a one-time code, no password required

First launch typically takes 2–3 seconds while macOS verifies Apple's notarization signature. Subsequent launches are instant.

## Features

- 🔐 **Offline-first storage** — `.genogram.json` and `.ecomap.json` files saved to `~/Documents/GenogramAI/`. Yours to back up, version-control, sync via your own iCloud / Dropbox / Google Drive — or never sync at all
- 📦 **One-click backup + restore** — zip your entire library, archive it, move between Macs
- 🛡️ **Encrypted license file** — AES-256-CBC, machine-locked. Works offline once you've signed in once
- 🩺 **Clinical Mode** — strips identifying info before any AI request leaves your browser. Built for [HIPAA-conscious practice](https://genogramai.com/clinical-ecomap)
- ✉️ **Email-OTP sign-in** — 6–8 digit code, no Google OAuth round-trip, no password management
- ⚡️ **In-app plan upgrade** — Pro → Clinical without leaving the app, prorated through Stripe (no double-billing)
- 🎯 **Native macOS chrome** — real title bar, traffic lights, full keyboard shortcuts, dock icon, menu bar integration
- 🤖 **Optional AI generation** — paste a case description, get a populated canvas in seconds (Clinical plan only on desktop)
- 📤 **Export** — PNG, SVG, PDF with embedded legends and Hartman line-style key

## Who it's for

- **Clinical social workers** building [family assessments](https://genogramai.com/genogram-social-work)
- **Marriage and family therapists** doing [Bowen-style multigenerational work](https://genogramai.com/bowen-family-systems-genogram)
- **Counselors** mapping client systems for [case conceptualization](https://genogramai.com/genogram-family-therapy)
- **Child welfare and foster care** workers needing [ecomaps for CPS cases](https://genogramai.com/ecomap-for-foster-care)
- **Nursing and OT students** completing [genogram assignments](https://genogramai.com/genogram-assignment)
- **Genetic counselors** drawing [3-generation pedigrees](https://genogramai.com/3-generation-genogram)
- **Educators** teaching [family systems theory](https://genogramai.com/family-systems-theory)

## Requirements

- macOS 12 Monterey or later (works on Sequoia, Sonoma, Ventura, Monterey)
- 4 GB RAM minimum, 8 GB recommended
- 500 MB free disk space
- An active **Pro** or **Clinical** subscription
  ([compare plans](https://genogramai.com/#pricing) — Pro for individual practitioners, Clinical for HIPAA-conscious + multi-seat)

## Verification

Every `.dmg` and `.zip` artifact in this repo is:

- ✅ **Signed** with our Apple Developer ID (organization: C6 Labs)
- ✅ **Notarized** by Apple — no Gatekeeper "unidentified developer" warning
- ✅ **Stapled** — verification works offline

You can confirm a download is authentic before installing:

```bash
spctl -a -t open --context context:primary-signature -v ~/Downloads/GenogramAI-1.0.2-arm64.dmg
# accepted, source=Notarized Developer ID
```

## What's NOT in this repo

- 🚫 Application source code — lives in a private repository
- 🚫 Issue tracking — use **Settings → Help → Contact Support** in the app, or email support@genogramai.com
- 🚫 Pull requests — this repo only hosts release artifacts

## Frequently asked

**Is the desktop app free?**
The download is free. To use it you need an active [Pro or Clinical plan](https://genogramai.com/#pricing) — same subscription that unlocks the web app.

**Does it work offline?**
Yes, after the first sign-in. The license is cached locally (encrypted, machine-locked). You can keep building genograms and ecomaps for days without internet; the license re-verifies the next time you're online.

**Does my client data leave my Mac?**
No — not by default. All `.genogram.json` and `.ecomap.json` files live in `~/Documents/GenogramAI/` and are never uploaded. AI features (Clinical plan only on desktop) optionally send de-identified prompts to our model proxy; in Clinical Mode, identifying info is stripped client-side before any request goes out.

**What about Windows?**
Windows build is on the roadmap. macOS first because that's where our clinician audience asked loudest. Subscribe to release notifications by [watching this repo](https://github.com/GenogramAI/desktop-releases) → Watch → Releases only.

**Can I use the web app instead?**
Absolutely. [app.genogramai.com](https://app.genogramai.com) has full feature parity for AI, sharing, and cross-device access. The desktop app exists for clinicians who can't use cloud-based tools at all.

## Support

- 📧 General support: **support@genogramai.com**
- 🐛 Bug reports: **Settings → Help → Contact Support** in the app (sends diagnostic info)
- 💬 Sales / multi-seat / institutional: **hello@genogramai.com**
- 🌐 Product page: [genogramai.com/desktop](https://genogramai.com/desktop)
- 📚 Documentation: [genogramai.com/guide](https://genogramai.com/guide)

## Release history

See [Releases](https://github.com/GenogramAI/desktop-releases/releases) for every published build, full changelogs, and direct asset links.

---

<sub>© 2026 C6 Labs · GenogramAI is a registered product of C6 Labs · Apple, macOS, and the Apple logo are trademarks of Apple Inc.</sub>
