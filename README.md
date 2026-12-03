# Wallet (budget_wallet)

A modern rebuild of the "Wallet by Budget Manage" Flutter app: Material 3, Riverpod, GoRouter,
light/dark themes, mock data behind a swappable repository.

## Run

This archive contains `lib/`, `test/` and `pubspec.yaml`. Generate the platform folders once,
then run:

    flutter create --project-name budget_wallet --platforms android .
    flutter pub get
    flutter run

Requires Flutter 3.27+ (Dart 3.6+). `flutter create .` keeps existing files, so `lib/` and
`test/widget_test.dart` are not overwritten. If you already have the original project, copy
`lib/` and the dependencies from `pubspec.yaml` into it (delete the old `lib/` first).

The first launch needs internet once for Google Fonts (Plus Jakarta Sans); it falls back to the
default font offline.

Demo login is pre-filled; any valid email and a password of 6+ characters works. The app
remembers you are signed in until you log out.

## Saved on the device

Transactions, accounts, budgets, notifications, profile, theme/notification settings and
recent searches are stored with `shared_preferences` and restored on launch.
Settings > Data > "Reset to demo data" restores the sample data.

## Export

Profile > "Export my data (CSV)" and Admin > CSV copy CSV text to the clipboard
(no storage permission needed). PDF export is not implemented yet.

## Structure

    lib/
      core/        theme, constants, utils (formatters, flow calculator), routes
      models/      Transaction, Account, Budget, AppNotification, UserProfile, ...
      services/    FinanceDataSource (interface) + MockFinanceDataSource
      repositories/FinanceRepository
      providers/   Riverpod providers and notifiers
      screens/     splash, auth, shell, home, wallet, history, add_transaction,
                   budgets, cash_flow, profile, notifications, search, settings, admin
      widgets/     reusable UI (cards, buttons, skeletons, empty/error states, toasts)

## Swapping the backend

Implement `FinanceDataSource` (Firebase, Supabase, REST...) and override the provider:

    ProviderScope(overrides: [dataSourceProvider.overrideWithValue(MyApiDataSource())], ...)
