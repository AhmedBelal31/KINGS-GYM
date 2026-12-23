<div align="center">

<img src="assets/kings_logo.png" alt="KINGS GYM Logo" width="110" />

# KINGS GYM

**Production Gym ERP & Trainer Workforce Management (WFM) Platform**

A real-world, cross-platform Flutter application built for active gym operations with two isolated role-based workspaces (**Gym Owner** and **Trainer**) — uniting membership & QR attendance workflows, POS/inventory control, financial analytics, automated trainer payroll, and defense-in-depth RBAC security inside a redesigned dark-gold UI.

<p>
  <img src="https://img.shields.io/badge/Source-Private%20Production%20%7C%20Showcase-141311?style=for-the-badge&logo=github&logoColor=FFD700" alt="Private Production Source Showcase" />
  <img src="https://img.shields.io/badge/Flutter-3.x%20%7C%20Material%203-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter 3.x" />
  <img src="https://img.shields.io/badge/Dart-%5E3.5.1-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-7B1FA2?style=for-the-badge" alt="BLoC / Cubit" />
  <img src="https://img.shields.io/badge/Backend-Firebase%20%2B%20Supabase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase and Supabase Storage" />
  <img src="https://img.shields.io/badge/Tests-41%20Passing-3DD68C?style=for-the-badge" alt="41 Unit Tests Passing" />
  <img src="https://img.shields.io/badge/L10n-Arabic%20RTL%20%26%20EN-FFD700?style=for-the-badge" alt="Arabic RTL and English" />
</p>

<p>
  <a href="#visual-ui-gallery">UI Gallery</a> •
  <a href="#overview--engineering-scale">Overview</a> •
  <a href="#dual-role-experience-owner-vs-trainer">Roles</a> •
  <a href="#complete-feature-breakdown">Features</a> •
  <a href="#engineering-case-study">Case Study</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#security--rbac">Security</a> •
  <a href="#testing">Testing</a> •
  <a href="#contact">Contact</a>
</p>

<br />

<img src="screenshots/banner_showcase.png" alt="KINGS GYM ERP Showcase — Financial Analytics, Owner Dashboard, and Digital QR Card Designer" width="100%" />

</div>

> **Note for Recruiters & Reviewers:** Because **KINGS GYM** is an active commercial product deployed for real gym operations, the production source code repository is kept private. This public repository serves as the official **visual showcase, system architecture overview, and engineering case study**. Architecture walk-throughs and code samples are available upon request during interviews.

---

## Overview & Engineering Scale

**KINGS GYM** started as a lightweight subscription tracker and was completely re-architected and redesigned into a full-scale **Gym ERP & Trainer Workforce Management (WFM)** platform. Every daily workflow — from scanning a member's QR pass at reception to closing a trainer's cash shift, calculating custom-cycle commissions, and generating Arabic/RTL PDF payslips — runs from a single Flutter codebase with strict **Owner / Trainer** isolation.

| Metric | Production Fact |
| :--- | :--- |
| **Feature Modularity** | `39` modular feature packages under `lib/features/` + shared `lib/core/` infrastructure |
| **Application Scope** | `94` dedicated screens/pages across `526` Dart files |
| **RBAC Granularity** | `2` roles (`owner`, `trainer`) · `52` atomic permissions (`AppPermission`) + per-user `permissionsOverride` |
| **Server-Side Security** | `351`-line explicit `firestore.rules` with zero catch-all owner wildcards |
| **Build Environments** | `2` isolated flavors (`development` & `production`) installable side-by-side |
| **Automated Testing** | `41` passing unit tests across `7` pure-domain test suites |
| **Localization & Design** | Arabic RTL-first (`ar` / `en` via `intl`) · Material 3 dark-gold custom Design System |

---

## Visual UI Gallery

Captured directly from the live redesigned application running on Android (RTL Arabic production interface).

