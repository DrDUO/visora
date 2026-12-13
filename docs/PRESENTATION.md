# Presenting Visora

A ready-made outline for an international audience. Every visual named below is in this repository; the 3D diagrams exist as SVG (scales to any slide size) and as high-resolution PNG.

| Asset | File |
|---|---|
| Title visual | `assets/visora-hero.png` |
| 3D architecture | `assets/visora-architecture-3d.svg` / `.png` |
| How a call connects | `assets/visora-call-flow-3d.svg` / `.png` |
| Product screenshots | `screenshots/` |

## The 30-second pitch

> Visora is a complete voice and video calling platform that you can host on an ordinary shared hosting account. Calls are set up over plain HTTPS and a database, so no special server software is needed, and the audio and video travel directly between the people on the call, encrypted. If a direct link is impossible, Visora switches that one call to a relay automatically.

## Slide outline

| # | Slide | Visual | Speaker notes |
|---|---|---|---|
| 1 | **Visora** | Hero | Voice and video calls from any screen, using a 9-digit Call ID. Built by Dosumu Ololade. |
| 2 | **The problem** | Text | Real-time calling normally needs a permanent WebSocket server. Shared hosting, which is what most schools, churches, clinics and small teams can afford, does not allow that. |
| 3 | **The idea** | Call-flow 3D | Separate the two jobs. Signaling (who is calling whom) moves to HTTPS plus MySQL. Media goes browser to browser. The hosting account now only carries tiny messages. |
| 4 | **Product tour** | Dashboard, call, mobile screenshots | One codebase for desktop, tablet and phone. Always-on left navigation, light and dark themes, calls that keep running while you browse. |
| 5 | **Architecture** | Architecture 3D | Five layers, no framework, no third-party code: about 3,600 lines of PHP, 1,050 of JavaScript, eight tables. |
| 6 | **Reliability** | Relay flowchart (section 7 of ARCHITECTURE.md) | Free direct route first. After about 8 seconds without a link, that call restarts through a Cloudflare relay by itself. Calls that connect directly cost nothing. |
| 7 | **Security and privacy** | Table (section 10) | Media is encrypted and never reaches the server. Reset links are single-use and stored only as hashes. Secrets stay on the server. |
| 8 | **Five-minute deployment** | Installer screenshot | Upload, open `install.php`, enter database and email details, press Install. The installer can also upgrade an existing database safely. |
| 9 | **Honest limits and roadmap** | README "Honest limits" | One-to-one calls; polling suits small and medium communities, larger ones use a VPS. Next: automated tests, push notifications, group calls, admin console. |
| 10 | **Thank you** | Hero | Questions. Source and documentation are in the repository. |

## Key numbers to quote

| Fact | Value |
|---|---|
| Third-party dependencies | 0 |
| PHP files / lines | 30 / about 3,600 |
| JavaScript lines | about 1,050 |
| API endpoints | 8 |
| Database tables | 8 |
| Direct-route attempt before relay | about 8 seconds |
| Typical call setup in testing (same machine) | ring in about 2 s, connected in about 5 s |
| Idle signaling load | one small request per user every 2.5 s |

## Questions you are likely to be asked

**Why polling instead of WebSockets?** WebSockets need a process that stays running, which shared hosting forbids. Polling runs in a Web Worker and works everywhere. The signaling code is isolated, so a VPS deployment can swap it for server-sent events or WebSockets later.

**Is it secure?** Media is encrypted by WebRTC and never touches the server. Writes are CSRF-protected, queries are prepared, passwords hashed, reset tokens single-use and hashed, and sign-in is rate-limited. See section 10 of the architecture document.

**What does it cost to run?** Shared hosting plus, optionally, a relay. Cloudflare's relay has a free monthly allowance, and only calls that cannot connect directly use it. Check current pricing with the provider.

**How many users can it handle?** About 0.4 requests per second per signed-in user while idle: comfortable for tens of users on shared hosting, and a VPS for hundreds. This has been reasoned from the design, not yet load-tested.

**Group calls? Chat?** Not yet. Group calls need a media server; text chat is a small addition. Both are on the roadmap.

**Has it been tested?** End to end on Chromium with automated two-user sessions. Firefox, Safari, PHP 7.4, MySQL 5.7 and real mobile networks are the next verification step.
