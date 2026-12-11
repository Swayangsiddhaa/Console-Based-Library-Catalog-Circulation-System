# Library Management System (Java)

A console-based **Library Management System** built in Java that demonstrates core Object-Oriented Programming (OOP) principles, Java Collections, and persistent `.txt` file storage.

---

## Features

- **Inventory & User Management:** Add, view, and search Books, Magazines, Students, and Faculty members.
- **Keyword Search:** Search the catalog dynamically by Item ID, Title, or Author name.
- **Role-Based Borrowing & Fine Rules:**
  - **Students:** Maximum limit of **3 items** | **₹5/day** fine after a 7-day loan period.
  - **Faculty:** Maximum limit of **10 items** | **₹0** late fine.
- **Automated FIFO Waitlist:** Automatically queues users when an item is already issued and alerts the next user in line upon return.
- **Persistent File Storage:** Saves all changes automatically to `catalog.txt`, `users.txt`, and `loans.txt` so data persists across restarts.

---

## OOP Concepts & Data Structures Used

| Concept / Structure | Implementation in Project |
| :--- | :--- |
| **Abstraction** | `LibraryItem` and `User` abstract base classes define core contracts. |
| **Inheritance** | `Book` and `Magazine` extend `LibraryItem`; `Student` and `Faculty` extend `User`. |
| **Polymorphism** | Overridden `calculateFine()`, `getMaxLimit()`, `displayDetails()`, and `toFileString()` methods. |
| **Collections** | `LinkedHashMap` (ordered catalog/users), `HashMap` (fast loan lookups), `Queue` / `LinkedList` (FIFO waitlists). |
| **File I/O** | `PrintWriter`, `FileWriter`, and `Scanner` for CSV-style `.txt` persistence. |

---

## Project Structure

```text
├── LibrarySystem.java   # Complete source code (Models, Manager, and CLI Menu)
├── catalog.txt          # Auto-generated file storing books, magazines, and waitlists
├── users.txt            # Auto-generated file storing registered students and faculty
└── loans.txt            # Auto-generated file tracking active loans and due dates
```

---

## How to Run

### 1. Local Machine (Terminal / VS Code / IntelliJ)
1. Ensure **Java JDK 8 or higher** is installed (`java -version`).
2. Save the source code as `LibrarySystem.java` *(remove `%%writefile LibrarySystem.java` from line 1 if present)*.
3. Compile and run:
   ```bash
   javac LibrarySystem.java
   java LibrarySystem
   ```

### 2. Google Colab / Jupyter Notebook
1. Paste the code (with `%%writefile LibrarySystem.java` on line 1) into a cell and run it.
2. In the next cell, compile and execute:
   ```bash
   !javac LibrarySystem.java && java LibrarySystem
   ```

---

## Default Sample Data
On first run, if no `.txt` files exist, the system automatically initializes:
- **Items:** `B101` (*Clean Code*), `B102` (*Effective Java*), `M201` (*IEEE Spectrum*)
- **Users:** `S01` (*Aarav* - Student), `S02` (*Diya* - Student), `F01` (*Dr. Sharma* - Faculty)
