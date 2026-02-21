# 📂 Data Files (CSV Format)

This system stores all persistent data using **CSV files** inside the `data/` directory.

---

# 📁 Storage Location

All files are stored in:

```
data/
```

The system relies on **relative paths**, meaning the program must be run from the project root directory.

---

# 🔷 1) Accounts.csv

### 📌 Purpose
Stores login credentials and account mapping.

This file connects:
- Account number
- Password
- User ID

---

### 📌 Example Structure

```
AccountNumber,Password,UserID
123456,myPass123,0012345678
654321,secure987,0098765432
```

---

### 📌 How It Is Used

- During login
- To validate account number
- To retrieve user ID
- To verify password

---

# 🔷 2) Individual User File

Each user has a dedicated CSV file:

```
data/<UserID>.csv
```

Example:
```
data/0012345678.csv
```

---

# 🔷 File Structure Breakdown

Each user file contains 3 main sections:

---

## 🧾 1) User Profile Section

Stores personal data.

Example:

```
# user profile
_Field,Value_
Name,John Doe
Pass,myPass123
Phone number,09123456789
ID number,0012345678
```

---

## 💰 2) Account Information Section

Stores banking data.

Example:

```
# Account Info
Account number,123456
Currency,USD
Balance,1500.00
```

---

## 📜 3) Transaction History Section

Stores transaction records.

Header:

```
Date,Time,Type,Account Number,Amount
```

Example records:

```
2025-06-04,12:44:00,Deposit,SELF,500
2025-06-05,09:30:00,Withdrawal,654321,200
```

---

# 🔄 File Updates

The system performs:

- Appending new transactions
- Updating balance field
- Modifying password field
- Rewriting file when updating profile data

---

# 🛡 Safety Considerations

- Input validation prevents corrupted data
- Invalid numbers are rejected
- Safe string-to-double conversion is implemented
- File existence is checked before reading

---

# ⚠ Important Notes

- If `Accounts.csv` does not exist, login will fail.
- If a user file does not exist, it is created during account registration.
- All balance calculations are stored as string values and converted when needed.

---

This file-based design simulates database behavior without using a real database system.