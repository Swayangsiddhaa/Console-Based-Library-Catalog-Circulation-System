
Object-Oriented Library Management System (Java)

A console-based Library Catalog & Circulation System built in Java to demonstrate core Object-Oriented Programming (OOP) principles, clean interface design, and in-memory data management using the Java Collections Framework.

Key Features

• Catalog Management: Add new books and view all available or issued books and magazines in a formatted table.
• Circulation Tracking: Issue items to students and process returns while preventing duplicate checkouts.
• Pre-loaded Sample Data: Initializes with sample books and magazines for immediate testing.
• Input Validation: Handles invalid menu inputs and non-existent item IDs gracefully.

OOP Concepts & Java Features Demonstrated

1. Abstraction: LibraryItem is an abstract base class defining the blueprint and common attributes for all library assets, enforcing the displayDetails() contract on subclasses.
2. Encapsulation: Fields (itemId, title, isIssued, etc.) are marked private and accessed strictly through controlled getter and setter methods.
3. Inheritance: Book and Magazine extend LibraryItem, reusing parent properties via super() while adding specialized fields (author, genre, issueNumber).
4. Polymorphism:
	• Compile-Time / Overriding: Book and Magazine override displayDetails() to format output specific to their item type.
	• Runtime (Dynamic Method Dispatch): LibraryManager iterates over LibraryItem references and dynamically invokes the appropriate subclass displayDetails() method at runtime.
5. Interfaces & Loose Coupling: LibraryOperations defines the service contract implemented by LibraryManager, allowing Main to interact via a polymorphic interface reference.
6. Collections Framework: Uses HashMap<String, LibraryItem> and HashMap<String, String> for O(1) average-time lookup of catalog items and student issue records.

Project Structure

text
├── LibraryManagementOOP.java   # Complete source code (Models, Interface, Service, and Main CLI)
└── README.md                   # Project documentation
Use code with caution.

How to Compile and Run


Prerequisites

• Java Development Kit (JDK) 8 or higher installed.

Steps

1. Open your terminal or command prompt in the project directory.
2. Compile the Java source file:bash
javac LibraryManagementOOP.java
Use code with caution.
3. Run the compiled program:bash
java LibraryManagementOOP
Use code with caution.

Sample Output

text
-> Added: Clean Code
-> Added: Effective Java
-> Added: IEEE Spectrum

=== LIBRARY MANAGEMENT SYSTEM (OOP) ===
1. View All Books & Magazines
2. Add New Book
3. Issue Item to Student
4. Return Item
5. Exit
Enter choice (1-5): 1

--- LIBRARY CATALOG ---
[Book] ID: B101  | Title: Clean Code             | Author: Robert Martin   | Genre: Programming | Status: Available
[Book] ID: B102  | Title: Effective Java         | Author: Joshua Bloch    | Genre: Programming | Status: Available
[Mag ] ID: M201  | Title: IEEE Spectrum          | Issue #: 42             | Status: Available
Use code with caution.
Would you like me to also generate a single downloadable .zip package containing both LibraryManagementOOP.java and README.md in case the Cognizant portal asks for a zipped project folder?
Console-Based Library Catalog & Circulation System

This is the name
4:00 PM
Got it! Here is your updated README.md using Console-Based Library Catalog & Circulation System as the official title.
README.md

Console-Based Library Catalog & Circulation System

A Java-based Console-Based Library Catalog & Circulation System built to demonstrate core Object-Oriented Programming (OOP) principles, clean interface design, and in-memory data management using the Java Collections Framework.

Key Features

• Catalog Management: Add new books and view all available or issued books and magazines in a formatted table.
• Circulation Tracking: Issue items to students and process returns while preventing duplicate checkouts.
• Pre-loaded Sample Data: Initializes with sample books and magazines for immediate testing.
• Input Validation: Handles invalid menu inputs and non-existent item IDs gracefully.

OOP Concepts & Java Features Demonstrated

1. Abstraction: LibraryItem is an abstract base class defining the blueprint and common attributes for all library assets, enforcing the displayDetails() contract on subclasses.
2. Encapsulation: Fields (itemId, title, isIssued, etc.) are marked private and accessed strictly through controlled getter and setter methods.
3. Inheritance: Book and Magazine extend LibraryItem, reusing parent properties via super() while adding specialized fields (author, genre, issueNumber).
4. Polymorphism:
	• Method Overriding: Book and Magazine override displayDetails() to format output specific to their item type.
	• Runtime Polymorphism (Dynamic Method Dispatch): LibraryManager iterates over LibraryItem references and dynamically invokes the appropriate subclass displayDetails() method at runtime.
5. Interfaces & Loose Coupling: LibraryOperations defines the service contract implemented by LibraryManager, allowing LibraryManagementOOP to interact via a polymorphic interface reference.
6. Collections Framework: Uses HashMap<String, LibraryItem> and HashMap<String, String> for fast O(1) average-time lookup of catalog items and student issue records.

Project Structure

text
├── LibraryManagementOOP.java   # Complete source code (Models, Interface, Service, and Main CLI)
└── README.md                   # Project documentation
