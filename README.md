# C Bank ATM Simulation

## 1. Project Title
**C Bank ATM Simulation**

## 2. Problem Statement
Manual banking operations can be confusing for beginners. Users need a simple system to access their accounts, perform transactions, and maintain accurate balance records. Transaction information should also remain saved even after the program is closed.

## 3. Our Solution
We developed a menu-driven ATM simulation using the C programming language. It allows users to log in using their account number and PIN and perform basic banking operations.

## 4. Team Details

- **Team Name:** CodeX
- **Batch Number:** 15
- **Team Members:**
  1. Aarush Aayan
  2. Dhruv Pandey
  3. Gurveer Singh Cheema

## 5. Objectives

- To develop a simple ATM simulation using C.
- To implement account authentication using PIN.
- To perform basic banking transactions.
- To maintain a minimum account balance.
- To store account information permanently using file handling.

## 6. Features

1. **Login:** Account number and PIN verification.
2. **Check Balance:** Displays the current account balance.
3. **Deposit:** Adds money to the account.
4. **Withdraw:** Withdraws money while maintaining a minimum balance of Rs. 500.
5. **Transfer Money:** Transfers money between two accounts.
6. **Change PIN:** Allows users to update their PIN.
7. **Exit:** Safely exits the program.

## 7. Algorithm

1. Start the program.
2. Load previously saved account information from `accounts.dat`.
3. Ask the user to enter their account number.
4. Verify whether the account exists.
5. Ask the user to enter their PIN.
6. Verify the PIN.
7. Display the ATM menu.
8. Accept the user's choice.
9. Perform the selected operation.
10. Save updated account information.
11. Repeat the menu until the user chooses Exit.
12. End the program.

## 8. C Programming Concepts Used

- Structures
- Functions
- Pointers
- Arrays
- Conditional statements
- Loops
- Switch-case
- File handling
- `fopen()`, `fread()`, `fwrite()` and `fclose()`

## 9. File Handling

The project uses a binary file named `accounts.dat` to store account information.

- `saveAccounts()` saves account information.
- `loadAccounts()` loads previously saved information.
- `fwrite()` writes data into the file.
- `fread()` reads data from the file.

This allows account balances and PIN changes to remain saved between program executions.

## 10. Instructions to Compile and Execute

**Requirements:**
- C compiler (GCC recommended).
- Any C programming IDE or text editor.

**Compilation:**

```bash
gcc main.c -o atm
```

**Execution on Windows:**

```bash
atm.exe
```

**Execution on Linux/macOS:**

```bash
./atm
```

## 11. Default Sample Accounts

| Account Number |  Name |  PIN | Initial Balance |
|       ---      |   --- |  --- |      ---        |
|      1001      | Dhruv | 1234 |    Rs. 10,000   |
|      1002      | Aman  | 4321 |    Rs. 5,000    |

These are demonstration accounts provided in the program.

## 12. Sample Test Cases

| Test Case|               Operation                      |                   Expected Result                      |
|    ---   |                  ---                         |                         ---                            |
|     1    | Correct account number and PIN               | Login successful                                       |
|     2    | Incorrect account number                     | Account not found                                      |
|     3    | Incorrect PIN                                | Wrong PIN message                                      |
|     4    | Deposit Rs. 1,000                            | Balance increases                                      |
|     5    | Withdraw Rs. 500                             | Withdrawal successful if minimum balance is maintained |
|     6    | Withdraw an amount violating minimum balance | Transaction rejected                                   |
|     7    | Transfer to another valid account            | Transfer successful                                    |
|     8    | Transfer to the same account                 | Transaction rejected                                   |
|     9    | Enter an invalid deposit amount              | Invalid amount message                                 |
|     10   | Change PIN using correct old PIN             | PIN changed successfully                               |

## 13. Future Improvements

- Transaction history.
- New account registration.
- Limited PIN attempts.
- Admin panel.
- Graphical user interface.

## 14. Conclusion

The C Bank ATM Simulation demonstrates the practical use of C programming concepts in developing a basic banking system. It provides account authentication, banking transactions, input validation, and permanent file storage.

The project helped us understand structures, functions, pointers, control statements, and file handling in C.
