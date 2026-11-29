[README (1).md](https://github.com/user-attachments/files/35566549/README.1.md)
# Personal Finance Tracker with Budget Alerts

A command-line personal finance tracker written in C. It records income and expenses, lets you set monthly budgets per category, warns you when spending gets close to or goes over a budget, shows trends over the last few months, and exports everything to CSV for spreadsheet analysis.

## Features

- **Add transactions** with a date, type (income or expense), category and amount
- **Monthly budgets** per category, which can be set or updated at any time
- **Budget alerts** after every expense:
  - a warning when a category reaches 80% of its budget
  - an alert when a category goes over its budget
- **Monthly summary** with total income, total expense, net savings and category-wise spending with budget status
- **Trend report** for the last N months (1 to 12), showing income, expense, net and whether spending went up or down
- **CSV export** that opens directly in Excel, Google Sheets or LibreOffice
- **Dynamic memory** for the transaction history, so there is no fixed limit on the number of transactions

## Concepts Used

| Concept | Where it appears |
|---|---|
| Structures | `Transaction`, `Budget`, `History` |
| Dynamic memory | `malloc`, `realloc` (capacity doubles when full) and `free` |
| Pointers | `findBudget()` returns a `Budget *`, and `monthTotals()` returns values through pointer parameters |
| Arrays | Budget list, and the month, income and expense arrays in the trend report |
| String handling | Date and month checks with `strncmp`, `strcmp`, `strcpy`, `sscanf` and `sprintf` |
| Decision making and loops | Menu loop with `switch`, alert logic with `if / else if` |
| Functions | The program is split into small, single-purpose functions |
| File I/O | `fopen`, `fprintf` and `fclose` for CSV export |

## Getting Started

### Requirements

- A C compiler such as `gcc`

### Build and run

```bash
gcc finance_tracker.c -o tracker
./tracker
```

On Windows with MinGW, run `gcc finance_tracker.c -o tracker.exe` and then `tracker.exe`.

## Usage

```
=== Personal Finance Tracker ===
1. Add transaction
2. Set / update category budget
3. Monthly summary
4. Trend report (last N months)
5. List all transactions
6. Export to CSV
0. Exit
```

**Input formats**

- Dates: `YYYY-MM-DD`, for example `2026-11-05`
- Months: `YYYY-MM`, for example `2026-11`
- Transaction type: `I` for income, `E` for expense
- Categories must be a single word, for example `eating_out` instead of `eating out`. They are stored in lowercase, so `Food` and `food` are the same category.

### Example session

Set a budget of 100 for `food`, then add two food expenses:

```
Choice: 2
Category: food
Monthly budget limit: 100
Budget for 'food' set to 100.00

Choice: 1
Date (YYYY-MM-DD): 2026-11-05
Type (I = income, E = expense): E
Category (e.g. food, rent, salary): food
Amount: 85
Transaction added.

* Warning: 'food' has used 85% of its budget for 2026-11 (85.00 of 100.00).
```

After another food expense of 30:

```
*** ALERT: 'food' is OVER budget for 2026-11! Spent 115.00 of 100.00 (over by 15.00) ***
```

Monthly summary:

```
===== Summary for 2026-11 =====
Total income :    1000.00
Total expense:     115.00
Net savings  :     885.00

Category             Spent     Budget  Status
food                115.00     100.00  OVER BUDGET
```

Trend report for the last 3 months:

```
Month         Income    Expense        Net
2026-09         0.00       0.00       0.00
2026-10         0.00     200.00    -200.00   spending up
2026-11      1000.00     115.00     885.00   spending down
```

### CSV output

```
Date,Type,Category,Amount
2026-11-05,Expense,food,85.00
2026-11-10,Expense,food,30.00
2026-11-01,Income,salary,1000.00
2026-10-03,Expense,rent,200.00
```

## Project Structure

```
.
├── finance_tracker.c   # complete source code
└── README.md
```

## Limitations and Future Improvements

- Data is kept in memory only and is lost when the program exits, so export to CSV before quitting.
- Categories cannot contain spaces.
- Possible improvements:
  - load transactions back from a CSV file
  - save and load budgets
  - delete or edit transactions
  - split the code into several files (`.h` and `.c`) with a Makefile

## Author

Your Name, [your-github-username](https://github.com/your-github-username)

## License

This project is licensed under the MIT License. Add a `LICENSE` file to your repository if you want to use it.
