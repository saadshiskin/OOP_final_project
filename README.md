# Inventory Management System
### TechNova Electronics — Console-Based C++ Application

A role-based inventory management system built in C++ that allows admins to manage products and record sales, while customers can browse inventory and view sales history.

---

## Features

### Authentication
- Separate **Admin** and **Customer** login portals
- Role-based access control with distinct panel menus

### Admin Panel
- **Add Products** — Register new products with ID, name, price, and quantity
- **View Inventory** — Display all products with automatic low stock alerts (qty < 5)
- **Search Products** — Look up any product by ID
- **Update Products** — Modify price and quantity of existing products
- **Delete Products** — Remove products from inventory
- **Record Sales** — Process sales transactions with stock validation and bill generation
- **Sales History** — View a full log of all past transactions
- **Save Data** — Manually persist inventory to disk

### Customer Panel
- View available products
- Search for a specific product by ID
- Browse sales history

### Data Persistence
- Inventory is stored in `products.txt` and loaded automatically on startup
- Sales are logged to `sales.txt` in append mode — no history is ever lost

---

## Project Structure

```
Project Root
├── main.cpp          # Full source code
├── products.txt      # Auto-generated: persisted product inventory
└── sales.txt         # Auto-generated: cumulative sales log
```

---

## Class Design

```
User  (abstract base class)
├── Admin     -> Full inventory & sales management
└── Customer  -> Read-only browsing
```

| Class | Responsibility |
|---|---|
| `Product` | Encapsulates product data; handles file serialization via `toFile()` |
| `User` | Abstract base with pure virtual `menu()` |
| `Admin` | Inherits `User`; grants access to admin panel |
| `Customer` | Inherits `User`; grants access to customer panel |

---

## Getting Started

### Prerequisites
- A C++ compiler (g++, clang++, or MSVC)
- C++11 or later

### Compile & Run

```bash
# Compile
g++ -o inventory main.cpp

# Run
./inventory
```

On Windows:
```bash
g++ -o inventory.exe main.cpp
inventory.exe
```

---

## Default Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `ayaad.ullah` | `ayaad123` |
| Customer | `azhan.khan` | `azhan123` |

> Note: Credentials are hardcoded. For production use, implement a secure credential store.

---

## Usage Walkthrough

1. Launch the program — inventory loads automatically from `products.txt`
2. Choose **Admin Login** or **User Login**
3. As Admin, use the numbered menu to manage products and record sales
4. Sales are auto-saved to `sales.txt`; inventory updates are written to `products.txt`
5. Select **Logout** to return to the main menu, or **Exit** to quit

---

## Potential Improvements

- File-based or database-backed user authentication
- Search by product name (not just ID)
- Sales reports with date/time timestamps
- Multiple user accounts with registration support
- Input validation and error handling improvements
- GUI interface (Qt or web front-end)

---

## Authors

Developed as part of a C++ Object-Oriented Programming project for TechNova Electronics.

---

## License

This project is open source and available under the [MIT License](LICENSE).
