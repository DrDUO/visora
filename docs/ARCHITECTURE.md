# Visora architecture

This document explains how Visora is built and why. It is written for developers, reviewers and anyone evaluating the design.

- [1. Design goals](#1-design-goals)
- [2. System overview](#2-system-overview)
- [3. Layers and responsibilities](#3-layers-and-responsibilities)
- [4. Request lifecycle](#4-request-lifecycle)
- [5. Signaling without a daemon](#5-signaling-without-a-daemon)
- [6. Call lifecycle](#6-call-lifecycle)
- [7. Automatic relay fallback](#7-automatic-relay-fallback)
- [8. Data model](#8-data-model)
- [9. Front-end architecture](#9-front-end-architecture)
- [10. Security model](#10-security-model)
- [11. Capacity and deployment](#11-capacity-and-deployment)
- [12. Design decisions and trade-offs](#12-design-decisions-and-trade-offs)
- [13. Verification status](#13-verification-status)

## 1. Design goals

| Goal | How the design meets it |
|---|---|
| **Run anywhere, including shared hosting** | No background process, no open port, no Composer. Signaling uses ordinary HTTPS requests and MySQL. |
| **Keep media off the server** | WebRTC peer-to-peer. The server carries only small signaling messages, so hosting bandwidth stays near zero. |
| **Be reliable on hard networks** | Free direct route first; automatic per-call switch to a relay only when needed. |
| **Be easy to deploy and upgrade** | Web installer, idempotent migrations, a single private config file. |
| **Feel like a native app** | In-app navigation keeps calls alive; installable PWA; responsive shell. |
| **Stay small and auditable** | About 3,600 lines of PHP and 1,050 of JavaScript, no framework, no third-party code. |

## 2. System overview

<p align="center"><img src="assets/visora-call-flow-3d.svg" alt="How a Visora call connects" width="100%"></p>

Three kinds of traffic exist, and only the first two touch your server:

1. **Pages and API calls.** Browser to Visora over HTTPS.
2. **Signaling.** Small JSON messages (ring, offer, answer, candidates, hang-up) stored in MySQL and fetched by polling.
3. **Media.** Audio and video go browser to browser, encrypted by WebRTC (DTLS-SRTP). If a direct path is impossible, the same encrypted stream is relayed by TURN, which cannot decrypt it.

## 3. Layers and responsibilities

<p align="center"><img src="assets/visora-architecture-3d.svg" alt="Visora 3D system architecture" width="100%"></p>

| Layer | Files | Responsibility |
|---|---|---|
| **Clients** | Any browser | Renders the responsive shell; installable PWA (`manifest.webmanifest`, `sw.js`). |
| **Runtime** | `assets/js/app.js`, `rtc.js`, `ringtone.js`, `auth.js` | UI kit (toasts, modals, theme), in-app router, page controllers, WebRTC engine, polling worker, ring and ringback audio. |
| **API** | `api/*.php` | Eight JSON endpoints: `rtc`, `contacts_action`, `call_logs_data`, `profile_action`, `settings_action`, `lookup_user`, `unread_missed`, `mark_missed_seen`. |
| **Core services** | `app/lib/*.php`, `app/migrate.php` | `rtc.php` (signaling engine), `auth.php` (sessions, CSRF, rate limits, reset tokens), `mailer.php` (SMTP), `layout.php` (page shells), `helpers.php`, schema migrations. |
| **Data** | MySQL or MariaDB | Eight InnoDB tables (section 8). |

Pages (`dashboard.php`, `contacts.php`, ...) are thin: they load data, then render HTML through `page_start()` and `page_end()`. The same page can be returned as a full document or, for in-app navigation, as a JSON fragment.

## 4. Request lifecycle

```mermaid
flowchart LR
    B([Browser]) --> HT[".htaccess<br/>blocks app/, sql, logs"]
    HT --> INIT["init.php<br/>finds the private app/ folder"]
    INIT --> BOOT["bootstrap.php<br/>config, error handling,<br/>security headers, session, PDO"]
    BOOT --> Q{"Page or API?"}
    Q -- Page --> PG["page script<br/>require_login, query data"]
    PG --> LAY["layout.php<br/>full document or JSON fragment"]
    Q -- API --> API["api_start<br/>login + CSRF, release session lock"]
    API --> JSON["JSON response"]
    LAY --> B
    JSON --> B
```

Notable details:

- `bootstrap.php` synchronises the MySQL session time zone with PHP, which removes a classic shared-hosting bug where ring timeouts misbehave because the two clocks disagree.
- API endpoints call `session_write_close()` straight after authentication so concurrent polls never queue on PHP's session file lock.
- If `config.local.php` is missing, every request is redirected to `install.php`.

## 5. Signaling without a daemon

A conventional design keeps a WebSocket server running to push messages. Visora replaces it with a **message inbox in MySQL** and **adaptive polling**.

**Server side (`api/rtc.php`, `app/lib/rtc.php`)**

| Action | Purpose |
|---|---|
| `poll` | Heartbeat (updates `last_seen`) and returns new signals since the last id. Also sweeps timed-out calls. |
| `call` | Validates and creates a call; rejects with `busy`, `muted` (do not disturb) or `offline`. |
| `accept`, `decline`, `hangup` | Moves the call through its state machine. |
| `signal` | Relays `offer`, `answer`, `ice` and `relay_request` items to the other participant. |
| `ice` | Returns ICE servers. With `relay=1`, also returns relay credentials (only mid-call, rate-limited). |
| `presence` | Online, busy or offline for the caller's contacts. |

**Signal types** stored in the `signals` table: `incoming`, `accepted`, `answered`, `offer`, `answer`, `ice`, `relay_request`, `ended`.

**Client side (`assets/js/rtc.js`)**

| State | Poll interval |
|---|---|
| Idle | 2.5 s |
| Ringing or connecting | 0.7 s |
| Connected | 2.0 s (to notice a hang-up) |

Polling runs in a **Web Worker** so browsers do not throttle it in background tabs. Signals are processed in order through a promise queue, and outgoing candidates are batched (120 ms) to keep request counts low.

**Robustness without a daemon**

- *Presence* is a heartbeat: a user counts as online if seen in the last 25 seconds.
- *Timeouts* are enforced by whoever polls next: an unanswered call ends after 45 s; a ringing call whose caller disappeared (20 s) is cancelled; an active call whose peer vanished (40 s) is ended.
- *Ending a call is idempotent*: a single guarded `UPDATE ... WHERE state <> 'ended'` decides the winner, so the call log and notifications are written exactly once even if both sides hang up together.
- *Housekeeping*: stale signals (over 10 minutes) and old ended calls are purged opportunistically.
- *Stale pages*: when a page loads, any call it left behind is hung up, and a call that is ringing right now is shown immediately.

## 6. Call lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant A as Caller browser
    participant S as Visora server
    participant B as Callee browser
    A->>A: Ask for microphone and camera
    A->>S: call (receiver, type)
    S->>S: Check busy, do not disturb, offline. Create call "ringing"
    S-->>A: call_key
    S-->>B: signal "incoming" (on next poll)
    B->>B: Ring, notify, show accept or decline
    B->>B: Ask for microphone and camera
    B->>S: accept
    S-->>A: signal "accepted" (on next poll)
    A->>S: signal offer
    S-->>B: offer
    B->>S: signal answer
    S-->>A: answer
    A-->>B: ICE candidates relayed through the server
    A<<->>B: Direct encrypted media (peer to peer)
    A->>S: hangup
    S->>S: End call once, write one log row
    S-->>B: signal "ended"
```

```mermaid
stateDiagram-v2
    [*] --> ringing: call placed
    ringing --> active: callee accepts
    ringing --> ended: declined, cancelled, timeout, busy, muted, offline
    active --> ended: hang-up, peer disconnected
    ended --> [*]: logged once (completed, missed, declined or busy)
```

The caller offers and the callee answers. The callee prepares its media and peer connection *before* accepting, so the offer can never arrive early.

## 7. Automatic relay fallback

```mermaid
flowchart TD
    S([Call accepted]) --> D["Connect with free STUN<br/>(direct route)"]
    D --> Q{"Connected within<br/>about 8 seconds?"}
    Q -- Yes --> OK(["Direct, encrypted media<br/>no relay used"])
    Q -- No --> R{"Relay configured?"}
    R -- No --> W["Wait up to 25 s total,<br/>then show a clear message"]
    R -- Yes --> C["Fetch short-lived credentials<br/>(only if in a call, rate-limited)"]
    C --> RS["ICE restart with relay servers<br/>status: Finding a better route"]
    RS --> Q2{"Connected?"}
    Q2 -- Yes --> OK2(["Media via Cloudflare TURN"])
    Q2 -- No --> F["End with a clear message"]
```

Key properties:

- **Cheapest by default.** Relay credentials are requested only after the direct attempt fails, so most calls consume no relay bandwidth.
- **Either side can trigger it.** If the callee notices first it sends `relay_request`; the caller (the offerer) performs the ICE restart.
- **Secrets stay server-side.** The Cloudflare API token never reaches a browser. The server exchanges it for credentials valid for a few hours, and issues them only to a signed-in user who is currently in a call, at most 30 times per hour.
- **Also covers mid-call drops.** If an established call fails, the same one-time restart is attempted (implemented; not yet exercised in testing).
- **Provider-agnostic.** Cloudflare credentials, a static-credential TURN provider and a self-hosted coturn (time-limited HMAC credentials) are all supported. `relay_mode: always` offers the relay from the start.

## 8. Data model

```mermaid
erDiagram
    users ||--o{ contacts : "has"
    users ||--o{ contacts : "is saved in"
    users ||--o{ call_logs : "makes or receives"
    users ||--o{ calls : "places or receives"
    users ||--o{ signals : "sends or receives"
    users ||--o{ password_resets : "requests"
    users ||--o{ operation_logs : "generates"
    calls ||--o{ signals : "carries"
    calls ||--o| call_logs : "becomes"

    users {
        int id PK
        string username UK
        string email UK
        string lastname
        string password "hashed"
        string call_id UK "9 digits"
        string profile_pic
        string ringtone
        bool is_muted "do not disturb"
        datetime last_seen "presence heartbeat"
        datetime missed_seen_at
        datetime password_changed_at
    }
    contacts {
        int user_id FK
        int contact_user_id FK
        string nickname
        bool is_favorite
    }
    calls {
        bigint id PK
        char call_key UK
        int caller_id FK
        int receiver_id FK
        enum call_type "voice or video"
        enum state "ringing, active, ended"
        string end_reason
        datetime answered_at
    }
    signals {
        bigint id PK "poll cursor"
        char call_key FK
        int from_id FK
        int to_id FK
        string type
        text payload
    }
    call_logs {
        int id PK
        char call_key UK "one row per call"
        int caller_id FK
        int receiver_id FK
        enum status "completed, missed, declined, busy"
        int duration_seconds
        bool hidden_caller
        bool hidden_receiver
    }
    password_resets {
        int user_id FK
        char token_hash UK "SHA-256, never the token"
        datetime expires_at
        datetime used_at
    }
    operation_logs {
        int user_id FK
        string event
        string ip_address
        string browser
        string city
    }
    rate_limits {
        string bucket
        int created_at
    }
```

| Table | Purpose | Lifetime |
|---|---|---|
| `users` | Accounts, presence, preferences | Permanent |
| `contacts` | Per-user address book (favourites, nicknames) | Permanent |
| `calls` | Live call state machine | Ended calls purged after a day |
| `signals` | Inbox of WebRTC messages (poll cursor is the auto-increment id) | Purged after 10 minutes |
| `call_logs` | History, one authoritative row per call; deleting hides it for one user only | Permanent |
| `password_resets` | Hashed single-use reset tokens | Expire after 60 minutes |
| `operation_logs` | Account activity shown on the profile page | Permanent |
| `rate_limits` | Sliding-window counters | Purged after a day |

## 9. Front-end architecture

- **App shell.** One persistent shell (sidebar, top bar, call layer, toasts, modal). Navigation requests return a JSON fragment that replaces the page area, so the WebRTC state and polling worker live across pages.
- **Page controllers.** `app.js` registers one controller per page with `init()` and `destroy()` hooks, so listeners and timers never leak between pages.
- **Responsive navigation.** The sidebar is always on the left: full labels from 1100 px, an icon rail from 768 px, and a slide-in drawer below that.
- **Design system.** Tokens (colour, radius, shadow, type) in CSS variables, with a complete dark theme. Visora Blue `#0D6EFD`, true black and white form the palette; the logo's violet appears only in gradients.
- **3D and motion.** CSS 3D transforms for the sign-in scene and the Call ID card; tactile dialpad keys; speaker-reactive avatar rings driven by a Web Audio analyser. All motion is disabled under `prefers-reduced-motion`.
- **Call UI.** Incoming (card on desktop, full screen on phones), stage with controls dock, draggable picture-in-picture, and a minimised pill.

## 10. Security model

| Concern | Control |
|---|---|
| SQL injection | Prepared statements throughout; integers cast for `LIMIT`. |
| Cross-site request forgery | Per-session token on every write (header or form field); logout is token-protected. |
| Session attacks | Session ID regenerated at sign-in; HttpOnly, SameSite=Lax, Secure on HTTPS cookies; private session folder; unique cookie name. |
| Password storage | `password_hash` (bcrypt or better); transparent re-hash on sign-in. |
| Brute force | Sign-in limited per username and per IP; sign-up, reset requests, lookups and password changes are limited too. |
| Account enumeration | Reset responses are identical whether or not an account exists. |
| Reset links | 256-bit random token; only its SHA-256 is stored; single-use; 60-minute expiry; all other sessions invalidated on change. |
| Call ID scanning | Lookups limited to 40 per minute per user. |
| Relay abuse | Credentials only for users currently in a call; 30 per hour; token kept server-side. |
| XSS | Output escaped on the server; client templates escape every dynamic value. |
| File uploads | Images validated by content and re-encoded when GD is available (also removes location metadata); ringtones verified as MP3; random file names; PHP execution disabled in the uploads folder. |
| Information leakage | Errors logged privately, never displayed; `app/`, `.sql`, `.log` and `.md` files blocked from the web; security headers set. |
| Media privacy | WebRTC encrypts media in transit; the application server never receives it. |

## 11. Capacity and deployment

Signaling load is predictable: each signed-in browser makes one small request every 2.5 s while idle.

| Signed-in users | Idle requests per second | Typical fit |
|---|---|---|
| 25 | about 10 | Any shared plan |
| 50 | about 20 | Shared plan |
| 100 | about 40 | Upper end of shared hosting; consider a VPS |
| 250 | about 100 | VPS |

Each request is a handful of indexed primary-key queries plus one conditional heartbeat write. Because the signaling logic is isolated in `app/lib/rtc.php`, it can later be fronted by an in-memory cache (APCu or Redis) or replaced with server-sent events or WebSockets on a VPS without touching the rest of the application.

Hosting notes: HTTPS is mandatory for camera and microphone access (except on `localhost`). A TURN relay is optional but recommended for calls across mobile networks. See [`DEPLOY.md`](../DEPLOY.md).

## 12. Design decisions and trade-offs

| Decision | Alternatives considered | Why this choice | Cost |
|---|---|---|---|
| **HTTP polling in a Web Worker** for signaling | WebSockets; server-sent events | Only option that works on shared hosting; SSE would hold one PHP worker per user open. | A little latency (about 0.7 to 2.5 s per hop) and steady request load. |
| **Signals in MySQL** | Files, APCu, Redis | Present on every host, transactional, easy to inspect. | Database writes per signal; purged quickly. |
| **STUN first, relay on demand** | Always include TURN | Spends relay bandwidth only on calls that need it. | A few extra seconds on difficult networks. |
| **Server-authoritative call log** | Each client logs its own calls | One truthful row per call, no forgery. | Server must detect hang-ups and timeouts itself. |
| **Vanilla JS and hand-written CSS** | React, Tailwind, Bootstrap | No build step or CDN; tiny payload; full control of the look. | More code to maintain by hand. |
| **In-app navigation (fragment swap)** | Full page loads; a single-page framework | Keeps calls alive across pages with minimal complexity. | Page logic must clean up after itself (`destroy()`). |
| **Private `app/` folder plus web installer** | Edit config files by hand | Safe defaults and approachable for non-developers. | Installer must be deleted after use. |

## 13. Verification status

During development the system was exercised end to end with automated Chromium sessions, using two simultaneous users and synthetic camera and microphone input:

| Area | Result |
|---|---|
| Voice and video call over HTTP signaling | Connected; audio and video tracks live |
| Decline, cancel while ringing, do not disturb, offline | Correct notices; one log row each |
| Call survives in-app navigation | Yes |
| Forgot and reset password with real email delivery to a test SMTP server | Works; link single-use; old password rejected |
| Installer from a clean state, including SMTP test | Works; locks itself afterwards |
| Upgrade of the original schema (MyISAM, MySQL 8 collation) on MariaDB | Data preserved and back-filled |
| Relay fallback with a real TURN server and a simulated Cloudflare credential API | Direct route blocked: switched automatically; normal calls used no relay |
| Relay credential rules (anonymous 401, signed in but not in a call 403) | Enforced |
| Horizontal overflow check, 360 px to 1920 px | None on any page |

**Not yet verified:** Firefox and Safari, PHP 7.4, MySQL 5.7, real Cloudflare servers, real mobile networks, and load beyond a few users. These are the first items for a production pilot. An automated test suite in the repository is a recommended next step.
