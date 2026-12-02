# PennyWise

PennyWise is an Android budgeting app that helps users track spending, organize money into categories, and save toward goals.

Developed for CSCI 3033 at Middle Tennessee State University, Fall 2026.

## Features

- **Buckets** - Group transactions by category and track remaining amounts.
- **Cards** - Add simulated cards and view current balances.
- **Transactions** - Record income and expenses.
- **Wishlist** - Reserve money for planned purchases using envelope budgeting.
- **Savings Challenges** - Four built-in challenges (52-Week, No-Spend Week, $5 a Day, Spend Less on Food), tracked by check-in or automatically.

## Tech Stack

- Java
- Android SDK
- Room (SQLite)
- XML layouts and Material Components

## Implementation Notes

- Amounts are stored in cents as `long` values to avoid floating-point errors.
- Available balance is calculated as the card balance minus money reserved for wishlist items and active challenges.
- Challenges are defined in `ChallengeTemplate` and managed by `ChallengeService`.
- The database uses versioned Room migrations so existing data is kept between updates.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/1Sayuri/Pennywise-budgeting-app.git
   ```
2. Open the project in Android Studio.
3. Wait for Gradle to sync.
4. Run the app on an emulator or Android device.

## Contributors

- Elif Nalan Mutlu
- Sayuri Shrestha