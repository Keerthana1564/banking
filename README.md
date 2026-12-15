# MyBank | Bank Management System

MyBank is a menu-driven Python project for practising object-oriented programming. Register a customer, open multiple accounts and see how the same withdrawal works differently for savings and current accounts.

## Getting started

1. Save the supplied code as `bank_management.py`.
2. Open a terminal in the folder containing the file.
3. Run the command below using Python 3.6 or later. No external packages are required.

```bash
python bank_management.py
```

The menu repeats after each action. Use fictional customer details and enter amounts as numbers without dollar signs or commas. Keep the generated IDs handy for later steps.

## Menu guide

| Choice | Action |
| --- | --- |
| 1 | Register a customer using a name and phone number. |
| 2 | Open a savings or current account using a customer ID. |
| 3 / 4 | Deposit or withdraw money. |
| 5 | Check the balance. |
| 6 | Transfer money using the sender and receiver account numbers. |
| 7 / 8 | View account details or transaction history. |
| 9 | Add 4.5% interest to a savings account. |
| 10 | Calculate the monthly loan instalment (EMI) and total repayment. |
| 11 | List all accounts. |
| 12 | Exit and clear the session. |

## Example run

Start a fresh session and enter the values in each row in order. Press Enter after each value.

| Choice | Inputs after choosing the option | Program response |
| --- | --- | --- |
| 1 | `Asha`, `0000000000` | Customer Asha registered with ID: CUST1 |
| 2 | `CUST1`, `savings`, `1000` | Savings account created with number: ACC1001 |
| 3 | `ACC1001`, `200` | $200.00 deposited successfully! |
| 4 | `ACC1001`, `800` | Minimum balance of $500 required! |
| 9 | `ACC1001` | Interest of $54.00 added! |
| 5 | `ACC1001` | Current Balance: $1254.00 |

The withdrawal would leave $400, so the program rejects it. The balance stays at $1,200. Applying 4.5% interest adds $54, bringing the balance to **$1,254**.

## Account rules

- **Savings accounts** require at least $500 to open and must retain $500 after withdrawals. Each use of option 9 adds interest to the current balance, even if you select it twice in a row.
- **Current accounts** allow overdrafts up to $1,000. Each withdrawal above the available balance records a $10 charge. The program tracks charges separately without deducting them from the balance.

## Python concepts

| Concept | Example in the code |
| --- | --- |
| Inheritance | Both account types inherit from `Account`. |
| Constructor chaining | Each subclass calls `super().__init__()` to set up shared account details. |
| Method overriding | Each subclass defines its own `withdraw()` and `show_details()`. |
| Object relationships | A `Customer` holds a list of accounts. The `Bank` tracks customers and accounts. |
| Class and static methods | `show_bank_info()` reads class attributes. `calculate_loan_emi()` uses only its arguments. |

## Known limitations

- All records exist only during the current run. The program has no login or persistent storage.
- Use positive transaction amounts. Current accounts accept negative withdrawals, which can incorrectly increase the balance and cause false transfer confirmations.
- For option 10, enter a positive loan amount, a positive annual interest rate and a positive whole number of months. A zero rate or zero duration causes division by zero. Invalid numeric input can stop the program.
