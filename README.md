# Personal Finance Tracker

A small Python tool that helps someone track income and expenses, set monthly budgets per
category, convert their balance into another currency, and now also **import real financial
history from a dataset** instead of typing everything in by hand.

This was built as coursework for my Python programming module, to practise core Python
concepts, object-oriented design, file handling, regular expressions, working with a real-world
dataset, and unit testing.

## Why this project (business context)

People trying to get a handle on their personal finances usually want a few things:

- A simple way to log money coming in and going out, without needing a full accounting app
- A budget per category, with a warning if they go over
- A way to bootstrap the tool with their actual financial history instead of starting from zero
- A quick check of how their balance translates into another currency

This tool covers all four, using a real dataset of monthly financial snapshots (income,
expenses, credit score, debt ratio, and more) for several hundred different people, so the
"import your history" feature is backed by genuine data rather than made-up examples.

## Features

- Add income and expense transactions with category, date, and notes
- Automatic balance, total income, and total expense calculations
- Per-category spending breakdown
- Set monthly budget limits per category, with over-budget warnings
- **Import a user's full financial history from the dataset** by their `user_id`, turning each
  monthly row into an Income + Expense transaction pair
- **Financial risk summary** - average credit score and a count of "high risk" months (flagged
  for fraud, or with a high debt-to-income ratio), built from the dataset's extra columns
- Convert your current balance into another currency using live exchange rates
- Data is saved automatically to a local JSON file so nothing is lost between sessions
- Both a command-line interface and a simple desktop GUI (Tkinter)

## Project structure

```
finance_tracker/
├── finance_tracker/
│   ├── __init__.py        # Package exports
│   ├── exceptions.py       # Custom exception hierarchy
│   ├── models.py           # Transaction, Income, Expense, Account (OOP core)
│   ├── budget.py           # Budget tracking and over-spend checks
│   ├── currency.py         # Live currency conversion (external API)
│   ├── csv_import.py       # Dataset import + FinancialProfile (NEW)
│   ├── storage.py          # JSON persistence (load/save)
│   ├── tracker.py          # FinanceTracker - main app facade
│   ├── cli.py               # Command-line interface
│   └── gui.py               # Tkinter GUI
├── tests/
│   ├── test_models.py
│   ├── test_budget.py
│   ├── test_storage.py
│   └── test_csv_import.py
├── personal_finance_tracker_dataset.csv   # the dataset (not included in this repo - see note below)
├── README.md
├── requirements.txt
└── .gitignore
```

## How the code is organised (OOP design)

- **`Transaction`** is a base class. **`Income`** and **`Expense`** inherit from it and override
  `signed_amount()` and `describe()` - this is inheritance and polymorphism.
- **`Account`** keeps its transaction list private (`_transactions`) and only exposes it through
  methods/properties - this is encapsulation.
- **`FinancialProfile`** is a separate class (not a `Transaction` subclass) that holds the
  analytical columns from the dataset - credit score, debt ratio, stress level - that describe a
  person's overall situation that month rather than a single transaction.
- **`FinanceTracker`** doesn't inherit from `Account`, `Budget`, `CurrencyConverter`, or
  `FinanceDatasetImporter` - it *has* one of each and coordinates between them. This is
  composition, and keeps each class responsible for one thing only.

## Requirements

- Python 3.9+
- `pandas` (for reading the dataset CSV)
- `tkinter` for the GUI (ships with most Python installs; on some Linux distributions you may
  need `sudo apt-get install python3-tk`)

Install pandas if needed:

```bash
pip install pandas
```

## How to run it

From the project root folder (the one containing the `finance_tracker/` package folder):

```bash
# Run the command-line interface
python -m finance_tracker.cli

# Or launch the GUI directly
python -m finance_tracker.gui
```

From inside the CLI, option 11 also launches the GUI using the same data.

## The dataset

This project expects `personal_finance_tracker_dataset.csv` to be available locally. It is not
committed to this repository (kept out via `.gitignore`) since dataset files like this are
often large and/or have their own usage terms - check the source you got it from before
re-distributing it. Update the `dataset_csv_path` you pass into `FinanceTracker` to point at
wherever the file actually sits on your machine.

## How to run the tests

```bash
python -m unittest discover -v
```

All 38 tests should pass. The tests cover:

- input validation (invalid amounts, invalid dates)
- balance/total calculations
- budget over-spend detection
- saving/loading data, including handling a corrupted file
- importing a user's history from the dataset, including invalid/unknown user IDs
- the `FinancialProfile.is_high_risk()` logic

## Data storage

Transactions are saved to `finance_data.json` in the folder you run the app from. This file is
created automatically on first use. Delete it if you want to start fresh.

## Currency conversion

Currency conversion uses the free [open.er-api.com](https://open.er-api.com) exchange rate API
(no API key required). If there is no internet connection, the rest of the app keeps working -
only the conversion feature will show a friendly error message instead of crashing.

## Possible future improvements

- Validate category names against a fixed list to avoid typos creating duplicate categories
- Let a user edit an existing transaction instead of only delete-and-re-add
- Visualise the imported `FinancialProfile` history as a chart (credit score over time, etc.)
