# ATM Java Project

## Overview
This project simulates an Automated Teller Machine (ATM) system using Java and Swing for the GUI. It demonstrates object-oriented programming concepts, design patterns (Factory, Iterator, Singleton), and basic banking operations such as balance inquiry, withdrawal, and deposit.

## Features
- **User Authentication:** Login with account number and PIN.
- **Balance Inquiry:** View available and total balance.
- **Withdrawal:** Select preset amounts to withdraw cash (with validation for sufficient funds and cash dispenser availability).
- **Deposit:** Enter deposit amount and simulate envelope deposit.
- **Admin Functions:** Add and delete users (admin accounts only).
- **Iterator Pattern:** Browse user accounts.
- **Factory Pattern:** Create new accounts.
- **Singleton Pattern:** Ensure only one ATM instance.
- **GUI:** User-friendly interface using Java Swing.

## Project Structure
```
Account.java           // Account model
AccountFactory.java    // Factory for creating accounts
AccountIterator.java   // Iterator for accounts
ATM.java               // Main ATM logic and GUI
ATMCaseStudy.java      // Entry point (main method)
BalanceInquiry.java    // Balance inquiry transaction
BankDatabase.java      // Database for accounts
CashDispenser.java     // Simulates cash dispenser
Deposit.java           // Deposit transaction
Iterator.java          // Iterator interface
Keypad.java            // Keypad input and GUI
Screen.java            // Screen and GUI components
Transaction.java       // Abstract transaction class
Withdrawl.java         // Withdrawal transaction
```

## How to Run
1. **Requirements:**
   - Java JDK 8 or higher
   - (Optional) IDE like Eclipse or IntelliJ IDEA

2. **Compile:**
   - Compile all `.java` files:
     ```
     javac *.java
     ```

3. **Run:**
   - Start the ATM application:
     ```
     java ATMCaseStudy
     ```

## Usage
- **Login:** Enter your account number and PIN.
- **Main Menu:**
  - 1: Balance Inquiry
  - 2: Withdrawal
  - 3: Deposit
  - 4: Exit
- **Admin:** Log in with an admin account to add or delete users.

## Design Patterns Used
- **Factory:** `AccountFactory` for creating accounts.
- **Iterator:** `AccountIterator` and `Iterator` interface for browsing accounts.
- **Singleton:** `ATM.getinstance()` ensures only one ATM instance.

## Contributing
Feel free to fork and submit pull requests for improvements or bug fixes.

## License
This project is for educational purposes.