### Owner Operations & Analytics

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/01_owner_dashboard.png" alt="Owner Executive Dashboard" width="240" /><br />
      <strong>Owner Executive Dashboard</strong><br />
      <sub>Revenue banner, gender-split KPIs &amp; trainer counts</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/02_quick_actions_radar.png" alt="Quick Actions and Subscription Expiry Radar" width="240" /><br />
      <strong>Quick Actions &amp; Expiry Radar</strong><br />
      <sub>RBAC-filtered actions &amp; Today/3d/7d/30d expiry alerts</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/03_inventory_revenue_trend.png" alt="Inventory Valuation and Revenue Trend Chart" width="240" /><br />
      <strong>Inventory &amp; Revenue Trend</strong><br />
      <sub>Stock alerts, retail valuation &amp; interactive trend curve</sub>
    </td>
  </tr>
</table>

### Financials, Workforce & Payroll

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/04_finance_analytics.png" alt="Financial Analytics and PDF Export" width="240" /><br />
      <strong>Financial Analytics</strong><br />
      <sub>Period filters, PDF export, revenue, expenses &amp; margin KPIs</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/05_trainers_wfm.png" alt="Trainers Workforce Management Hub" width="240" /><br />
      <strong>Trainers WFM Hub</strong><br />
      <sub>Department metrics, collection totals &amp; payroll entry</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/06_payroll_center.png" alt="Automated Payroll Center" width="240" /><br />
      <strong>Payroll Center</strong><br />
      <sub>Cycle progress, overdue alerts, advances &amp; batch generation</sub>
    </td>
  </tr>
</table>

### Digital QR Cards, Privacy & Configuration

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshots/07_qr_card_designer.png" alt="Digital QR Membership Card Designer" width="240" /><br />
      <strong>Digital QR Card Designer</strong><br />
      <sub>Live preview with 6 visual templates &amp; custom branding</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/08_settings_stealth_mode.png" alt="Settings and Stealth Trainer Mode" width="240" /><br />
      <strong>Settings &amp; Stealth Mode</strong><br />
      <sub>One-tap Owner-to-Trainer UI masking for front-desk use</sub>
    </td>
    <td align="center" width="33%">
      <img src="screenshots/09_app_settings.png" alt="App Settings Center" width="240" /><br />
      <strong>System Control Center</strong><br />
      <sub>Win celebration, WhatsApp templates, payments &amp; rebuild</sub>
    </td>
  </tr>
</table>

---

## Dual-Role Experience: Owner vs. Trainer

| Capability | Gym Owner (`HomeWithBottomNavBar`) | Trainer (`TrainerHome`) |
| :--- | :--- | :--- |
| **Navigation Shell** | `Home` · `Finance` · `Search` · `Settings` | `My Dashboard` · `Search` · `Notifications` · `My Account` |
| **Members & Subscriptions** | Full CRUD, categories & plans, subscription freezing, Debts Center, expiry queues, archiving, legacy migration | Read members, add & renew subscriptions, walk-in sessions, QR check-in (**no deletion**) |
| **Sales & Inventory** | Full stock CRUD, cost/retail valuation, low-stock alerts, movement ledger, full Sales History | Read-only stock, POS checkout with automatic commission attribution, **My Sales** view |
| **Financial Analytics** | Full P&amp;L, revenue/expense breakdowns, charts, smart insights, overheads, PDF reports | **Strictly blocked** across UI, routes &amp; Firestore Security Rules |
| **Workforce & Payroll** | Add/edit trainer wizards, account provisioning, shift cash-handover oversight, attendance console, full payroll/commissions/bonuses/advances/penalties/PDF payslips, tasks &amp; broadcasts | One-tap self check-in, own shift handover summary, read-only payslips/commissions/attendance, task status updates, announcements with read receipts |
| **Security Controls** | **Stealth Trainer Mode**, immutable Audit Log, Payment Methods &amp; Card Templates, Analytics Rebuild, Account Kill-Switch | Profile photo upload, Biometric Login, real-time forced sign-out when account is disabled |

---

## Complete Feature Breakdown

