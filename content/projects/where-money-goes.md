## Project Overview

**Where Money Goes** (`where_money_goes`) is a cross-platform personal finance mobile application engineered using **Flutter** and **Firebase**. The application provides real-time expense, income, and transfer tracking, multi-account management, interactive financial analytics, biometric/PIN app lock, and native Android integrations.

The project adheres to feature-first **Clean Architecture** (`data` → `domain` → `presentation`) and unidirectional data flow using **flutter_bloc**, guaranteeing a testable, maintainable, and decoupled codebase.

---

## 1. Architecture & Tech Stack

- **Pattern:** Feature-first **Clean Architecture** (`data` → `domain` → `presentation`)
- **State Management:** `flutter_bloc` (`AuthBloc`, `AccountBloc`, `TransactionBloc`, `DashboardBloc`, `SettingsBloc`)
- **Dependency Injection:** `get_it` (`lib/core/di/injection_container.dart`)
- **Backend & Storage:**
  - **Firebase Auth** (`firebase_auth`) for authentication and session management
  - **Cloud Firestore** (`cloud_firestore`) for user-scoped data (`users/{uid}/accounts`, `transactions`, `categories`, `settings`)
  - **SharedPreferences** (`shared_preferences`) for local preferences (e.g., App Lock toggle, theme)
- **Charts & UI:** `fl_chart`, `lucide_icons_flutter`, and a custom **Neo** design system (`NeoCard`, `NeoButton`, `NeoTextField`, `NeoToast`, `NeoBottomSheet`, `NeoTransactionTile`)

---

## 2. Core Features by Module

### Authentication & Onboarding (`features/auth`, `features/setup`, `features/splash`)
- **Splash & Routing:** Checks authentication state and initial setup completion.
- **Login & Register:** Email/password authentication with validation, password visibility toggles (including confirm password), and forgot-password email reset.
- **Initial Setup (`SetupPage`):** Guides new users to create their starting accounts before entering the main dashboard.

### Dashboard (`features/dashboard`)
- **Overview:** Displays total balance across active accounts, income/expense summary, and recent activity.
- **Home Widget Sync:** Automatically calculates today's total expenses and updates the Android Home Screen Widget via `home_widget_service.dart`.

### Transactions & Activity (`features/transactions`)
- **Create Transactions:** Dedicated flows for **Expense**, **Income**, and **Transfer** (between accounts).
- **Transaction Details:** View full details, **Edit**, **Adjust Amount (`+/-`)**, or **Delete** (atomically reverting balances on existing accounts with all Firestore reads executed before writes).
- **Activity History:** Grouped by date with `NeoTransactionTile` showing account names (or `From → To` for transfers), server-side filtering (type, date range, category), and pagination (`Load More`).

### Accounts (`features/accounts`)
- **Account Management:** Create, edit, and view accounts (`bank`, `cash`, `other`) with initial & current balance tracking.
- **Archive / Unarchive:** Closed bank accounts can be archived (`isArchived: true`) instead of deleted—hiding them from active pickers while preserving all historical transactions, transfers, and analytics.

### Statistics & Analytics (`features/statistics`)
- **Interactive Charts:**
  - **Trend Bar Chart:** Touch/hold bars to view values cleanly without a background box.
  - **Category Pie Chart:** Hold any slice to highlight and inspect its amount and percentage.
  - **Net Cash Flow & Savings Charts** with shimmer loading states.

### Settings & Account Deletion (`features/settings`)
- **Modern Settings UI:** `SettingsHeroProfile`, theme selector (`System`, `Light`, `Dark`), currency selector, category manager, password reset, separated **Sign Out** button, and **Delete Account** action.
- **Account Deletion Flow:**
  1. Prompts for password re-authentication (`_showReauthDeleteSheet`).
  2. Navigates to `account_deletion_progress_page.dart` with custom animated `CustomPainter` status icons.
  3. Cleans up Firestore data (`transactions`, `accounts`, `categories`, `settings`, `users/{uid}`) and deletes the Firebase Auth user.
  4. Displays **Go to Login** on completion (or **Go Back** on failure).

---

## 3. Security, Privacy & Platform Integrations

| Feature | Implementation | Key Files |
| :--- | :--- | :--- |
| **Biometric / PIN App Lock** | `local_auth` with fingerprint, Face ID, and device PIN fallback; locks on launch & background resume; custom animated pill switch in Settings | `app_lock_service.dart`, `app_lock_gate.dart`, `MainActivity.kt` |
| **Android Home Screen Widget** | `home_widget` displaying live **Today's Spend** + 1-tap **+ Add** Expense deep link | `SpendWidgetProvider.kt`, `spend_widget.xml` |
| **App Icon Quick Action** | `quick_actions` long-press **Add Expense** shortcut | `menu_screen.dart` |
| **Error Sanitization** | User-friendly `ServerException` & `AuthException` messages (no raw Firebase/Firestore errors leaked) | `firestore_account_datasource.dart`, `firestore_transaction_datasource.dart` |
| **Connectivity Handling** | Pre-request internet checks with dedicated `NoInternetScreen` | `connectivity_helper.dart` |
