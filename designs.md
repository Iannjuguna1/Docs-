# E-Bikes Platform — UI Design Document

> **Audience:** UI/UX designers and frontend developers building `ebikes-web` (Angular) and `ebikes-mobile` (Flutter).
> **Last updated:** 2026

---

## Table of Contents

1. [Screen Inventory](#1-screen-inventory)
2. [Design System](#2-design-system)
3. [Angular Web App — Rider Screens](#3-angular-web-app--rider-screens)
4. [Angular Web App — Admin/Staff Screens](#4-angular-web-app--adminstaff-screens)
5. [Flutter Mobile App — Auth Flow](#5-flutter-mobile-app--auth-flow)
6. [Flutter Mobile App — Main Navigation](#6-flutter-mobile-app--main-navigation)
7. [Real-Time UI Behaviour (SignalR)](#7-real-time-ui-behaviour-signalr)
8. [Guest State UI](#8-guest-state-ui)
9. [Wallet UI](#9-wallet-ui)
10. [Localisation Considerations](#10-localisation-considerations)
11. [Appendix A: Web vs Mobile Interaction Differences](#appendix-a-web-vs-mobile-interaction-differences)

---

## 1. Screen Inventory

### 1.1 Angular Web App (ebikes-web)

| # | Screen | Route | Role(s) | Auth Required | Notes |
|---|--------|-------|---------|---------------|-------|
| W-01 | Home / Dashboard | `/` | driver, guest | No (empty state for guest) | CO₂ stats, activity feed, quick actions |
| W-02 | Map | `/map` | all | No (public map data) | Google Maps base, charger pins |
| W-03 | Battery | `/battery` | driver, guest | No (empty state for guest) | SOC, health, history |
| W-04 | Charge — Entry | `/charge` | driver, guest | No (prompt on action) | 3 entry methods |
| W-05 | Charge — Socket Detail | `/charge/detail/:id` | driver | Yes (redirect if guest) | Pre-session info card |
| W-06 | Charge — Active Session | `/charge/session/:id` | driver | Yes | Live real-time card |
| W-07 | Charge — Session Summary | `/charge/summary/:id` | driver | Yes | Post-session receipt |
| W-08 | Account — Profile | `/account` | driver, guest | No (empty/prompt) | Profile overview |
| W-09 | Account — Bike Registration | `/account/bikes` | driver | Yes | Manage registered bikes |
| W-10 | Account — Ride History | `/account/history` | driver | Yes | Sessions & stats |
| W-11 | Account — Payment Methods | `/account/payments` | driver | Yes | Wallet + top-up methods |
| W-12 | Account — Notifications | `/account/notifications` | driver | Yes | Channel preferences |
| W-13 | Account — Data Export | `/account/export` | driver | Yes | Download My Data |
| W-14 | Account — Fault Report | `/account/fault` | driver | Yes | Report charger issue |
| W-15 | Account — Help | `/account/help` | all | No | FAQ / support links |
| W-16 | Auth — Sign In | `/auth/signin` | guest | No | Email + password |
| W-17 | Auth — Register | `/auth/register` | guest | No | New account form |
| W-18 | Auth — MFA / TOTP | `/auth/mfa` | guest | No | 2FA code entry |
| W-19 | Auth — Forgot Password | `/auth/forgot-password` | guest | No | Reset via email |
| W-20 | Admin — Charger Management | `/admin/chargers` | admin, super_admin | Yes | Add / edit / decommission |
| W-21 | Admin — Session Review | `/admin/sessions` | all staff | Yes | Search + filter sessions |
| W-22 | Admin — User Management | `/admin/users` | all staff | Yes | View / suspend / delete |
| W-23 | Admin — Payment Records | `/admin/payments` | admin, super_admin, financial_support | Yes | Transaction history |
| W-24 | Admin — Refund Workflow | `/admin/payments/:id/refund` | admin, super_admin, financial_support | Yes | Issue full/partial refund |
| W-25 | Admin — Hardware Diagnostics | `/admin/diagnostics` | admin, super_admin, technical_support | Yes | OCPP status, faults |
| W-26 | Admin — Notes & Flags | `/admin/notes` | all staff | Yes | Contextual notes on records |
| W-27 | Admin — Audit Log | `/admin/audit` | all staff | Yes | Immutable action log |
| W-28 | Admin — Role Management | `/admin/roles` | super_admin | Yes | Assign / revoke roles |
| W-29 | Admin — System Config | `/admin/config` | super_admin | Yes | Service config, constants |


### 1.2 Flutter Mobile App (ebikes-mobile)

| # | Screen | Navigator Location | Auth Required | Notes |
|---|--------|--------------------|---------------|-------|
| M-01 | Welcome / Onboarding | Auth flow (root) | No | First-launch slides |
| M-02 | Sign In | Auth flow | No | Email + password |
| M-03 | Register | Auth flow | No | New account |
| M-04 | MFA / TOTP | Auth flow | No | After sign-in |
| M-05 | Forgot Password | Auth flow | No | Reset link |
| M-06 | Home Tab | Bottom nav tab 1 | No (empty state) | Stats, feed, quick actions |
| M-07 | Map Tab | Bottom nav tab 2 | No (real data) | Google Maps + pins |
| M-08 | Map — Charger Detail Sheet | Modal bottom sheet | No (details) / Yes (charge) | Socket info |
| M-09 | Map — Filter Bottom Sheet | Modal bottom sheet | No | Filter controls |
| M-10 | Battery Tab | Bottom nav tab 3 | No (empty state) | SOC, health, history |
| M-11 | Charge Tab | Bottom nav tab 4 | No (prompt) | Entry method selector |
| M-12 | Charge — QR Scan Overlay | Full-screen overlay | Yes | Camera scan |
| M-13 | Charge — Manual ID Entry | Sheet / modal | Yes | Keyboard entry |
| M-14 | Charge — Socket Detail | Full screen | Yes | Pre-plug-in info screen — charging starts automatically on plug-in |
| M-15 | Charge — Wallet Insufficient | Inline state | Yes | Top-up prompt (shown after plug-in if balance insufficient) |
| M-16 | Charge — Active Session (auto-started) | Full screen | Yes | App navigated here automatically via SignalR on plug-in |
| M-17 | Charge — Active Session | Full screen | Yes | Live real-time card |
| M-18 | Charge — Idle Warning Banner | Inline banner on M-17 | Yes | Idle fee notice |
| M-19 | Charge — Session Summary | Full screen | Yes | Post-session receipt |
| M-20 | Account Tab | Bottom nav tab 5 | No (prompt) | Profile overview |
| M-21 | Account — Edit Profile | Pushed screen | Yes | Name, email, phone |
| M-22 | Account — Bike List | Pushed screen | Yes | Registered bikes |
| M-23 | Account — Ride History | Pushed screen | Yes | Sessions list |
| M-24 | Account — Wallet | Pushed screen | Yes | Balance + holds |
| M-25 | Account — Top-Up Flow | Pushed screen | Yes | Method select → pay |
| M-26 | Account — STK Push Wait | Blocking overlay | Yes | Payment wait |
| M-27 | Account — Notification Settings | Pushed screen | Yes | Toggle preferences |
| M-28 | Account — Data Export | Pushed screen | Yes | Request + download |
| M-29 | Account — Fault Report | Pushed screen | Yes | Report charger fault |
| M-30 | Account — Sign Out | Inline action | Yes | Confirm dialog |

---


## 2. Design System

### 2.1 Colour Palette

All colours are defined as design tokens shared across Angular (CSS custom properties) and Flutter (`ThemeData`). Both platforms use the same token names and values.

| Token | Hex | Usage |
|-------|-----|-------|
| `--color-primary-500` | `#00A86B` | Primary CTAs, active state, brand accent (Evoke green) |
| `--color-primary-700` | `#007A4D` | Hover / pressed primary state |
| `--color-primary-100` | `#D6F5E8` | Primary tinted backgrounds, success banners |
| `--color-neutral-900` | `#0F1923` | Body text, headings |
| `--color-neutral-700` | `#2C3E50` | Secondary text, labels |
| `--color-neutral-500` | `#6B7280` | Placeholder text, disabled labels |
| `--color-neutral-200` | `#E5E7EB` | Dividers, card borders |
| `--color-neutral-50`  | `#F9FAFB` | Page backgrounds, card fills |
| `--color-white`       | `#FFFFFF` | Surface backgrounds |
| `--color-error-500`   | `#EF4444` | Error text, error borders, faulted pin |
| `--color-error-100`   | `#FEE2E2` | Error banners, tinted backgrounds |
| `--color-warning-500` | `#F59E0B` | Idle fee warning, low battery, occupied pin |
| `--color-warning-100` | `#FEF3C7` | Warning banners |
| `--color-info-500`    | `#3B82F6` | Info banners, tooltips |
| `--color-info-100`    | `#DBEAFE` | Info tinted backgrounds |
| `--color-offline-500` | `#9CA3AF` | Offline / unknown charger pin |

**Charger pin colours (OCPP status mapping):**

| OCPP Status | Pin Colour Token | Label |
|-------------|-----------------|-------|
| Available   | `--color-primary-500` (green) | Available |
| Occupied    | `--color-warning-500` (amber) | Occupied |
| Faulted     | `--color-error-500` (red) | Faulted |
| Offline     | `--color-offline-500` (grey) | Offline |

> Status is **never** communicated by colour alone. Every pin has a visible text label or accessible tooltip (WCAG 1.4.1).


### 2.2 Typography

| Token | Font | Weight | Size (web) | Size (mobile) | Usage |
|-------|------|--------|-----------|---------------|-------|
| `--type-heading-xl` | Inter | 700 | 32px | 28sp | Page titles |
| `--type-heading-lg` | Inter | 700 | 24px | 22sp | Section headings |
| `--type-heading-md` | Inter | 600 | 20px | 18sp | Card headings |
| `--type-heading-sm` | Inter | 600 | 16px | 16sp | Sub-headings |
| `--type-body-lg`    | Inter | 400 | 16px | 16sp | Primary body text |
| `--type-body-md`    | Inter | 400 | 14px | 14sp | Secondary body, labels |
| `--type-body-sm`    | Inter | 400 | 12px | 12sp | Captions, timestamps |
| `--type-label`      | Inter | 500 | 12px | 12sp | Chip labels, badge text |
| `--type-mono`       | JetBrains Mono | 400 | 13px | 13sp | Charger IDs, session IDs |

- Line height: 1.5× for body, 1.2× for headings.
- Font sizes respect the device/browser text-size preference. No sizes hardcoded in `px` on Flutter — use `sp`.
- Minimum rendered font size: 12sp / 12px.

### 2.3 Spacing Scale

Base-8 grid (8dp / 8px):

| Token | Value | Usage |
|-------|-------|-------|
| `--space-1` | 4px / 4dp | Tight internal padding |
| `--space-2` | 8px / 8dp | Default internal padding, icon-to-text gap |
| `--space-3` | 12px / 12dp | Form field internal padding |
| `--space-4` | 16px / 16dp | Card padding, section gap |
| `--space-5` | 20px / 20dp | Large section padding |
| `--space-6` | 24px / 24dp | Between major sections |
| `--space-8` | 32px / 32dp | Page horizontal margin (desktop) |
| `--space-10` | 40px / 40dp | Large vertical gaps |
| `--space-12` | 48px / 48dp | Minimum tap target size |

### 2.4 Component Tokens

| Token | Value | Applies To |
|-------|-------|-----------|
| `--radius-sm` | 4px / 4dp | Chips, badges |
| `--radius-md` | 8px / 8dp | Form inputs, small cards |
| `--radius-lg` | 12px / 12dp | Standard cards |
| `--radius-xl` | 16px / 16dp | Bottom sheets, large cards |
| `--radius-pill` | 9999px | Buttons, status pills |
| `--shadow-sm` | `0 1px 3px rgba(0,0,0,.10)` | Subtle card elevation |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,.12)` | Floating cards, bottom sheet |
| `--shadow-lg` | `0 12px 32px rgba(0,0,0,.16)` | Modals, overlays |
| `--transition-base` | `150ms ease-in-out` | All interactive state transitions |
| `--focus-ring` | `2px solid var(--color-primary-500)` | Keyboard focus indicator (WCAG 2.4.7) |


### 2.5 Accessibility Commitments

**Web (Angular) — WCAG 2.1 AA:**
- All pages pass `axe-core` automated audit; violations fail the CI build.
- Semantic HTML throughout: `<button>` for actions, `<a>` for navigation, `<main>`, `<nav>`, `<section>`, `<header>`, `<footer>`.
- Every form input has an associated `<label>` — never placeholder-only.
- `aria-live="polite"` regions wrap real-time updates (charging cost, SOC%).
- Visible focus ring on all focusable elements using `--focus-ring` token.
- Map charger pins have a keyboard-accessible list-view alternative.
- Colour contrast ≥4.5:1 for normal text, ≥3:1 for large text and UI components.

**Mobile (Flutter) — WCAG 2.1 AA equivalent:**
- All interactive widgets have `Semantics` labels (TalkBack / VoiceOver).
- Minimum tap target: 48×48 dp on all tappable elements.
- Font sizes use `sp` (respects system text scale).
- Modals and bottom sheets trap focus; dismissible via back-gesture or close button.
- Payment confirmation screens announce the full price before the user confirms.
- QR scan always has a manual ID entry fallback.

---

## 3. Angular Web App — Rider Screens

### 3.1 Global Layout

```
┌─────────────────────────────────────────────────────────┐
│  TopBar: [Logo]  [Home] [Map] [Battery] [Charge] [Acct] │
│          (desktop: horizontal nav | mobile: hamburger)  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│                    <router-outlet>                      │
│                    (page content)                       │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  Footer: Language toggle | Terms | Privacy | EPRA note  │
└─────────────────────────────────────────────────────────┘
```

- **Breakpoints:** Mobile (<640px), Tablet (640–1024px), Desktop (>1024px).
- On mobile the top-bar collapses to hamburger + logo. No bottom tab bar on web.
- Language toggle (EN / SW) in footer and account dropdown.
- Auth indicator in top-bar: avatar + name when signed in; "Sign In / Register" when guest.
- `aria-current="page"` on the active nav link.


### 3.2 Home / Dashboard (W-01)

**Layout (authenticated):**
```
┌───────────────────────────────────────────────────────────┐
│  Good morning, [Name] 👋              [Wallet: KSh 454]   │
├───────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐               │
│  │  CO₂ Saved       │  │  CO₂ Emitted     │               │
│  │  6.11 kg  🌱     │  │  0.49 kg         │               │
│  │  ≈ 0.3 trees     │  │  this month      │               │
│  └──────────────────┘  └──────────────────┘               │
│  ┌────────────────────────────────────────────────────┐   │
│  │  Total Distance    Total Sessions    Total kWh     │   │
│  │  1,240 km          37 sessions       52.3 kWh     │   │
│  └────────────────────────────────────────────────────┘   │
│                                                           │
│  Quick Actions                                            │
│  [▶ Start a Charge]          [🗺 View Map]                │
│                                                           │
│  Recent Activity                                          │
│  ┌────────────────────────────────────────────────────┐   │
│  │  ● Charged 3.2 kWh at Westgate Mall   Jun 1, 08:35 │   │
│  │    KSh 57.60 · 30 min · 80% target reached         │   │
│  ├────────────────────────────────────────────────────┤   │
│  │  ● Charged 1.8 kWh at Garden City     May 30, 14:12│   │
│  │    KSh 32.40 · 17 min · full charge                │   │
│  └────────────────────────────────────────────────────┘   │
│  [View full history →]                                    │
└───────────────────────────────────────────────────────────┘
```

**Components:**
- **WalletBadge** — top-right; shows available balance. Colour: green (healthy), amber (low), red (in debt). Tapping routes to the payments screen. Hidden for guests.
- **StatCard** — reusable card: icon + value + subtitle. Used for CO₂ and summary metrics.
- **QuickActionButton** — full-width on mobile, side-by-side on desktop. Primary CTA style.
- **ActivityFeedItem** — session row: status dot (green = completed, red = voided), charger name, date, cost, duration, target outcome.

**Guest state:** Illustration + "Sign in to see your stats" headline + "Sign In" and "Create Account" CTAs. Map button still visible.

**Accessibility:**
- `aria-live="polite"` on the wallet badge (updates after payment events).
- `aria-label` on each stat card describing value and unit.
- Activity feed items in a `<ul role="feed">`.


### 3.3 Map (W-02)

**Layout:**
```
┌──────────────────────────────────────────────────────────────┐
│  ┌────────────────────────────────────────────────────────┐  │
│  │   [Filters ▾]  Speed: Fast  Availability: ✓ Available  │  │
│  │   Connector: All  Distance: 5km  Price: Any  [Clear]   │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────┐  ┌─────────────────────┐   │
│  │                             │  │  Charger Detail      │   │
│  │   ← Google Maps Base Map →  │  │  Panel (right side)  │   │
│  │                             │  │  (shown on pin tap)  │   │
│  │   🟢 •   🟡 •   🔴 •       │  │                      │   │
│  │   [📍 My Location]          │  └─────────────────────┘   │
│  └─────────────────────────────┘                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Charger List  (keyboard-accessible map alternative)  │  │
│  │  Westgate Mall · 0.3 km · 🟢 Available · KSh 18/kWh  │  │
│  │  Garden City   · 1.2 km · 🟡 Occupied  · KSh 18/kWh  │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**Filter controls:**

| Filter | Control | Values |
|--------|---------|--------|
| Charge speed | Toggle | Fast (6.6kW) / All |
| Availability | Toggle | Available now / All |
| Connector type | Dropdown | Type 6 DC / All |
| Distance radius | Slider | 1–25 km |
| Price range | Dual-handle slider | KSh 0–50/kWh |
| Outlet count | Checkbox | Single / Dual / Both |

**Charger Detail Panel** (desktop right-side; mobile: bottom sheet):
```
┌──────────────────────────────────────────┐
│  Evoke Fast Charging Station             │
│  Westgate Mall, Nairobi  · 0.3 km       │
│  ●  Available   [2 outlets]              │
├──────────────────────────────────────────┤
│  Power: up to 6.6kW  Connector: Type 6 DC│
│  Input:  AC 220V ±15%, 32A, 50Hz         │
│  Output: 48–140V DC, max 80A             │
│  Efficiency: ≥95%  |  PF: ≥0.99          │
│  Protection: IP54 (indoor/outdoor)       │
│  Auth: RFID card or app-based            │
│  Access: 24/7  |  Operator: Evoke Networks│
├──────────────────────────────────────────┤
│  Pricing                                 │
│  KSh 18.00 / kWh                        │
│  KSh 0.50 / min                         │
│  KSh 0.00 session fee                   │
├──────────────────────────────────────────┤
│  Estimated time: 30%→80% ≈ 30 min        │
├──────────────────────────────────────────┤
│   ⚡ Plug in to start charging            │
│      No button press needed              │
└──────────────────────────────────────────┘
```

- The "Start Charge" button is replaced with a plug-in instruction. Session starts automatically when the driver inserts the connector.
- If the charger is Faulted or Offline, the plug-in instruction shows as disabled with a tooltip: "This charger is currently unavailable."
- If guest, viewing socket detail is allowed but a sign-in prompt appears on the screen explaining that authentication is required before plugging in.

**Accessibility:**
- Charger list below map provides full keyboard/screen-reader access with `role="list"`.
- Status changes update an `aria-live="polite"` region in the list.


### 3.4 Battery (W-03)

**Layout (authenticated):**
```
┌──────────────────────────────────────────────────────────┐
│  Battery Status                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Bike: [KCA 123A ▾]                             │    │
│  │  ████████████░░░░░░  73%                        │    │
│  │  Health:  ████████░░  82%  ⬡ Good               │    │
│  │  Last updated: Jun 1, 08:35 (via OCPP session)  │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
│  Charge History                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │  [SOC% line graph — last 30 sessions]            │    │
│  │   100% ▂▄▆█ ▂▃▇ ▁▄▅▇ ▂▃▆█                      │    │
│  │     0% ──────────────────────────────────────── │    │
│  └─────────────────────────────────────────────────┘    │
│  Jun 1   Westgate     30%→80%   3.2 kWh   30 min        │
│  May 30  Garden City  45%→100%  1.8 kWh   17 min        │
└──────────────────────────────────────────────────────────┘
```

**Components:**
- **BikeSelectorDropdown** — visible only with multiple registered bikes. Defaults to primary bike.
- **SocBar** — horizontal progress bar + percentage label. Green >50%, Amber 20–50%, Red <20%. Colour and label both communicate state.
- **HealthBadge** — icon + text: "Excellent" (>90%), "Good" (70–90%), "Fair" (50–70%), "Poor" (<50%).
- **SocHistoryChart** — line chart, x-axis = date, y-axis = 0–100%. Hover tooltip. Table alternative for screen readers.
- **SessionHistoryRow** — compact rows below the chart.

**Guest state:** Empty battery gauge at 0%. Prompt: "Sign in to monitor your battery health."

**Accessibility:**
- SocBar uses `role="meter"` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, and `aria-label`.
- Chart provides a data table alternative via `aria-describedby`.

---

### 3.5 Charge Entry (W-04)

```
┌──────────────────────────────────────────────────────┐
│  Start a Charge                                      │
│                                                      │
│  Find your charger, then plug in to start            │
│                                                      │
│  ┌─────────────────┐  ┌─────────────────┐            │
│  │  🗺  Select on  │  │  📷  Scan QR    │            │
│  │     Map         │  │     Code        │            │
│  └─────────────────┘  └─────────────────┘            │
│                                                      │
│  ┌──────────────────────────────────────────┐        │
│  │  🔢  Enter Charger ID                    │        │
│  │  ┌────────────────────────────────────┐  │        │
│  │  │  e.g. EVK-0042                     │  │        │
│  │  └────────────────────────────────────┘  │        │
│  │  [Look Up Charger]                        │        │
│  └──────────────────────────────────────────┘        │
│                                                      │
│  Wallet Balance: KSh 454.75  [Top Up]               │
└──────────────────────────────────────────────────────┘
```

- **Select on Map** → navigates to the map pre-filtered for available chargers.
- **Scan QR** → opens a QR scanner modal using the browser camera. On scan, resolves the charger and navigates to the socket detail screen.
- **Enter Charger ID** → monospace text input. Shows an error if the charger is not found.
- Wallet balance shown to authenticated users. Guests see a "Sign in to check your balance" placeholder.
- Guest tapping any action → sign-in screen with return destination preserved.
- All flows converge at the socket detail screen. **Charging starts automatically when the driver plugs in — no "Start Charge" button tap needed.**


### 3.6 Charge — Socket Detail (W-05)

```
┌───────────────────────────────────────────────────────────────┐
│  ← Back                 Evoke Fast Charging Station           │
│                         Westgate Mall · 0.3 km                │
│  ●●  2 outlets  |  🟢 Available                               │
│                                                               │
│  Technical Specification                                      │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  Model:    Evoke Fast Charge Station                  │    │
│  │  Power:    up to 6.6kW | Input: AC 220V±15%, 32A     │    │
│  │  Output:   48–140V DC, max 80A                        │    │
│  │  Eff:      ≥95%  |  PF: ≥0.99  |  Rating: IP54       │    │
│  │  Auth:     RFID or app-based                          │    │
│  │  Safety:   Over-voltage, under-voltage, overload,     │    │
│  │            over-temperature protection                │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  Pricing (EPRA Guideline 8)                                  │
│  KSh 18.00 / kWh  |  KSh 0.50 / min  |  KSh 0.00 session   │
│                                                               │
│  Charge Target    [──────●──────] 80%                        │
│  Stop when my battery reaches: 80%                           │
│                                                               │
│  Cost Estimate    ~KSh 32–45 to reach 80%                    │
│  (Updated with your battery's actual data when you plug in)  │
│  Wallet Balance   KSh 454.75  ✓  Sufficient                  │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │   ⚡  Plug in to start charging automatically         │     │
│  │      No button press needed                          │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                               │
│  Idle fee: KSh 0.50/min after 10 min grace period            │
└───────────────────────────────────────────────────────────────┘
```

**Interaction rules:**
- Target slider: range 50–100%, default 80%. Cost estimate refreshes on slider stop.
- **There is no "Start Charge" button.** The session starts automatically when the driver plugs in. The CAN handshake fires `StatusNotification (Preparing)` which triggers the wallet check and hold creation.
- If wallet balance is insufficient after plug-in → `RemoteStopTransaction` sent, app shows "Top Up Wallet" CTA. Driver can top up and plug in again.
- Faulted or Offline charger → plug-in indicator shown as disabled with explanation tooltip.
- Idle fee note is always visible.
- On plug-in: SignalR push navigates app automatically to active session screen.

---

### 3.7 Charge — Active Session (W-06)

```
┌──────────────────────────────────────────────────────────┐
│  ← Back (session continues in background)                │
│  ⚡ Charging in Progress   Westgate Mall · Outlet 1       │
│  Started automatically on plug-in                        │
│                                                          │
│  ┌───────────────────────────────────────────────────┐  │
│  │  🔋 65%  ████████████░░░░░░░░ (animated live)     │  │
│  │                                                   │  │
│  │  kWh consumed   2.10 kWh                          │  │
│  │  Running cost   KSh 37.80                         │  │
│  │  Power          6.5 kW                            │  │
│  │  Time elapsed   00:23:14                          │  │
│  │  Est. remaining ≈ 8 min (to 80% target)           │  │
│  │  Wallet held    KSh 60.00 (reserved)              │  │
│  │  You'll only pay actual usage                     │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  [⏹ Stop Charging]                                       │
│                                                          │
│  ⚠ Idle fee: KSh 0.50/min starts 10 min after session    │
│    ends if bike remains connected.                       │
└──────────────────────────────────────────────────────────┘
```

**Idle warning banner** (overlays top when session ends and bike stays plugged in):
```
┌──────────────────────────────────────────────────────────┐
│  ⚠  Your charge is complete. Idle fee starts in 8:42     │
│     Unplug your bike now to avoid extra charges.         │
│                           [Dismiss]                      │
└──────────────────────────────────────────────────────────┘
```
- Amber background, warning icon, countdown timer. `aria-live="assertive"` for immediate screen-reader announcement.

**Payment failed inline feedback:**
```
┌──────────────────────────────────────────────────────────┐
│  ✖  Payment failed — Insufficient funds                  │
│     Your session has been cancelled. No charge was made. │
│     [Top Up Wallet]  [Retry]  [Dismiss]                  │
└──────────────────────────────────────────────────────────┘
```


### 3.8 Charge — Session Summary (W-07)

```
┌──────────────────────────────────────────────────────────┐
│  ✓  Charge Complete                                      │
│  Westgate Mall · Jun 1, 2025 · 08:05 – 08:35            │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Battery       30%  →  80%                       │    │
│  │  kWh consumed  3.2 kWh                           │    │
│  │  Duration      30 min                            │    │
│  │  Distance est. 91 km range added                 │    │
│  ├─────────────────────────────────────────────────┤    │
│  │  Energy cost   KSh 57.60                         │    │
│  │  Time cost     KSh 0.00                          │    │
│  │  Session fee   KSh 0.00                          │    │
│  │  Idle fee      KSh 0.00                          │    │
│  │  ─────────────────────────────────────────────  │    │
│  │  Total         KSh 57.60  ✓ Charged from wallet  │    │
│  │  Wallet after  KSh 397.15                        │    │
│  ├─────────────────────────────────────────────────┤    │
│  │  CO₂ saved     0.31 kg  ≈ planting 0.02 trees    │    │
│  └─────────────────────────────────────────────────┘    │
│                                                          │
│  [🗺 Find Another Charger]    [🏠 Back to Home]          │
└──────────────────────────────────────────────────────────┘
```

- Receipt-style card. All three pricing components shown (EPRA Guideline 8).
- CO₂ savings with tree equivalency for emotional resonance.

---

### 3.9 Account (W-08 to W-15)

**Layout:** Two-column on desktop (sidebar nav + content). Single column on mobile.

```
┌───────────────────────────────────────────────────────────┐
│  Account                                                  │
│  ┌────────────────┐  ┌───────────────────────────────┐   │
│  │  Profile       │  │  [Content area]               │   │
│  │  Bikes         │  │                               │   │
│  │  Ride History  │  │                               │   │
│  │  Payments      │  │                               │   │
│  │  Notifications │  │                               │   │
│  │  Data Export   │  │                               │   │
│  │  Report Fault  │  │                               │   │
│  │  Help          │  │                               │   │
│  │  ─────────     │  │                               │   │
│  │  Sign Out      │  │                               │   │
│  └────────────────┘  └───────────────────────────────┘   │
└───────────────────────────────────────────────────────────┘
```

**Profile (W-08):** Name, email, phone (masked by default, reveal on tap). "Edit Profile" inline form. Locale selector: English / Swahili.

**Bike Registration (W-09):** List of bikes with registration number, model, battery capacity, primary flag. "Add Bike" modal (registration number required, model and capacity optional). "Remove" with confirmation.

**Ride History (W-10):** Paginated list (20/page). Filter by date range and status. Each row: charger name, date, duration, kWh, cost, status badge. Click → session receipt modal.

**Payment Methods (W-11):** Wallet balance card with state banner (see §9). "Top Up Wallet" button. Saved method list (card last-4, M-Pesa number). "Remove" with confirmation.

**Notifications (W-12):** Toggle per type (Charge complete, Target %, Idle fee, Low battery, Payment, Promotions) and per channel (push / SMS / email).

**Data Export (W-13):** "Download My Data" button → async preparation message → "Download ready" banner with 24-hour expiry link on completion.

**Fault Report (W-14):** Form with charger ID (pre-filled from map if available), fault description, optional photo. Confirmation on submit. Required by EPRA Guideline 12.

**Help (W-15):** FAQ accordion. Contact support link. EPRA complaint escalation note.


### 3.10 Auth Screens (W-16 to W-19)

All auth screens are full-page centered forms, max-width 480px on desktop.

**Sign In (W-16):**
```
┌────────────────────────────────────────────┐
│  [Logo]  Sign in to E-Bikes               │
│                                            │
│  Email address                             │
│  [                                       ] │
│  Password                                  │
│  [                            👁 show   ] │
│  [Forgot password?]                        │
│  [           Sign In           ]           │
│  Don't have an account?  [Create one →]   │
└────────────────────────────────────────────┘
```
- After sign-in, the user is returned to their intended destination (deep-link preserved).
- Error messages are inline — never in a toast.

**Register (W-17):** Fields: First name, Last name, Email, Phone (+254 prefix selector), Password, Confirm Password. Bike registration number (optional). Password rules shown inline.

**MFA / TOTP (W-18):** 6-digit code input. Auto-submits on 6th digit. Resend option with 30-second cooldown.

**Forgot Password (W-19):** Email field → confirmation message: "Check your email for a reset link."

---

## 4. Angular Web App — Admin/Staff Screens

All admin routes live under `/admin/**`. The route guard checks role claims from the JWT before activating any admin route. Unauthorised access redirects to `/` with an "Access denied" message.

### 4.1 Admin Layout

```
┌──────────────────────────────────────────────────────────────┐
│  TopBar: [E-Bikes Admin]  Role: Financial Support  [Sign Out] │
├─────────────────────┬────────────────────────────────────────┤
│  Sidebar Nav        │                                        │
│  ─────────────────  │   <router-outlet>                      │
│  Charger Mgmt       │   (admin page content)                 │
│  Session Review     │                                        │
│  User Mgmt          │                                        │
│  Payments           │                                        │
│  Refunds            │                                        │
│  Hardware Diag.     │                                        │
│  Notes & Flags      │                                        │
│  Audit Log          │                                        │
│  ─────────────────  │                                        │
│  Role Mgmt ★        │   ★ = super_admin only                 │
│  System Config ★    │                                        │
└─────────────────────┴────────────────────────────────────────┘
```

- Nav items not accessible to the current role are **hidden**, not disabled.
- Role badge in the top bar confirms staff identity.
- `aria-current="page"` on the active nav item.


### 4.2 Charger Management (W-20)

**Roles:** admin, super_admin

**List view:**
```
┌────────────────────────────────────────────────────────────────┐
│  Charger Management                          [+ Add Charger]   │
│  [Search by ID, name, location...]  [Filter: Status ▾]         │
│                                                                │
│  ID          Location          Status      Outlets  Actions   │
│  EVK-0042    Westgate Mall     🟢 Available  2       [Edit][↓] │
│  EVK-0038    Garden City       🟡 Occupied   1       [Edit][↓] │
│  EVK-0021    Sarit Centre      🔴 Faulted    2       [Edit][↓] │
│  EVK-0010    Two Rivers Mall   ⬜ Offline    1       [Edit][↓] │
└────────────────────────────────────────────────────────────────┘
```
- [↓] = Decommission — requires confirmation dialog with charger ID re-entry.
- Pagination: 50 per page.

**Add / Edit Charger form (modal or slide-in panel):**
- Fields: Location name, GPS coordinates, model, power (kW), connector type, outlet count, pricing (per kWh / per min / session fee / idle fee), idle grace period, access information, operator name, network provider.
- EPRA note: all pricing fields are mandatory. Tariffs must be EPRA-approved and gazetted.
- "Publish to Google Maps" toggle with listing status badge: UNPUBLISHED / PENDING / LIVE / REJECTED.

---

### 4.3 Session Review (W-21)

**Roles:** all staff

```
┌───────────────────────────────────────────────────────────────────┐
│  Session Review                                                   │
│  [Search: Session ID / User / Charger]  [Date range ▾]  [Status ▾]│
│                                                                   │
│  Session ID    User         Charger       Start        Cost Status│
│  a1b2-...      john@e.com   Westgate-01   Jun 1 08:05  57.60 ✓   │
│  c3d4-...      jane@e.com   Garden-01     May 30 14:12 32.40 ✓   │
│  e5f6-...      mike@e.com   Sarit-02      May 29 11:00  0.00 ✗   │
│                                                        [<] 1 [>]  │
└───────────────────────────────────────────────────────────────────┘
```

**Session Detail panel (click any row):**
- Full session info: charger, outlet, times, kWh, cost breakdown, status, payment status, idle fee, fault reason.
- "View User" and "View Charger" cross-links.
- financial_support: "Issue Refund" button.
- All staff: "Add Note / Flag" action.

---

### 4.4 User Account Management (W-22)

**Roles:** admin, super_admin (read-write); financial_support, technical_support (read-only)

**User detail view:**
- Profile fields — read-only for support roles.
- Registered bikes list.
- Session history (same table as W-21 filtered by user).
- Wallet summary: balance, holds, credit limit, credit used, lifecycle stage (HEALTHY / USING_CREDIT / PAST_DUE / SUSPENDED).
- admin/super_admin actions: "Suspend Account", "Delete Account", "Adjust Credit Limit".
- Notes & flags section.
- Suspend → confirmation dialog + audit log entry written automatically.


### 4.5 Payment Records & Refund Workflow (W-23, W-24)

**Roles:** admin, super_admin, financial_support

**Payment Records list (W-23):**
- Columns: Transaction ID, User, Session ID, Amount (KES), Method, Status, Date.
- Filters: Date range, Status (Pending / Completed / Failed / Refunded), Method (M-Pesa / Card).

**Refund workflow (W-24):**
```
┌────────────────────────────────────────────────────────────┐
│  Issue Refund — Session a1b2-...                           │
│                                                            │
│  Session: Jun 1, 2025 · Westgate Mall · KSh 57.60         │
│  User: john@example.com                                    │
│  Current status: COMPLETED / PAID                          │
│                                                            │
│  Refund Type:  ● Full refund (KSh 57.60)                  │
│                ○ Partial refund:  [KSh ____]               │
│                                                            │
│  Reason (required):                                        │
│  [                                                       ] │
│                                                            │
│  [Cancel]                 [Issue Refund]                   │
└────────────────────────────────────────────────────────────┘
```
- Confirmation shows a refund reference and confirmation note.
- Refunds credit the driver's wallet (not reversed to M-Pesa/card).
- Audit log entry written automatically. Driver receives a push notification.

---

### 4.6 Hardware Diagnostics (W-25)

**Roles:** admin, super_admin, technical_support

```
┌──────────────────────────────────────────────────────────────────┐
│  Hardware Diagnostics                                            │
│  [Search: Charger ID / Location]   [Filter: Status ▾]            │
│                                                                  │
│  Selected: EVK-0042 — Westgate Mall                              │
│  ┌─────────────────────────────────────────────────────────── ┐  │
│  │  OCPP Status:    🟢 Available                             │   │
│  │  Last heartbeat: Jun 1, 08:35:12 UTC (12 sec ago)          │  │
│  │  Firmware:       2.1.4                                     │ │
│  │  Outlet 1: Finishing | Outlet 2: Available                 │ │
│  ├────────────────────────────────────────────────────────────┤ │
│  │  Last MeterValues (Outlet 1):                              │ │
│  │  Energy: 3.2 kWh · Power: 0.0 kW · SOC: 80% · V: 48V     │ │
│  │  Timestamp: Jun 1, 08:34:55 UTC                            │ │
│  ├────────────────────────────────────────────────────────────┤ │
│  │  Active Session: a1b2-... (john@e.com)  [View Session]     │ │
│  ├────────────────────────────────────────────────────────────┤ │
│  │  Fault Log (immutable)                                     │ │
│  │  May 29, 11:23 — Faulted (over-temperature)  Resolved      │ │
│  │  Apr 15, 07:14 — OCPP connectivity loss      Resolved      │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  Actions (admin / super_admin only):                             │
│  [Trigger Status Notification]  [Trigger MeterValues]            │
│  [Send Remote Stop]  [Change Configuration ⚠ MFA required]      │
└──────────────────────────────────────────────────────────────────┘
```

- technical_support: can view and add notes/flags but OCPP command buttons are hidden.
- "Change Configuration" requires MFA re-authentication (super_admin only).

---

### 4.7 Notes & Flags (W-26)

Available as a contextual "Add Note" action on every session, user, and transaction detail view.

```
┌──────────────────────────────────────────────────────┐
│  Notes & Flags — Session a1b2-...                    │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │  Jun 1, 09:00 · financial_support (sarah@e.co) │  │
│  │  FLAG: Driver disputed session cost.            │  │
│  │  Refund issued KSh 20. See payment p9q8-...    │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  Add Note                                            │
│  [                                                 ] │
│  Flag this record: [ ]                               │
│  [Save Note]                                         │
└──────────────────────────────────────────────────────┘
```

---

### 4.8 Audit Log (W-27)

Read-only. No staff can delete or modify entries.

```
┌──────────────────────────────────────────────────────────────────┐
│  Audit Log                     (Immutable — read only)           │
│  [Filter: Actor / Action / Target / Date range]                  │
│                                                                  │
│  Timestamp          Actor            Action              Target  │
│  Jun 1 09:00 UTC   sarah (fin_sup)  manual_refund_issued  a1b2  │
│  Jun 1 08:05 UTC   system           session_started        a1b2  │
│  May 30 15:30 UTC  admin@e.co       charger_edited        EVK-42 │
│                                                                  │
│  [Click row → before/after state snapshot, actor IP, reason]     │
└──────────────────────────────────────────────────────────────────┘
```


### 4.9 Role Management (W-28)

**Roles:** super_admin only

```
┌──────────────────────────────────────────────────────────────────┐
│  Role Management                                                 │
│  [Search user by email or name]                                  │
│                                                                  │
│  User              Current Role       Actions                    │
│  admin@e.co        admin             [Edit Role] [Revoke]        │
│  sarah@e.co        financial_support [Edit Role] [Revoke]        │
│  techops@e.co      technical_support [Edit Role] [Revoke]        │
│                                                                  │
│  [+ Assign Role to User]                                        │
└──────────────────────────────────────────────────────────────────┘
```
- Assign role modal: email lookup + role dropdown (admin / financial_support / technical_support).
- `super_admin` cannot be assigned from this UI — only at deployment to prevent privilege escalation.
- Every assign/revoke writes to the audit log automatically.

---

### 4.10 System Configuration (W-29)

**Roles:** super_admin only. Confirmation dialog + MFA required before saving.

| Setting | Description |
|---------|-------------|
| CO₂ emission factor | kg CO₂/kWh (Kenya grid) |
| Charger efficiency | Ratio 0–1 |
| E-bike efficiency | kWh/km |
| Petrol emission factor | kg CO₂/L |
| Default credit tier | KSh amount |
| OCPP heartbeat interval | Seconds |
| Idle grace period default | Minutes |
| Rate limiting threshold | Requests per minute |

Each field shows current value, description, and last modified (actor + timestamp).

---

## 5. Flutter Mobile App — Auth Flow

Auth screens are a separate route stack shown when no valid token exists in Flutter Secure Storage.

### 5.1 Welcome / Onboarding (M-01)

First launch only (flag in `shared_preferences`). 3 slides with skip option.

```
┌─────────────────────────────┐
│        [Illustration]       │
│    Find charging stations   │
│    near you in seconds.     │
│     ●  ○  ○  (3 slides)     │
│   [Skip]         [Next →]   │
└─────────────────────────────┘
```
- Slides: (1) Find chargers on map, (2) Charge with one tap, (3) Track your green impact.
- Final slide "Get Started" and "Skip" both lead to Sign In.

### 5.2 Sign In (M-02)

```
┌─────────────────────────────┐
│  [←]     [Logo]  E-Bikes    │
│                             │
│  Email                      │
│  ┌─────────────────────┐    │
│  │  you@example.com    │    │
│  └─────────────────────┘    │
│  Password                   │
│  ┌─────────────────────┐    │
│  │  ••••••••    👁     │    │
│  └─────────────────────┘    │
│  [Forgot password?]         │
│  ┌─────────────────────┐    │
│  │      Sign In        │    │
│  └─────────────────────┘    │
│  Don't have an account?     │
│  [Create Account]           │
└─────────────────────────────┘
```
- OAuth 2.0 PKCE flow via `flutter_appauth`. Opens an in-app browser tab, receives callback via custom URL scheme `com.evoke.ebikes://callback`.
- Tokens stored in `flutter_secure_storage` (Keystore on Android, Keychain on iOS).
- After login the deep-link destination is restored from the OAuth `state` parameter.

### 5.3 Register (M-03)

Fields: First name, Last name, Email, Phone (+254 picker), Password, Confirm Password. Bike registration number (optional — "Add later from Account").

### 5.4 MFA / TOTP (M-04)

Six auto-focus digit boxes. Auto-submits on last digit. "Resend code" with 30-second cooldown.
`Semantics` label: "Enter the 6-digit code from your authenticator app."

### 5.5 Forgot Password (M-05)

Email field → confirmation message. "Back to Sign In" link.

---


## 6. Flutter Mobile App — Main Navigation

### 6.1 Bottom Tab Bar

```
┌─────────────────────────────────────────────────────┐
│                 [Screen Content]                    │
├─────────────────────────────────────────────────────┤
│  🏠 Home   🗺 Map   🔋 Battery   ⚡ Charge   👤 Acct │
└─────────────────────────────────────────────────────┘
```

- Active tab: filled icon + `--color-primary-500` label.
- Inactive tab: outlined icon + `--color-neutral-500` label.
- Tab labels always visible — no icon-only bar.
- `Semantics` on each tab: `"Home tab, 1 of 5"` etc.
- During an active session the Charge tab shows a pulsing green dot.

---

### 6.2 Home Tab (M-06)

```
┌─────────────────────────────┐
│  Good morning, John 👋       │
│  KSh 454.75  (wallet badge) │
│  ┌──────────┐ ┌──────────┐  │
│  │ CO₂ Saved│ │CO₂ Emitted│ │
│  │ 6.11 kg🌱 │ │ 0.49 kg  │ │
│  └──────────┘ └──────────┘  │
│  ┌─────────────────────┐    │
│  │ Distance  1,240 km  │    │
│  │ Sessions  37        │    │
│  │ kWh       52.3      │    │
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │  ▶ Start a Charge   │    │
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │  🗺 View Map         │    │
│  └─────────────────────┘    │
│  Recent Activity            │
│  ● Westgate  Jun 1  57.60   │
│  ● Garden Ci May 30  32.40  │
│  [View all history →]       │
└─────────────────────────────┘
```

- Pull-to-refresh reloads all data.
- WalletBadge tap → Account → Wallet screen.
- StatCards in a `Row` with equal flex.
- QuickActionButtons: full-width, 56dp height, primary filled.
- ActivityFeed: `ListView`, max 5 items, "View all" → M-23.

**Guest state:** Illustration + "Sign in to see your stats" + Sign In / Create Account buttons. Map shortcut still visible.

---

### 6.3 Map Tab (M-07) & Charger Detail Sheet (M-08)

```
┌─────────────────────────────┐
│  ┌─────────────────────┐    │
│  │ [🔍 Search place...] │    │
│  └─────────────────────┘    │
│  [Filters ▾]                │
│  ┌─────────────────────────┐│
│  │   ← Google Maps Base →  ││
│  │   🟢●  🟡●  🔴●          ││
│  │   [📍 My Location]      ││
│  └─────────────────────────┘│
└─────────────────────────────┘
```

**Filter Bottom Sheet (M-09):**
```
┌─────────────────────────────┐
│  ─── (drag handle)  Filters │
│  Speed         [Fast] [All] │
│  Availability  [Now ] [All] │
│  Connector     Type 6 ▾     │
│  Distance      ●────── 5km  │
│  Price max     ●──── KSh 30 │
│  Outlets       [1] [2] [Both│
│  [Clear All]  [Apply Filters]│
└─────────────────────────────┘
```

**Charger Detail Bottom Sheet (M-08):** ~65% screen height.
```
┌─────────────────────────────┐
│  ─── (drag handle)          │
│  Evoke Fast Charge Station  │
│  Westgate Mall · 0.3 km    │
│  ●  Available  |  2 outlets │
├─────────────────────────────┤
│  Power: 6.6kW  Conn: Type 6 │
│  Input:  AC 220V, 32A       │
│  Output: 48–140V DC, 80A    │
│  Eff: ≥95%  |  PF: ≥0.99   │
│  IP54  |  Auth: RFID/App    │
│  Operator: Evoke Networks   │
│  Access: 24/7               │
├─────────────────────────────┤
│  Pricing                    │
│  KSh 18/kWh  KSh 0.50/min  │
│  KSh 0 session fee          │
├─────────────────────────────┤
│  30%→80%: ~30 min           │
├─────────────────────────────┤
│  ┌─────────────────────┐    │
│  │   Start Charge →    │    │
│  └─────────────────────┘    │
└─────────────────────────────┘
```

- "Plug In to Start" replaces the old "Start Charge" button → M-14 (Socket Detail shows plug-in instruction).
- Guest: → Auth flow with deep-link back to this charger.
- Faulted/Offline: Plug-in instruction disabled, greyed, info icon with tooltip.
- Status communicated by both text and colour (WCAG 1.4.1).


### 6.4 Battery Tab (M-10)

```
┌─────────────────────────────┐
│  Battery  [KCA 123A  ▾]     │
│                             │
│       ╔══════════╗          │
│       ║  73%  🔋 ║          │
│       ╚══════════╝          │
│    (animated circular ring) │
│                             │
│  Health:  ██████░░  82%     │
│           ⬡ Good            │
│  Last updated: Jun 1, 08:35 │
│                             │
│  ─── Charge History ───     │
│  [Sparkline — SOC / 30 sessions]│
│                             │
│  Jun 1   30%→80%  3.2 kWh   │
│  May 30  45%→100% 1.8 kWh   │
└─────────────────────────────┘
```

- Circular SOC: animated `CustomPainter`. Green >50%, Amber 20–50%, Red <20%.
- HealthBadge: hexagonal badge with label. `Semantics(label: "Battery health: Good, 82%")`.
- Sparkline: tapping a data point navigates to session detail.

**Guest state:** Empty ring at 0%. "Sign in to see your battery status."

---

### 6.5 Charge Tab — Entry (M-11)

```
┌─────────────────────────────┐
│  Start a Charge             │
│  ┌─────────────────────┐    │
│  │   🗺 Select on Map   │    │
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │  📷 Scan QR Code     │    │
│  └─────────────────────┘    │
│  ┌─────────────────────┐    │
│  │  🔢 Enter Charger ID │    │
│  └─────────────────────┘    │
│  Wallet: KSh 454.75  [Top Up]│
└─────────────────────────────┘
```
- Guest tapping any button → auth flow.
- "Select on Map" → Map Tab in selection mode.
- "Scan QR Code" → M-12.
- "Enter Charger ID" → M-13.

### 6.6 Charge — QR Scan Overlay (M-12)

```
┌─────────────────────────────┐
│  [×] Cancel                 │
│  ┌─────────────────────┐    │
│  │   camera viewfinder  │    │
│  │   ┌───────────┐     │    │
│  │   │  scan box │     │    │
│  │   └───────────┘     │    │
│  └─────────────────────┘    │
│  Align the QR code with     │
│  the box above.             │
│  Can't scan?                │
│  [Enter Charger ID manually] │
└─────────────────────────────┘
```
- Uses `mobile_scanner` package.
- "Can't scan?" → M-13. Accessibility fallback per WCAG 1.3.3.
- iOS camera usage declared in `PrivacyInfo.xcprivacy`.

### 6.7 Charge — Manual ID Entry (M-13)

```
┌─────────────────────────────┐
│  ── (drag handle)           │
│  Enter Charger ID           │
│  ┌─────────────────────┐    │
│  │  EVK-0042           │    │
│  └─────────────────────┘    │
│  ID is printed on the unit. │
│  [Look Up Charger]          │
└─────────────────────────────┘
```
- Error if not found: "Charger not found. Check the ID and try again."
- Keyboard type: alphanumeric with hyphens.


### 6.8 Charge — Socket Detail Screen (M-14)

```
┌─────────────────────────────┐
│  [← Back]                   │
│  Evoke Fast Charge Station  │
│  Westgate Mall · 0.3 km    │
│  ●  Available  |  2 outlets │
│  ─────────────────────────  │
│  Power: 6.6kW  Type 6 DC    │
│  AC 220V±15%, 32A           │
│  DC 48–140V, 80A max        │
│  Eff ≥95%  PF ≥0.99  IP54   │
│  Auth: RFID / App           │
│  Safety: OV/UV/OL/OT        │
│  ─────────────────────────  │
│  KSh 18/kWh · KSh 0.50/min  │
│  KSh 0 session fee          │
│  ─────────────────────────  │
│  Charge Target              │
│  [──●──────────] 80%        │
│  Cost estimate: ~KSh 32–45  │
│  (live data from your bike  │
│   once you plug in)         │
│  ─────────────────────────  │
│  Wallet: KSh 454.75  ✓      │
│  ─────────────────────────  │
│  ┌─────────────────────┐    │
│  │  ⚡ Plug in to start │    │
│  │     No tap needed   │    │
│  └─────────────────────┘    │
│  Idle fee: KSh 0.50/min     │
│  after 10 min grace period  │
└─────────────────────────────┘
```

- **No "Start Charge" button.** The session starts automatically the moment the driver inserts the Type 6 DC connector. The CAN handshake triggers the OCPP `Preparing` event, which the backend uses to check the wallet and create the hold.
- Slider `Semantics`: `"Charge target slider, 80 percent, adjust between 50 and 100."`.
- Insufficient wallet detected on plug-in → `RemoteStopTransaction` sent, app shows "Top up at least KSh X" message + "Top Up Wallet" CTA → M-25.
- Faulted/Offline charger → plug-in instruction replaced with status message and red badge. Driver cannot charge.

### 6.9 Charge — Active Session Screen (M-17)

```
┌─────────────────────────────┐
│  ⚡ Charging in Progress     │
│  Westgate Mall · Outlet 1   │
│  Started on plug-in         │
│      ┌────────────┐         │
│      │    73%     │         │
│      │ (animated) │         │
│      └────────────┘         │
│  kWh:  2.10    Power: 6.5kW │
│  Cost: KSh 37.80  Time: 23m │
│  Est. remaining: ≈ 8 min    │
│  Held: KSh 60.00            │
│  (you'll only pay actual use)│
│  ┌─────────────────────┐    │
│  │    ⏹ Stop Charging  │    │
│  └─────────────────────┘    │
│  ⚠ Idle fee starts 10 min   │
│    after session ends.      │
└─────────────────────────────┘
```
All values update live. No polling. Stop button initiates session end.

**Idle Warning Banner (M-18):** Shown when session ends and bike stays plugged in.
```
┌─────────────────────────────┐
│  ⚠  Charge complete.        │
│  Idle fee starts in 8:42    │
│  Unplug now.       [Dismiss]│
└─────────────────────────────┘
```
Amber background. `Semantics(liveRegion: true)` announces immediately.

### 6.10 Charge — Session Summary (M-19)

```
┌─────────────────────────────┐
│  ✓ Charge Complete!         │
│  Westgate Mall              │
│  Jun 1, 08:05 – 08:35       │
│  ─────────────────────────  │
│  30% → 80%     3.2 kWh      │
│  30 min        91km range   │
│  ─────────────────────────  │
│  Energy cost   KSh 57.60    │
│  Time cost     KSh 0.00     │
│  Session fee   KSh 0.00     │
│  Idle fee      KSh 0.00     │
│  Total         KSh 57.60    │
│  Wallet after  KSh 397.15   │
│  ─────────────────────────  │
│  🌱 CO₂ saved: 0.31 kg      │
│     ≈ planting 0.02 trees   │
│  ─────────────────────────  │
│  [🗺 Find Another Charger]  │
│  [🏠 Back to Home]          │
└─────────────────────────────┘
```


### 6.11 Account Tab (M-20)

```
┌─────────────────────────────┐
│  Account                    │
│  ┌─────────────────────┐    │
│  │  [Avatar]           │    │
│  │  John Kamau         │    │
│  │  john@example.com   │    │
│  │  [Edit Profile]     │    │
│  └─────────────────────┘    │
│  ── Wallet ─────────────    │
│  KSh 454.75  ✓ Healthy      │
│  [Top Up Wallet]            │
│  ── My Bikes ────────────   │
│  KCA 123A  (primary)  [→]   │
│  [+ Add Bike]               │
│  ── Activity ────────────   │
│  [Ride History]         [→] │
│  [Fault Report]         [→] │
│  [Download My Data]     [→] │
│  ── Settings ────────────   │
│  [Notification Settings][→] │
│  [Language: English    ][→] │
│  [Help & Support]       [→] │
│  [Sign Out]                 │
└─────────────────────────────┘
```

- Wallet section colour reflects current state. Taps → M-24.
- Sign Out → `AlertDialog` confirmation → clears secure storage → auth flow.
- Guest: "Sign In" and "Create Account" large buttons. All data sections hidden.

---

### 6.12 Wallet Screen (M-24)

```
┌─────────────────────────────┐
│  [← Back]  Wallet           │
│  ┌─────────────────────┐    │
│  │  Available Balance  │    │
│  │  KSh 454.75  ✓ Healthy  │    │
│  ├─────────────────────┤    │
│  │  Held:   KSh 0.00   │    │
│  │  Credit: KSh 0 / 0  │    │
│  └─────────────────────┘    │
│  [   Top Up Wallet   ]      │
│                             │
│  Transaction History        │
│  Jun 1  TOP_UP    +KSh 500  │
│  Jun 1  SESSION   -KSh 57.60│
│  May 30 SESSION   -KSh 32.40│
│  [Load more...]             │
└─────────────────────────────┘
```
State banners (see §9) appear below the balance card when state is not Healthy.

---

### 6.13 Top-Up Flow (M-25, M-26)

**Step 1 — Amount & method:**
```
┌─────────────────────────────┐
│  [← Back]  Top Up Wallet    │
│  ┌─────────────────────┐    │
│  │  KSh 500            │    │
│  └─────────────────────┘    │
│  [100] [250] [500] [1000]   │
│  [Custom amount]            │
│  ● M-Pesa (07XX XXX XXX)   │
│  ○ Visa ····4321            │
│  ○ Airtel Money             │
│  [+ Add new method]         │
│  [Top Up KSh 500]           │
└─────────────────────────────┘
```
- M-Pesa minimum KSh 50. Visa minimum KSh 100.

**Step 2 — STK Push Wait (M-26):**
```
┌─────────────────────────────┐
│  Waiting for payment...     │
│  [animated progress ring]   │
│  A request of KSh 500 has   │
│  been sent to your phone.   │
│  Enter your M-Pesa PIN.     │
│  Expires in: 0:45           │
│  [Cancel]                   │
└─────────────────────────────┘
```
- Interaction blocked except Cancel.
- On payment confirmed → "KSh 500 added. Balance: KSh 954.75."
- On failure or timeout → error screen: reason + Retry / Switch method / Cancel.

**Card payment:** Paystack Flutter SDK handles card tokenisation on-device. Standard card form: number, expiry, CVV.

---

### 6.14 Push Notification Deep Links

When the user taps an FCM notification, the app routes based on `data.event_type`:

| Notification | Deep Link Target | Screen |
|-------------|-----------------|--------|
| Charge complete | Charge summary | M-19 |
| Target % reached | Charge summary | M-19 |
| Idle fee warning | Active session + idle banner | M-17 |
| Low battery | Battery tab | M-10 |
| Top-up confirmed | Wallet screen | M-24 |
| Top-up failed | Top-Up flow (prefilled) | M-25 |
| Session payment confirmed | Active session | M-17 |
| Session payment failed | Charge entry with error | M-11 |
| Session interrupted / refund | Charge summary | M-19 |
| Data export ready | Data Export with download link | M-28 |
| Promotional | Home tab | M-06 |

- **App terminated:** `getInitialMessage()` checked on launch.
- **App in background:** `onMessageOpenedApp` handles routing.
- **App in foreground:** in-app banner shown instead of system notification; tapping routes to the same destination.

---


## 7. Real-Time UI Behaviour (SignalR)

A SignalR WebSocket connection is maintained during an active charging session.

### 7.1 Active Session — Live Updates

The following fields on M-17 (Flutter) and W-06 (Angular) update in real-time:

| Field | UI Element | Behaviour |
|-------|-----------|-----------|
| `soc_pct` | SOC ring / progress bar | Smooth animated increment every 30–60s |
| `kwh_consumed` | kWh value | Replaces previous; no animation |
| `cost_cents` | Running cost | Replaces previous; brief amber flash |
| `power_kw` | Power output | Replaces; no animation |
| `estimated_minutes_remaining` | Est. time to target | Replaces; server-recalculated |

- **Angular:** `aria-live="polite"` on all updating values.
- **Flutter:** `AnimatedSwitcher` for SOC ring and cost. `Semantics(liveRegion: true)` on the running cost widget.

### 7.2 Session Status Transitions

| Event | Transition | UI Action |
|-------|-----------|-----------|
| Status → `CHARGING` | PENDING → CHARGING | Spinner hides, live metrics appear |
| `SessionCompleted` | CHARGING → COMPLETED | Auto-navigate to summary |
| `IdleWarning` | Session done, bike plugged | Idle banner appears |
| Charger status → `FAULTED` during session | ACTIVE → INTERRUPTED | Red alert → navigate to summary |
| `PaymentFailed` | PENDING → FAILED | Red modal, session cancelled |

### 7.3 Map — Live Status Updates

When a `ChargerStatusChanged` event arrives while the map is open:
- **Flutter:** Marker `BitmapDescriptor` colour rebuilt for the affected charger.
- **Angular:** Marker icon property updated; list row below map also updated.
- `aria-live="polite"` update in the list: e.g. "Westgate Mall, Outlet 1 is now Occupied."

### 7.4 Payment Event Feedback

**Payment confirmed:**
- Dismiss STK wait overlay.
- Top-up: show success screen with new balance.
- Session payment: navigate to active session screen.

**Payment failed:**
- Dismiss STK wait overlay.
- Show full-screen error with reason from event payload.
- Options: Retry / Switch method / Cancel.

### 7.5 Connection Lifecycle

- Opens after session start.
- Closes gracefully on `SessionCompleted`.
- Drops: auto-reconnect with exponential backoff (1s → 2s → 4s → max 30s).
- While reconnecting: subtle "Reconnecting…" banner — non-blocking.
- After 5 failed attempts: "Live updates paused. Pull to refresh."

---

## 8. Guest State UI

### 8.1 Behaviour Summary

| Screen | Guest Experience |
|--------|----------------|
| Home | Empty stats, Sign In / Create Account CTAs, Map shortcut visible |
| Map | Full real charger data loads. "Start Charge" → sign-in prompt |
| Battery | Empty ring at 0%. "Sign in to monitor your battery." |
| Charge Entry | All 3 entry buttons visible; tap any → sign-in prompt, return after login |
| Socket Detail | Charger data visible. "Start Charge" → sign-in prompt |
| Account | "Sign In" and "Create Account" CTAs. All data sections hidden |

### 8.2 HTTP Interceptor Behaviour

- `GET` responses with 401: render the empty state with an inline sign-in prompt. Do **not** redirect.
- `POST/PUT/DELETE` responses with 401: redirect to sign-in (web) or show sign-in bottom sheet (mobile).
- After login: OAuth `state` parameter restores the original destination.

### 8.3 Empty State Pattern

All empty states share a consistent layout:

```
┌─────────────────────────────┐
│    [Illustration / Icon]    │
│    [Headline]               │
│    [Supporting text]        │
│    [Sign In]                │
│    [Create Account]         │
└─────────────────────────────┘
```

| Screen | Headline | Supporting Text |
|--------|---------|----------------|
| Home | "See your impact" | "Sign in to track CO₂ saved and ride stats." |
| Battery | "Monitor your battery" | "Sign in to see real-time SOC and health." |
| Charge | "Ready to charge?" | "Sign in to start a session and manage your wallet." |
| Account | "Your account" | "Sign in to manage your profile, bikes, and payment methods." |

---


## 9. Wallet UI

### 9.1 Balance Card States

Displayed on: Home badge, Account tab, Wallet screen, Socket Detail screen.

| State | Condition | Colour | Icon | Banner Text |
|-------|-----------|--------|------|------------|
| Healthy | Available > 0, no holds, no debt | Green | ✓ | — |
| Holds Active | Held amount > 0 during session | Blue | ⏳ | "KSh [hold] reserved for active session" |
| Low Balance | 0 < available < min session cost | Amber | ⚠ | "Your wallet is running low. Top up to keep charging." |
| Zero | Available = 0, credit available | Amber | ⚠ | "No wallet balance. You have KSh [credit] credit available." |
| In Debt | Ledger balance negative | Red | ✖ | "Balance: -KSh [X]. Top up to clear your debt." |
| Maxed Out | Available + credit < min cost | Red | ✖ | "Insufficient balance. Top up at least KSh [X] to charge." |
| Suspended | Credit = 0 and balance ≤ 0 | Red (muted) | 🔒 | "Account suspended. Contact support." |

> State is communicated using both colour AND text. Never colour alone (WCAG 1.4.1).

### 9.2 Wallet Banner Component

```
┌───────────────────────────────────────────────────────────┐
│  ⚠  Your wallet is running low.                           │
│     Top up to keep charging.             [Top Up →]       │
└───────────────────────────────────────────────────────────┘
```
- Height: 56dp / 56px. Background: state `--color-*-100` tint. Text: `--color-*-700`.
- Dismissible "×" for low-priority states. In Debt and Maxed Out **cannot** be dismissed.
- `role="alert"` on web; `Semantics(liveRegion: true)` on Flutter.

### 9.3 Top-Up Flow

**Method selection screen:**
```
┌──────────────────────────────────────────────────────────┐
│  Top Up Wallet                                           │
│  [KSh 100] [KSh 250] [KSh 500] [KSh 1000] [Custom]     │
│  ┌──────────────────────────────────────────────────┐   │
│  │  KSh 500                                         │   │
│  └──────────────────────────────────────────────────┘   │
│  ◉  M-Pesa    07XX XXX XXX                              │
│  ○  Visa/Mastercard  ····4321                            │
│  ○  Airtel Money     07XX XXX XXX                       │
│  ○  [+ Add new method]                                  │
│  [Top Up KSh 500]                                        │
└──────────────────────────────────────────────────────────┘
```

**STK Push Wait:**
```
┌──────────────────────────────────────────────────────────┐
│  Waiting for M-Pesa payment                              │
│  [animated progress ring]                                │
│  KSh 500 request sent to 07XX XXX XXX.                  │
│  Enter your M-Pesa PIN to confirm.                       │
│  Expires in: 0:45  [Cancel]                              │
└──────────────────────────────────────────────────────────┘
```

**Success:**
```
┌──────────────────────────────────────────────────────────┐
│  ✓ Payment Successful!                                   │
│  KSh 500 added. New balance: KSh 954.75                 │
│  [Continue]                                              │
└──────────────────────────────────────────────────────────┘
```

**Failure:**
```
┌──────────────────────────────────────────────────────────┐
│  ✖ Payment Failed                                        │
│  Reason: Insufficient M-Pesa balance.                    │
│  [Try Again]   [Switch Method]   [Cancel]                │
└──────────────────────────────────────────────────────────┘
```

### 9.4 Hold Display During a Session

Active session and socket detail screens show:

```
Wallet hold: KSh 60.00 reserved for this session
Available after session: KSh 394.75 (estimate)
```

Riders need to see this so they understand why their available balance appears lower than their ledger balance.

### 9.5 "Start Charge" Availability Check

```
Available Balance = ledger_balance – held_amount
Credit Available  = credit_limit – credit_used
Total Spend Power = Available Balance + Credit Available

If Total Spend Power >= Estimated Cost → "Start Charge" ENABLED (green)
Else → "Start Charge" DISABLED (grey)
      Inline: "Top up at least KSh [shortfall] to start charging."
      Secondary CTA: "Top Up Wallet"
```

The client performs this check using the wallet state already loaded. The server re-validates at session start.

---


## 10. Localisation Considerations

### 10.1 Supported Locales

| Code | Language | Script | Direction |
|------|----------|--------|-----------|
| `en` | English | Latin | LTR |
| `sw` | Swahili (Kiswahili) | Latin | LTR |

Both locales are LTR. All layout must use `start`/`end` semantics — never hardcoded `left`/`right` — to allow future RTL locale addition without rework.

- **Angular:** locale files in `assets/i18n/en.json` and `sw.json`.
- **Flutter:** `l10n/en.arb` and `sw.arb`, generated via `flutter gen-l10n`.

### 10.2 Language Toggle Location

| Platform | Location |
|----------|----------|
| Web — Desktop | Top-bar right side (`🌐 EN` dropdown) |
| Web — Mobile | Hamburger menu → bottom of list |
| Web — Footer | Always present |
| Flutter | Account tab → "Language" row → picker screen |

Language preference is persisted locally and synced to user preferences on the backend.

### 10.3 Translatable String Rules

All user-facing strings must be externalised. **Never** hardcode strings in component templates.

**Must translate:** Labels, button text, headings, placeholders, error messages, validation messages, notification copy, `aria-label` values, Flutter `Semantics` labels.

**Do not translate:** Charger IDs (technical identifiers), session/transaction UUIDs, timestamp ISO strings (format is translated; value is not).

### 10.4 Date & Time Formatting

| Locale | Date | Time | Example |
|--------|------|------|---------|
| `en` | `MMM d, yyyy` | `h:mm a` | Jun 1, 2025 · 8:35 AM |
| `sw` | `d MMM yyyy` | `HH:mm` | 1 Jun 2025 · 08:35 |

- **Angular:** `DatePipe` with locale parameter.
- **Flutter:** `DateFormat` from the `intl` package.

### 10.5 Currency Formatting

All API amounts are KES cents (integers). Always divide by 100 before display.

| Locale | Format | Example |
|--------|--------|---------|
| `en` | `KSh X,XXX.XX` | KSh 1,234.56 |
| `sw` | `KSh X,XXX.XX` | KSh 1,234.56 |

- **Angular:** custom currency pipe handling cents.
- **Flutter:** `NumberFormat.currency(symbol: 'KSh ', decimalDigits: 2)`.

### 10.6 Swahili Text Expansion

Swahili strings are typically 15–30% longer than English. Components must handle this gracefully:

- Buttons: text wraps or truncates with ellipsis — never fixed-width clipping.
- Stat cards: `FittedBox` (Flutter) / `font-size: clamp()` (Angular) for values.
- Tab labels abbreviated if needed:

| English | Swahili |
|---------|---------|
| Home | Nyumbani |
| Map | Ramani |
| Battery | Betri |
| Charge | Chaji |
| Account | Akaunti |

### 10.7 Accessibility Labels in Both Locales

All `aria-label` and Flutter `Semantics` labels must be translated. Include `aria_label_*` and `semantic_label_*` keys in both locale files. Never derive them from untranslated English strings at runtime.

---

## Appendix A: Web vs Mobile Interaction Differences

| Feature | Angular Web | Flutter Mobile |
|---------|-------------|---------------|
| Map charger selection | Right-side panel (desktop) / bottom panel (mobile) | Bottom sheet (always) |
| Filter controls | Persistent top filter bar | "Filters" button → bottom sheet |
| Navigation | Top nav bar — no bottom tabs | Bottom tab bar |
| QR scan | Browser `getUserMedia` (`<video>`) | Native camera (`mobile_scanner`) |
| Auth token storage | HttpOnly cookie (refresh) + in-memory (access) | `flutter_secure_storage` (both) |
| Language toggle | Footer + account dropdown | Account tab row → picker screen |
| Active session view | Full-page route | Full-screen pushed route |
| STK push wait | Full-page blocking route | Full-screen overlay |
| Back navigation | Browser back / breadcrumb | `AppBar` back arrow / Android back button |
| Wallet top-up | Modal / sub-page under payments | Pushed screen |
| Notifications | In-app toast (Web Notifications API, opt-in) | FCM push (system) + in-app banner |
| Accessibility validation | `axe-core` in CI (automated) | TalkBack / VoiceOver + `Semantics` audit (manual) |

---

*End of E-Bikes Platform UI Design Document*
