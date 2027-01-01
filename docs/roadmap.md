# Roadmap

What each version of Finance Tracker 2 will include, and why those features
belong together. Version numbers follow
[D-001](decisions/D-001-versioning-scheme.md).

This is a plan, so it can change. What the system must do is defined in
[requirements.md](requirements.md).

## 0.1: everyday cash and debit spending

The first version is a prototype for Oscar's siblings. They each have a cash
account and a checking account, and pay with cash and a debit card. The goal is
for them to record their everyday money and see how much they have left.

These features are the smallest set that does that. Balances are only right if
every kind of money movement can be recorded, so all four are included:
expenses, income, transfers and refunds.

| Feature | Description |
|---|---|
| Sign in and out | Each user sees only their own data, and can stay signed in on their device. Oscar sets up accounts and changes emails and passwords for now; this may change once the tech stack is chosen |
| Display name | Users can change the name the app shows for them |
| Accounts | Add, edit and retire cash and checking accounts |
| Expenses | Record money spent from an account |
| Income | Record money received into an account |
| Transfers | Record money moved between two accounts, such as an ATM withdrawal |
| Refunds | Record money returned for an earlier expense |
| Edit and delete transactions | Fix mistakes in anything recorded |
| Starter categories | A ready-made set for sorting income and expenses |
| History | Look back through past transactions. Details to be discussed |
| Dashboard | The home page, including the user's total balance. Other details to be discussed |
| Light and dark theme | Choose how the app looks |

## 0.2: more accounts and recurring bills

With everyday spending covered, this version widens the picture: money kept
outside cash and checking, and payments that repeat.

| Feature | Description |
|---|---|
| More account types | Add savings, investment and other asset accounts |
| Obligations | Keep track of recurring payments, such as rent or subscriptions. Each has a schedule and an optional end date, and a single payment can be skipped |
| Automatic obligations | Record a recurring payment as a transaction when it's due, including one due on a day some months don't have, such as the 31st |
| Balance corrections | Tentative. Correct an account's balance when it doesn't match the real one. The app should discourage this, because a wrong balance usually means a transaction is missing |

## Future versions

Planned, but not assigned to a version yet.

| Feature | Description |
|---|---|
| Credit cards | Track each card's balance, limit and how much of the limit is used |
| Credit card statements | Track statements, payments and due dates |
| Earnings plan | Estimate how much to earn to pay off credit card debt. Needs credit cards |
| Category management | Add, edit and delete categories. See [below](#category-management) |
| Snapshots | Save all balances at a point in time, to compare later |
| Data export | Download the user's data |
| Page customization | Reorder or hide pages in the navigation |
| Privacy lock | Hide the screen when the user steps away |

### Category management

- Income and expense categories are added, edited and deleted in a dedicated
  page or modal.
- From there, the user can also change the category of a transaction.
- Deleting a category never changes its transactions silently. The user must
  either recategorize them or explicitly set them all to Uncategorized.

## Features from the old app

Every feature of the old
[finance-tracker](https://github.com/osgrouch/finance-tracker), and the version
of this app that implements it. The review was done for
[issue #2](https://github.com/osgrouch/finance-tracker-2/issues/2).

| # | Old feature | Version | Notes |
|---|---|---|---|
| 1 | Sign in and out, "remember me" | 0.1 | |
| 2 | Change name, email or password | 0.1 | Display name only |
| 3 | Demo login | Dropped for now | |
| 4 | Add, edit and retire asset accounts | 0.1 | Cash and checking only |
| 5 | Correct a balance by hand | 0.2 | Tentative |
| 6 | Total and liquid balances | 0.1 | One total, since cash and checking are both liquid |
| 7 | Savings, investment and other asset accounts | 0.2 | |
| 8 | Record an expense | 0.1 | |
| 9 | Record income | 0.1 | |
| 10 | Transfer between accounts | 0.1 | |
| 11 | Edit or delete a transaction | 0.1 | |
| 12 | Refund linked to an expense | 0.1 | |
| 13 | Allocation to savings or investing | 0.1 | Replaced by transfers; savings and investment accounts arrive in 0.2 |
| 14 | Add, rename and hide categories | Future | 0.1 has a starter set |
| 15 | History, with filters and note search | 0.1 | Details to be discussed |
| 16 | Income and expense totals by category | Undecided | |
| 17 | Dashboard | 0.1 | Reduced |
| 18 | Snapshots of all balances | Future | |
| 19 | Obligations: schedule, skip and end date | 0.2 | |
| 20 | Obligations recorded automatically | 0.2 | |
| 21 | Earnings plan | Future | |
| 22 | Credit cards: balances, limits and utilization | Future | |
| 23 | Credit card statements, payments and due dates | Future | |
| 24 | Light and dark theme | 0.1 | |
| 25 | Reorder or hide pages | Future | |
| 26 | Export data | Future | |
| 27 | Privacy lock | Future | |
