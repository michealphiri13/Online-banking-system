# Online Banking System (Assignment)
Author: Micheal Phiri
Student No: 2025559268

## Overview
This is a console-based Online Banking System implemented in C. Passwords are stored securely using SHA-256 with a per-account 16-byte salt. The system persists accounts to `accounts.dat` in binary form.

Features:
- Register (create account) — generates account number automatically
- Login (authenticate using salted SHA-256 hash)
- Deposit
- Withdraw (with balance checks)
- Transfer between accounts
- Change password (requires current password)
- Display account details (no password shown)

## Files
- `online_banking_2025559268.c` — source code (single file)
- `accounts.dat` — created automatically to store accounts

## Compile
On Linux / macOS:
