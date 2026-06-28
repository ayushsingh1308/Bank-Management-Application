# Bank Management System

A console-based Bank Management System developed in C++ that allows users to create bank accounts, deposit and withdraw money, check account balances, and view all account records. The project uses file handling to store customer account information permanently. :contentReference[oaicite:0]{index=0}

## Features

- Create New Bank Account
- Deposit Money
- Withdraw Money
- Check Account Balance
- Display All Accounts
- Persistent Data Storage using Files
- Menu-Driven Interface
- Simple and Beginner-Friendly Implementation

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- File Handling (`fstream`)
- Standard Template Library (STL)

## Project Structure

```text
Bank-Management-System/
│
├── bank.cpp
├── bank.txt
└── README.md
```

## How to Run

### Compile

```bash
g++ bank.cpp -o BankManagement
```

### Execute

Windows:

```bash
BankManagement.exe
```

Linux/Mac:

```bash
./BankManagement
```

## Main Menu

```text
1. Create Account
2. Deposit Money
3. Withdraw Money
4. Check Balance
5. Display All Accounts
6. Exit
```

## Example Usage

### Create Account

```text
Enter Account Number: 1001
Enter Customer Name: Ayush Singh
Enter Initial Balance: 5000
```

### Deposit Money

```text
Enter Account Number: 1001
Enter Deposit Amount: 2000

Updated Balance: 7000
```

### Withdraw Money

```text
Enter Account Number: 1001
Enter Withdraw Amount: 1000

Remaining Balance: 6000
```

## Concepts Used

- Classes and Objects
- Functions
- File Handling
- Conditional Statements
- Loops
- Banking Operations Logic
- Data Persistence

## Future Enhancements

- Account Deletion Feature
- Transaction History
- Interest Calculation
- Password-Protected Accounts
- Admin Panel
- Database Integration (MySQL)
- GUI Version using Java Swing or Qt

## Author

**Ayush Singh**  
B.Tech Computer Science & Engineering

## License

This project is open-source and available for learning and educational purposes.

---

⭐ If you found this project helpful, please consider giving it a star on GitHub.
