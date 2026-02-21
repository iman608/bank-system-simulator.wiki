# 🏗 System Architecture

This project follows a **modular C++ architecture** separating logic into different layers.

The goal is to simulate a small-scale banking system using clean separation of concerns.

---

# 📂 High-Level Structure

```
bank-system-simulator/
│
├── src/
│   ├── main.cpp
│   ├── views.cpp
│   ├── models.cpp
│   └── funcs.cpp
│
├── include/
│   ├── views.h
│   ├── models.h
│   └── funcs.h
│
├── data/
│   └── CSV storage files
│
└── Makefile
```

---

# 🔷 Module Responsibilities

## 🔹 main.cpp
- Controls program flow
- Displays menus
- Connects user input with logic
- Calls views and business functions

---

## 🔹 views.cpp
- Handles user interface
- Prints menus and messages
- Manages screen clearing and visual output

---

## 🔹 models.cpp
- Implements the `Account` class
- Stores user/account data
- Handles balance operations
- Converts string balance to numeric value

---

## 🔹 funcs.cpp
- Input validation functions
- File I/O operations
- CSV parsing and splitting
- Login verification
- Account search
- File updating and rewriting
- Safe string-to-double conversion

---

# 🔷 Data Flow Diagram

```mermaid
flowchart LR
    User --> Main[main.cpp]
    Main --> Views[views.cpp]
    Main --> Funcs[funcs.cpp]
    Main --> Models[models.cpp]
    Funcs --> Data[(data/ CSV Files)]
    Models --> Data
```

---

# 🔷 Execution Flow

1. Program starts in `main.cpp`
2. User selects Sign Up or Log In
3. Input is validated using functions from `funcs.cpp`
4. Account data is loaded into `Account` model
5. Operations update balance or append transactions
6. CSV files inside `data/` are updated

---

# 🔷 Design Philosophy

- File-based persistence instead of database
- Clear separation between:
  - UI layer
  - Business logic layer
  - Data storage layer
- Use of object-oriented principles
- Minimal external dependencies
- Portable build via Makefile

---

# 🔷 Why This Architecture?

This structure makes the project:

- Easy to maintain
- Easy to extend
- Easy to test
- Suitable for academic evaluation
- Clear for portfolio presentation

---

This modular design reflects real-world software architecture patterns at a simplified level.