### Part A — Gym Owner Suite

1. **Executive Dashboard & Daily Operations** — Real-time cockpit backed by `AnalyticsCubit` and pre-aggregated daily stats; configurable **Daily Revenue Win Celebration** banner with confetti (`off` / `daily` / `always`); gender-split KPIs; Subscription Expiry Radar (`Today`, `3d`, `7d`, `30d`); grouped RBAC-filtered Quick Actions; dedicated **Daily Summary**.
2. **Member & Subscription Management** — Multi-category memberships and flexible plans; atomic sequential membership numbers via Firestore transactions (`metadata/counters`); duration-based and session-balance tracking; **Subscription Freezing**; **One-Session / Walk-in** logs; dedicated **Debts Center** for partial collections; expiry follow-up queues (**Today's Contacts**) with customizable WhatsApp templates and bulk actions; archiving and legacy migration utilities.
3. **QR Attendance & Digital Membership Cards** — **6 visual card templates** (`Premium`, `Minimal`, `Modern`, `Horizontal`, `Portrait Official`, `Portrait Vibrant`) with cloud-synced branding & visibility settings; high-resolution offscreen rendering with gallery save (`gal`), direct WhatsApp sharing, and PDF printing; fast camera QR scanner (`mobile_scanner`) with debouncing, daily scan limits, expiry handling, and **Attendance Analytics**.
4. **Trainer Workforce Management (WFM)** — Multi-step onboarding/edit wizards (profile photo, national ID, shift schedule & grace window); 5 employment lifecycle states (`active`, `suspended`, `vacation`, `resigned`, `terminated`); one-tap account provisioning with per-user `permissionsOverride`; **Shifts & Cash Handover Tracking** broken down by payment method (Cash, Visa, InstaPay, Wallets); **Attendance Console & Late Engine**; weighted `0–100` `PerformanceScorer` (Attendance 40%, Discipline 20%, Sales 25%, Renewals 15%), monthly achievement badges, Top Seller Leaderboard, task assignment, direct messaging, and **Announcements** with per-trainer read receipts.
5. **Payroll, Commissions & Compensation Engine** — 3 compensation models (`Fixed Monthly`, `Per-Session`, `Percentage / Revenue Share`) with versioned `comp_plan` history; custom salary due-day billing cycles (`CommissionService.getCycleRange`, e.g., 12th-to-12th) with automated deduplication across sales, renewals & walk-ins; **Payroll Center & Board** managing base pay, commissions, bonuses, independent advances, and soft-voidable non-deletable penalties (`voided=true`); pure-Dart `SalaryCalculator`, payment states (`paid`, `partiallyPaid`, `overdue`, `unpaid`), local due-date reminder scheduling, and **Arabic/RTL PDF Payslips**.
6. **POS & Inventory Control** — Product catalog tracking cost vs. retail margins, low-stock / out-of-stock alerts, movement ledger (`inventoryMovements`), instant POS checkout with atomic stock decrement, trainer sales attribution, commission recording, and filterable **Sales History**.
7. **Financial Analytics, Reporting & System Governance** — Unified `FinanceQueryService` single-source-of-truth powering Home, Finance, and Daily Summary; full revenue vs. overhead P&amp;L (rent, maintenance, utilities, stock purchases, trainer payroll breakdown, misc.); interactive `fl_chart` charts & smart insights; exportable **Financial & Activity PDF Reports**; cloud-synced payment methods; **Stealth Trainer Mode**; immutable Activity Log; Biometric Login; FCM HTTP v1 push notifications with quiet hours & auto-cleanup; manual Analytics Rebuild; and an app-wide **SaaS License & Maintenance Gate** (`active`, `suspended`, `expired`, `maintenance`).

### Part B — Trainer Workspace

- Isolated 4-tab floating navigation (`My Dashboard`, `Search`, `Notifications`, `My Account`) with zero access to gym financial totals.
- Live shift header with one-tap **Self Check-in** (`AttendanceMethod.self`), instant lateness calculation, and active task preview.
- **12-action operational grid**: Today's Shift Summary, Add Member, Renew Subscription, POS Sell Product, Walk-in Sessions, QR Scanner, QR Card Management, Announcements, My Tasks, My Payslips, My Sales & Commissions, and My Attendance.
- Profile photo upload (compressed and stored in Supabase Storage), Biometric Login, and real-time Firestore listener forcing instant sign-out if the owner suspends the account.

---

## Engineering Case Study

Key real-world engineering challenges solved during the architecture overhaul:

- **Firestore Read & Cost Optimization** — Replaced expensive full-collection dashboard scans with materialized daily financial aggregates (`finance_daily_aggregates`) and per-trainer aggregates (`trainer_aggregates`), paired with session-scoped caching in `FinanceQueryService` using targeted invalidation (`invalidateAggregates()` vs. `invalidateAll()`), lazy/paginated member loading, and startup fire-and-forget cloud config sync.
- **Zero-Leakage 3-Layer RBAC & Real-Time Kill-Switch** — Enforced `52` atomic permissions identically across UI/route guards, cubit/domain ownership checks, and `351` lines of explicit Cloud Firestore Security Rules — plus a live snapshot listener (`Session._watchAccountStatus`) that revokes active trainer sessions immediately upon suspension.
- **Custom Due-Day Payroll & Commission Deduplication** — Engineered pure-Dart cycle boundary calculation (`CommissionService.getCycleRange`) so trainers paid on non-calendar cycles (e.g., 12th-to-12th) receive accurate commissions without double-counting renewals, sales, or walk-in sessions, backed by automated regression tests.
- **Hybrid Cloud Storage Migration (Firebase → Supabase)** — Decoupled all media operations behind an abstract `StorageRepository` powered by `SupabaseStorageService` and client-side `ImageCompressor` (`flutter_image_compress`), eliminating legacy Storage dependencies with zero hardcoded keys (`--dart-define`).
- **Offscreen QR Card Rendering & Multi-Channel Delivery** — Built a 6-template customizable card engine that renders widgets offscreen to crisp PNGs and PDFs for instant gallery saving, WhatsApp dispatch, and front-desk printing.

---

## System Architecture

```mermaid
graph TB
    subgraph Presentation["Presentation Layer"]
        OwnerShell["Owner Shell (HomeWithBottomNavBar)"]
        TrainerShell["Trainer Shell (TrainerHome)"]
        DesignSystem["Custom Design System & Animated KPIs"]
    end

    subgraph StateDI["State, Routing & DI Layer"]
        BlocCubit["BLoC / Cubit State Management"]
        GetItDI["GetIt Service Locator"]
        RouterGuard["AppRouter + PermissionGuard"]
    end

    subgraph Domain["Core Domain Engines (Pure Dart)"]
        RBAC["RBAC Session & RolePermissions"]
        FinanceEngine["FinanceQueryService"]
        PayrollEngine["SalaryCalculator & CommissionService"]
        PerfEngine["PerformanceScorer & Late Engine"]
    end

    subgraph DataCloud["Data, Security & Cloud Layer"]
        Firestore["Cloud Firestore + 351-line Security Rules"]
        Auth["Firebase Auth + Google Sign-In"]
        FCM["FCM HTTP v1 + Local Notifications"]
        Supabase["Supabase Storage + ImageCompressor"]
        SecureLocal["Secure Storage + Local Auth (Biometrics)"]
    end

    OwnerShell --> DesignSystem
    TrainerShell --> DesignSystem
    OwnerShell --> BlocCubit
    TrainerShell --> BlocCubit
    BlocCubit --> RouterGuard
    BlocCubit --> GetItDI
    GetItDI --> RBAC
    GetItDI --> FinanceEngine
    GetItDI --> PayrollEngine
    GetItDI --> PerfEngine
    FinanceEngine --> Firestore
    PayrollEngine --> Firestore
    PerfEngine --> Firestore
    RBAC --> Auth
    RBAC --> Firestore
    GetItDI --> Supabase
    GetItDI --> FCM
    GetItDI --> SecureLocal
```

<details>
<summary><strong>Private Source Module Map (39 Features + Core Infrastructure)</strong></summary>

```text
lib/
├── core/
│   ├── auth/                  # Session singleton, PermissionGuard, post-login router
│   ├── design/                # Design tokens, Gym* kit, custom animated KPI library
│   ├── finance/               # FinanceQueryService, period results, salary breakdown
│   ├── permissions/           # AppRole, AppPermission (52 keys), RolePermissions matrix
│   ├── storage/               # StorageRepository, SupabaseStorageService, ImageCompressor
│   └── utils/                 # DI (get_it), routing, theme, FCM push, services
└── features/                  # 39 modular feature packages
    ├── account/               ├── activity_log/          ├── announcements/
    ├── app_settings/          ├── archive/               ├── attendance/
    ├── backup/                ├── biometric_auth/        ├── categories/
    ├── close_contract/        ├── close_subscription/    ├── communication/
    ├── daily_summary/         ├── finance/               ├── financial/
    ├── home/                  ├── inventory/             ├── license/
    ├── loyalty/               ├── members/               ├── membership/
    ├── notifications/         ├── one_session_members/   ├── payments/
    ├── registration/          ├── reports/               ├── sales/
    ├── scheduled_digests/     ├── search/                ├── splash_screen/
    ├── trainer_attendance/    ├── trainer_commission/    ├── trainer_dashboard/
    ├── trainer_payroll/       ├── trainer_penalties/     ├── trainer_shifts/
    ├── trainer_tasks/         ├── trainers/              └── whatsapp_templates/
```

</details>

---

## Security & RBAC

- **Anti-Privilege-Escalation**: Users can edit profile fields in `users/{uid}` without altering `role`, `trainerId`, `status`, or `permissionsOverride`.
- **Strict Financial Isolation**: Trainers are denied read/write access on `analytics`, `finance_daily_aggregates`, `financials`, `financial_records`, `Finances`, `payments`, `payroll_analytics`, and `scheduled_digests`.
- **Immutable Audit Trail**: `activity_logs` is append-only (`update: false`, `delete: false` even for owners) with `actorId` verification to prevent spoofing.
- **Soft-Void Penalties**: `trainer_penalties` cannot be deleted (`delete: false`); reversals use `voided=true` for full accountability.
- **OS-Backed Biometric Login**: Credentials stored via `flutter_secure_storage` and unlocked through `local_auth`.
- **Multi-Flavor Isolation**: Separate `development` (`kings-gym1-dev`) and `production` (`kings-gym1`) Firebase projects, application IDs, and FCM service accounts.

---

## Custom Dark-Gold Design System

- **Palette**: Obsidian canvas (`#1C1B1B`), elevated surfaces (`#232222` / `#2E2E2E`), subtle translucent borders (`8%` white stroke), Royal Gold accent (`#FFD700`), and semantic tones (`#3DD68C` success · `#FFB020` warning · `#F4503B` danger · `#4C9AFF` info).
- **Reusable Core Kit (`lib/core/design/`)**: `GymSpacing`, `GymRadius`, `GymColors`, `GymCard`, `GymChip`, `GymBottomSheet`, `GymSearchField`, `GymSectionHeader`, `GymStatCard`, `GymWarningBanner`, and `GymStates`.
- **Animated KPI Library (`lib/core/design/kpi/`)**: `AnimatedKpiCard`, `AnimatedCounter`, custom-painted `SparklinePainter` / `SparklineWidget`, `TrendBadge`, `StatisticIcon`, `KpiSkeletonLoader`, and `KpiEmptyState`.
- **Typography & Motion**: Arabic RTL-first UI pairing `Cairo`, `Satoshi`, and `Noto Sans Arabic` (`google_fonts`), responsive scaling via `flutter_screenutil`, staggered entrances (`animate_do`), custom `_TabReveal` transitions inside floating `IndexedStack` nav bars, `Lottie`, shimmer loaders, and `ConfettiOverlay`.

---

## Tech Stack

| Category | Packages & Services |
| :--- | :--- |
| **Framework & Language** | Flutter (Material 3), Dart (`^3.5.1`) |
| **State Management & DI** | `flutter_bloc`, `hydrated_bloc`, `equatable`, `get_it`, `dartz` |
| **Backend & Cloud** | `firebase_core`, `firebase_auth`, `google_sign_in`, `cloud_firestore`, `supabase_flutter` |
| **Notifications & Scheduling** | `firebase_messaging` (FCM HTTP v1 via `googleapis_auth`), `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| **QR, Media & Documents** | `qr_flutter`, `mobile_scanner`, `pdf`, `printing`, `image_picker`, `flutter_image_compress`, `cached_network_image`, `gal`, `share_plus` |
| **Security & Persistence** | `local_auth`, `flutter_secure_storage`, `shared_preferences`, `internet_connection_checker` |
| **UI, Charts & Motion** | `fl_chart`, `percent_indicator`, `flutter_screenutil`, `animate_do`, `lottie`, `shimmer`, `google_fonts`, `flutter_svg`, `just_audio`, `intl`, `jiffy`, `url_launcher` |

---

## Testing

All **41 unit tests** pass across **7 pure-domain test suites** isolated from Flutter UI and Firestore:

| Test Suite | Coverage Focus |
| :--- | :--- |
| `rbac_permissions_test.dart` | Role mapping (incl. legacy Arabic keys), Owner vs. Trainer matrices, financial isolation, permission key round-trips |
| `salary_calculator_test.dart` | Net salary formula (`base + commission + bonuses - penalties`), zero-floor clamping, payment status transitions, remaining balance |
| `commission_sync_logic_test.dart` | Custom due-day salary cycle boundaries (`getCycleRange`), duplicate commission detection, future-dated entry pruning |
| `payroll_contract_filter_test.dart` | Contract start/end eligibility across payroll periods, fallback accumulation deduplication |
| `attendance_late_engine_test.dart` | Shift grace-period boundaries, early/on-time/late minute computation, unconfigured shift handling |
| `performance_scorer_test.dart` | Weighted `0–100` performance scoring, band classification, lateness/absence penalties, score clamping |
| `trainer_migration_mapper_test.dart` | Legacy trainer contract-to-compensation-plan migration mapping |

---

## Staged Modules & Roadmap

### Staged in Codebase *(queued for rollout)*
- **Loyalty & Rewards Engine** — bonus-day rules for long subscriptions and consecutive renewals with eligible members queue.
- **CSV / JSON Export & Backup Center** — previewable Excel-compatible CSV and JSON exports across members, trainers, payroll, and finance.
- **Scheduled Financial Digests** — automated profit/revenue reminders ready to move to scheduled Cloud Functions for live server-side calculation.
- **Recurring Expense Templates & Bulk WhatsApp Communication Center**.

### Future Roadmap
- Move FCM HTTP v1 push dispatch & scheduled digests to **Firebase Cloud Functions** so service account keys remain strictly server-side.
- Add **multi-branch** gym management and cross-branch consolidated analytics.
- Launch a dedicated **Member companion app** (digital QR pass, workout plans & online renewals).

---

## Contact

<div align="center">

**Built & Architected by [Ahmed Belal](https://github.com/AhmedBelal31)**  
*Flutter Mobile Developer & Backend Developer (.NET)*

<p>
  <a href="https://ahmedbelal31.github.io/portfolio/">
    <img src="https://img.shields.io/badge/Portfolio-Visit%20Site-141311?style=for-the-badge&logo=googlechrome&logoColor=FFD700" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/ahmedbelal31">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:ahmedbelal1.exe@gmail.com">
    <img src="https://img.shields.io/badge/Email-ahmedbelal1.exe%40gmail.com-C4532E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>
