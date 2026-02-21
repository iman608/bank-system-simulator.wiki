# 🚀 Getting Started

This page explains how to build and run the **Bank System Simulator**.

---

## 📦 Requirements

- C++ compiler (recommended: **g++**)
- C++17 standard support
- Make (for using Makefile)

Supported systems:
- Linux
- macOS
- Windows (MinGW)

---

## 📂 Project Structure

```
bank-system-simulator/
│
├── src/          # .cpp source files
├── include/      # .h header files
├── data/         # CSV files (storage system)
├── Makefile
└── README.md
```

---

## 🛠 Build Instructions

Make sure you are inside the **project root directory**.

### 🔹 Linux / macOS

```bash
make
./bank
```

---

### 🔹 Windows (MinGW)

```powershell
mingw32-make
.\bank.exe
```

---

## ⚙️ Manual Compilation (Alternative)

If you do not want to use Makefile:

```bash
g++ -std=c++17 -O2 -Wall -Wextra -Iinclude src/main.cpp src/funcs.cpp src/models.cpp src/views.cpp -o bank
```

Then run:

```bash
./bank
```

---

## 📁 Important Note About `data/` Folder

The program uses **relative file paths**.

This means:

- You must run the executable from the root directory.
- The `data/` folder must exist.
- Required CSV files must be inside `data/`.

If a required file does not exist, the program may create it automatically depending on the operation.

---

## 🔄 Continuous Integration

This repository uses **GitHub Actions**.

Every push or pull request:
- Automatically builds the project
- Ensures compilation succeeds
- Displays build status via badge in README

---

You are now ready to run the program.