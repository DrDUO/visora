<p align="center">
  <img src="docs/assets/visora-hero.png" alt="Visora: voice and video calls from any screen" width="100%">
</p>

# Visora

**Voice and video calls from any screen, using a 9-digit Call ID.**
A complete calling platform that runs on ordinary shared hosting: no WebSocket daemon, no Composer, no build step.

Author: **Dosumu Ololade** &nbsp;·&nbsp; Powered by [DUO](https://dosumuololade.netlify.app)

---

## What is Visora?

Visora is a browser-based voice and video calling application. Every person gets a personal **9-digit Call ID** (for example `275-159-725`). Share it, and anyone with an account can call you in HD from a phone, tablet or computer. There is nothing to install; the app is also installable as a PWA.

It is a full product rather than a demo: accounts, contacts, call history, presence, ringtones, password recovery by email, a web installer, light and dark themes, and an interface that adapts from a 360px phone to a 4K desktop.

### The problem it solves

Most self-hosted WebRTC apps need a long-running WebSocket server (Node, Go, or a PHP daemon). That is impossible on the shared hosting most small organisations, schools, churches and startups can actually afford. Visora was re-engineered around that constraint:

> **Signaling runs over plain HTTPS and MySQL. Media runs directly between browsers.**

So the "server" is just PHP and a database that you can upload with FTP and install from a web page.

---

## What makes Visora different

| Unique feature | Why it matters |
|---|---|
| **Daemon-free signaling.** Call setup (offer, answer, network candidates, ring, hang-up) is stored in MySQL and delivered by lightweight polling. | Works on shared hosting where WebSocket servers, open ports and background processes are not allowed. |
| **Zero dependencies.** No Composer, no npm, no framework, no CDN. Fonts, icons and scripts are self-hosted. | Upload and run. Nothing to break after an update, and nothing leaks to third-party servers. |
| **Automatic relay fallback.** Every call starts on the free direct route. Only if it cannot connect does that one call switch to a Cloudflare TURN relay. | Reliable calls on difficult networks, while calls that connect directly use none of your relay allowance. |
| **Calls survive navigation.** The app swaps pages in place, so a live call keeps running while you browse contacts or settings, with a minimise-to-pill control. | Feels like a native app, not a website. |
| **One authoritative call log.** The server records each call exactly once. | No duplicate or forged history, which is common when each browser logs its own calls. |
| **Web installer and safe upgrades.** `install.php` checks the server, writes the config, creates the tables and tests email and relay. Re-running it upgrades an existing database without data loss. | Non-developers can deploy it; developers can upgrade it safely. |
| **Background-proof signaling.** Polling runs in a Web Worker. | Incoming calls still arrive when the tab is in the background. |
| **Privacy by design.** Audio and video never pass through your server, and WebRTC encrypts them in transit (DTLS-SRTP). | Your hosting account carries almost no bandwidth, and your server cannot listen in. |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/04_dashboard_light.png" alt="Dashboard, light theme"><br><sub><b>Dashboard.</b> Call ID card (3D, tilts with the pointer), tactile dialpad, live stats, quick-dial favourites with online status.</sub></td>
    <td width="50%"><img src="docs/screenshots/05_dashboard_dark.png" alt="Dashboard, dark theme"><br><sub><b>Dark theme.</b> Follows the device setting, or choose manually.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/12_video_call.png" alt="Video call"><br><sub><b>Video call.</b> Mute, camera, screen share, picture-in-picture, minimise.</sub></td>
    <td><img src="docs/screenshots/11_voice_call.png" alt="Voice call"><br><sub><b>Voice call.</b> The avatar rings react to the other person's voice.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/10_incoming_call.png" alt="Incoming call"><br><sub><b>Incoming call.</b> Ringtone, desktop notification, one-tap accept or decline.</sub></td>
    <td><img src="docs/screenshots/07_call_logs.png" alt="Call history"><br><sub><b>Call history.</b> Filters, search, grouping by day, one-tap call back.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/06_contacts.png" alt="Contacts"><br><sub><b>Contacts.</b> Favourites, nicknames, search and live presence.</sub></td>
    <td><img src="docs/screenshots/01_login_desktop.png" alt="Sign in"><br><sub><b>Sign in</b> with the 3D brand scene and "Forgot password?".</sub></td>
  </tr>
</table>

### Responsive by design

<table>
  <tr>
    <td align="center" valign="top"><img src="docs/screenshots/13_dashboard_tablet.png" width="300" alt="Tablet"><br><sub><b>Tablet</b><br>icon-rail sidebar</sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/14_dashboard_mobile.png" width="200" alt="Phone dashboard"><br><sub><b>Phone</b></sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/15_mobile_drawer.png" width="200" alt="Phone drawer"><br><sub><b>Left drawer</b></sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/16_mobile_incoming.png" width="200" alt="Phone incoming call"><br><sub><b>Incoming</b></sub></td>
    <td align="center" valign="top"><img src="docs/screenshots/17_mobile_video.png" width="200" alt="Phone video call"><br><sub><b>Video</b></sub></td>
  </tr>
</table>

<sub>Screenshots use demonstration accounts and an illustrative synthetic camera image.</sub>

---

## How it works

<p align="center"><img src="docs/assets/visora-call-flow-3d.svg" alt="How a Visora call connects" width="100%"></p>

1. **Dial.** The caller places a call. The server records it and queues an "incoming" signal.
2. **Ring.** The callee's browser (polling the server) receives it and the person accepts.
3. **Negotiate.** Offer, answer and network candidates are relayed through the server over HTTPS.
4. **Connect.** The browsers link directly; media flows peer to peer and never touches the server.
5. **Fallback.** No link within about 8 seconds? That one call switches to the Cloudflare relay by itself.

Full technical detail, with sequence and state diagrams, is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Architecture at a glance

<p align="center"><img src="docs/assets/visora-architecture-3d.svg" alt="Visora 3D system architecture" width="100%"></p>

| Layer | Responsibility | Where |
|---|---|---|
| Clients | Responsive shell, PWA | Browser |
| Runtime | UI kit, in-app router, WebRTC engine, polling worker, ringtones | `assets/js/` |
| API | Eight JSON endpoints, CSRF-protected | `api/` |
| Core services | Signaling engine, auth, mailer, layout, migrations | `app/lib/`, `app/migrate.php` |
| Data | Eight InnoDB tables | MySQL / MariaDB |

---

## Feature catalogue

**Calling**
- HD voice and video, up to 720p at 30 fps (adapts to the network and device)
- Mute, camera on/off, with the other person's mute and camera state shown
- Screen sharing on desktop; front/rear camera switch on phones
- Picture-in-picture preview you can drag; minimise a call to a floating pill
- Speaker-reactive avatar for voice calls; call timer
- Do-not-disturb: callers are told you are unavailable and you get a missed-call note
- Busy, offline and unavailable states are detected and explained to the caller
- Automatic recovery: direct route first, relay only if needed

**People**
- Personal 9-digit Call ID with copy and share
- Live lookup preview ("who am I about to call?") with online, busy or offline status
- Contacts: favourites, private nicknames, search, online filter, up to 100 per user
- Quick-dial favourites on the dashboard

**History**
- Call log with filters (all, missed, incoming, outgoing) and search
- Grouped by day, one-tap call back, per-user delete and clear
- Missed-call badge in the sidebar

**Account**
- Register, sign in (username or email), "keep me signed in"
- **Forgot and reset password** by emailed single-use link, with confirmation email
- Profile photo (resized and stripped of metadata when GD is available), edit details
- Change password (signs out other devices), recent account activity, delete account

**Experience**
- Left-side navigation everywhere: full sidebar, icon rail on tablets, slide-in drawer on phones
- Light and dark themes, following the system or set manually
- 3D elements and motion where they add meaning; respects "reduce motion"
- Five ringtones plus your own MP3, volume control, preview
- Desktop notifications for incoming calls
- Microphone and camera picker with a live level meter and preview
- Installable PWA; keyboard-friendly dialpad; skip link and focus styles

**Operations**
- Web installer with server checks, SMTP test and Cloudflare test
- Idempotent migrations (also converts old MyISAM tables to InnoDB)
- Errors logged privately, never shown to visitors
- Works in a sub-folder or at the domain root, PHP 7.4+ and MySQL, MariaDB

---

## Technology

| Area | Choice |
|---|---|
| Back end | Plain PHP 7.4+ (PDO), no framework, no Composer |
| Database | MySQL 5.7+ / MariaDB 10.3+, InnoDB, utf8mb4 |
| Front end | Vanilla JavaScript, hand-written CSS design system, inline SVG icons |
| Real time | WebRTC (media), HTTPS polling in a Web Worker (signaling) |
| NAT traversal | Free STUN first; Cloudflare TURN (or your own) on demand |
| Typography | Sora and Instrument Sans, self-hosted |
| Email | Built-in SMTP client (TLS/SSL) or PHP `mail()` |

Codebase: 30 PHP files (about 3,600 lines), 8 API endpoints, about 1,050 lines of JavaScript, 8 database tables, **0 third-party dependencies**.

## Security and privacy

- Prepared statements everywhere; CSRF token on every write; session ID regenerated at sign-in
- Passwords hashed with PHP's `password_hash`; reset tokens stored only as SHA-256 hashes, single-use, 60 minutes
- Rate limits on sign-in, sign-up, reset requests, Call ID lookups and relay credentials
- The reset flow never reveals whether an account exists
- Cloudflare API token stays on the server; browsers receive short-lived credentials, only during a call
- Uploads re-encoded or content-checked, stored under random names, with script execution disabled in the uploads folder
- Security headers; the private `app/` folder is blocked from the web
- Media is encrypted in transit by WebRTC and never passes through the application server

## Quick start

1. Create an empty MySQL database in your hosting panel.
2. Upload the project to `public_html/` (or a sub-folder).
3. Open `https://your-domain/install.php`, fill in the database and email details, and press **Install**.
4. Delete `install.php`, then register your first account.

Complete instructions, including HTTPS, email, Cloudflare relay setup, upgrading an existing database and troubleshooting, are in [**DEPLOY.md**](DEPLOY.md).

**Requirements:** PHP 7.4+ with `pdo_mysql` and `mbstring`; MySQL 5.7+ or MariaDB 10.3+; HTTPS (browsers block the camera and microphone without it, except on `localhost`).

## Project structure

```
visora/
├── index.php register.php forgot_password.php reset_password.php logout.php
├── dashboard.php contacts.php call_logs.php profile.php settings.php
├── install.php            Web installer / upgrader (delete after use)
├── init.php               Locates the private app/ folder
├── api/                   JSON endpoints (rtc.php is the signaling engine)
├── app/                   Private: config, bootstrap, libraries, sessions, logs
│   ├── lib/               helpers, auth, rtc (signaling), mailer, layout
│   └── migrate.php        Schema creation and safe upgrades
├── assets/                css, js, fonts, img, icons, ringtones, uploads
├── database.sql           Optional manual schema
└── docs/                  Architecture, diagrams, screenshots
```

## Honest limits

- **Capacity.** Signaling is polling-based, so load grows with the number of signed-in users (about 0.4 requests per second each while idle). Shared hosting suits small to medium communities; larger deployments should use a VPS. See the capacity table in the architecture document.
- **One-to-one calls.** Group calls are not included (they would need a media server).
- **Background phones.** A browser that the phone has fully suspended cannot ring; push notifications are not included.
- **Relay.** Calls between some networks need a TURN relay; configure Cloudflare TURN (free allowance) or your own.
- **Verification.** Developed and verified end to end on Chromium with PHP 8.3 and MariaDB 10.11 using automated browser tests (not yet included in this repository). Firefox, Safari, PHP 7.4 and MySQL 5.7 are supported by design but have not been tested yet.

## Roadmap ideas

Automated test suite in the repository · web push notifications · in-call text chat · group calls through a media server · admin dashboard · multi-language interface · optional APCu/Redis signaling cache to cut database polling.

---

<p align="center"><b>Visora</b> &middot; &copy; 2026 <em>Powered by <a href="https://dosumuololade.netlify.app">DUO</a></em>. All Right Reserved</p>
