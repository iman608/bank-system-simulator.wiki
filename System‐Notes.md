# 🛡 System Notes

This page summarizes system validation, error handling, and security considerations.

---

# 🔷 Input Validation

The system validates user input to prevent invalid data from entering the storage layer.

Implemented checks include:

- Numeric-only validation
- Fixed-length validation (e.g., account number, ID)
- Safe integer input handling
- Safe double conversion (`safeStod`)
- Repeated prompts until valid input is entered

---

# 🔷 File Safety

Before reading or writing:

- Files are checked for existence
- File streams are validated
- Temporary files are used when updating records
- CSV fields are trimmed to remove extra whitespace

---

# 🔷 Error Handling

The system prevents:

- Invalid login attempts
- Transfer to non-existing accounts
- Negative or invalid amounts
- Insufficient balance transfers
- Corrupted numeric conversions

Invalid input does not crash the program — it loops and asks again.

---

# 🔷 Security Limitations

This is a simulation project and does not include:

- Password hashing
- Encryption
- Database protection
- Multi-user concurrency handling

Passwords are stored as plain text in CSV files for educational purposes only.

---

# 🔷 Design Trade-offs

The project uses:

- File-based persistence instead of a database
- Simple string storage for balance
- Manual CSV parsing

This keeps the system simple and suitable for academic evaluation.