# 🏦 Bank System Simulator — Wiki

Welcome to the official Wiki of the **Bank System Simulator** project.

This project is a **C++ console-based banking system simulation**, developed as a university project.  
It demonstrates object-oriented programming, file handling, and modular software architecture.

---

## 📌 Project Overview

The system simulates a simple banking environment where users can:

- Create a new account (Sign Up)
- Log into an existing account
- View and update profile information
- View balance
- Increase balance
- Transfer money to another account
- Track transaction history

All data is stored using **CSV files inside the `data/` folder**.

---

## 🧠 Key Concepts Used

- Object-Oriented Programming (OOP)
- File I/O (CSV handling)
- Modular project structure
- Makefile-based compilation
- GitHub Actions CI build
- Input validation & error handling

---

## 📂 Project Structure

```
bank-system-simulator/
│
├── src/          # Implementation files (.cpp)
├── include/      # Header files (.h)
├── data/         # CSV storage files
├── Makefile
└── README.md
```

---

## 🚀 Quick Start

From the project root directory:

### Linux / macOS
```bash
make
./bank
```

### Windows (MinGW)
```powershell
mingw32-make
.\bank.exe
```

---

## 📖 Documentation Pages

- [Getting Started](Getting-Started)
- [Program Guide (Menus & I/O)](Program-Guide-Menus--IO)
- [Data Files (CSV Format)](Data-Files-CSV-Format)
- [Architecture](Architecture)
- [Troubleshooting](Troubleshooting)
- [Changelog](Changelog)

---

## 🎯 Version

Current Stable Release: **v1.0.0**

---

Thank you for exploring this project!