# Bank Account Ledger System

A minimalist terminal-driven account ledger program built in C to handle account creation, deposits, withdrawals, and balance verification.

## Features
- **Local Ledger Records:** Saves and manages account data persistently using a local binary data stream (`accounts.dat`).
- **Transactional Updates:** Performs linear parsing loops to find records on disk and updates current balance attributes safely.
- **Overdraft Validation:** Features simple procedural logic boundaries that prevent withdrawals when input amounts exceed the available balances.

## Technical Configuration
- **Language:** C (Standard I/O Libraries)
- **Data Architecture:** Struct blocks (`struct Account`), file stream manipulators (`fopen`, `fwrite`, `fread`), and internal file offset markers (`fseek`).
- 

