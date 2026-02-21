# 🖥 Program Guide (Menus & I/O)

This page explains how the program works from the user's perspective.

The application is fully **menu-driven** and runs in the terminal.

---

# 🔷 1) Main Menu

When the program starts, the following menu appears:

1) Sign Up  
2) Log In  
3) Exit  

The user must enter a number between 1 and 3.

If the input is invalid, the program asks again.

---

# 🔷 2) Sign Up (Create Account)

If the user selects **Sign Up**, the program requests:

### 🔹 Required Inputs
- Full name (letters only)
- Phone number (digits only)
- National ID (digits only, unique)
- Password

### 🔹 What Happens Internally
- A 6-digit account number is generated.
- A new CSV file is created inside `data/`.
- The account is registered in `data/Accounts.csv`.
- Initial balance is set.

### 🔹 Output
The program displays:
- Account number
- Confirmation message

---

# 🔷 3) Log In

User must enter:

- Account number
- Password

### 🔹 If correct:
User enters the account dashboard.

### 🔹 If incorrect:
Error message appears and user must try again.

---

# 🔷 4) Account Dashboard (After Login)

The following options are available:

1) View / Change personal information  
2) View balance  
3) Transfer money  
4) Increase balance  
5) Change password  

---

## 🔹 4.1 View / Change Personal Information

### Input
User selects which field to modify.

### Output
Updated information is saved in the user's CSV file.

---

## 🔹 4.2 View Balance

### Output
Displays current balance in USD.

Example:
```
Current Balance: 1500.00 USD
```

---

## 🔹 4.3 Money Transfer

### Required Input
- Destination account number
- Transfer amount

### Validation
- Destination account must exist.
- Amount must be valid.
- Sender must have sufficient balance.

### Output (Success)
- Deducts amount from sender
- Adds amount to receiver
- Appends transaction record to both users’ CSV files

Example transaction record:
```
Date,Time,Type,Account Number,Amount
2025-06-04,12:44:00,Withdrawal,654321,200
```

---

## 🔹 4.4 Increase Balance

### Input
Enter deposit amount.

### Output
- Balance is increased.
- Deposit record is added to transaction history.

---

## 🔹 4.5 Change Password

### Input
- New password
- Confirmation

### Output
Password is updated in the system storage file.

---

# 🔷 5) Exit

Program terminates safely and prints a goodbye message.

---

# 🛡 Input Validation

The system includes:

- Numeric validation
- Length validation
- File existence checks
- Error handling for invalid input
- Safe conversion from string to double

---

This completes the user interaction flow of the system.