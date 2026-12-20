# Project Landscape — WizHabit Tracker

> **Common Rules:** Always follow `.agents/rules/PROJECT_COMMON_RULES.md` (auto-synced from `4. Apps/PROJECT_COMMON_RULES.md`). This file holds **only WizHabit Tracker–specific** rules, architecture map, and branding.

---

## 1. App Identity
| Field | Value |
| :--- | :--- |
| **App Name** | WizHabit Tracker |
| **Package / Application ID** | `in.wizhy.wizhabit` |
| **GitHub Repository** | `https://github.com/wizhy-studio/WizHabit-Tracker` |
| **Active Branch** | `main` |
| **Version / SDKs** | `1.0.0` • `minSdk = 26`, `compileSdk = 36`, `targetSdk = 36` |
| **Status** | In Progress |

---

## 2. App-Specific Rules & Branding
- **Project Rules:** Also respect app-specific rules in `docs/PROJECT_RULES.md`.
- **Streak & Notification Integrity:** Keep streak calculation pure and deterministic per `docs/STREAK_ENGINE.md`; handle scheduled reminders per `docs/NOTIFICATION_SYSTEM.md`.
- **Backup & Restore:** Follow `docs/BACKUP_RESTORE.md` and `docs/PRIVACY.md` for local-first data ownership.
- **Launcher Icon / Logo:** Follows the global WebP 12-asset rule in `PROJECT_COMMON_RULES.md`. Keep app-specific branding in `docs/DESIGN_SYSTEM.md`.

---

## 3. Repository & Package Map
Source root: `app/src/main/kotlin/in/wizhy/wizhabit/`

| Package | Responsibility |
| :--- | :--- |
| `core/` | Shared data, domain, database, notifications, streak engine, theme |
| `feature/` | Feature modules (shell, habits, schedule, calendar, streaks/stats) |

---

## 4. Build & Test Commands
```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

---

## 5. Docs Pointer
- **Change History:** `CHANGELOG.md` (read top entries first)
- **Deep Docs (read only when needed):** `README.md`, `KNOWN_ISSUES.md`, `RELEASE_CHECKLIST.md`, `docs/ARCHITECTURE.md`, `docs/PROJECT_RULES.md`, `docs/STREAK_ENGINE.md`, `docs/NOTIFICATION_SYSTEM.md`, `docs/BACKUP_RESTORE.md`, `docs/DATA_MODEL.md`, `docs/DESIGN_SYSTEM.md`, `docs/UX_FLOW.md`, `docs/PRODUCT_SPEC.md`, `docs/QA_REPORT.md`, `docs/GOOGLE_PLAY_RELEASE.md`
