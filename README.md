# BOOK MANAGEMENT SYSTEM

## Project Description
The **Book Management System** is a console-based, menu-driven application developed in the **C programming language**. It is designed to streamline bookstore operations by allowing users to manage book records effectively through a simple interface. The system is specifically branded as the **"CROSSWORD BOOKSTORE"**.

## Key Features
The system provides five primary functionalities:
1.  **ADD BOOK:** Input new book details including **ID, Name, Author, and Price**.
2.  **DISPLAY BOOK:** View a complete list of all stored book records.
3.  **SEARCH BOOK:** Locate a specific book's details by entering its **unique ID**.
4.  **DELETE BOOK:** Remove a book from the record based on its ID.
5.  **EXIT:** Safely close the application with a goodbye message.

## Technical Specifications
*   **Data Structure:** The system utilises a `struct` named `book` to store mixed data types, including integers for IDs and prices, and character arrays for names and authors.
*   **Storage Capacity:** Data is managed using an **array of structures** with a fixed capacity of **20 books**.
*   **String Manipulation:** The program uses the `strcpy` function from the `string.h` library to handle the assignment of book and author names.
*   **Array Management:** When a record is deleted, the system uses a nested loop to **shift subsequent elements** forward, ensuring there are no empty gaps in the data array.
*   **Control Flow:** A `while` loop maintains the menu visibility, while a `switch-case` statement processes the user's menu selection.

## Data Fields
Each book record contains the following information:
*   **Book ID:** Unique integer identifier.
*   **Name:** Title of the book (up to 30 characters).
*   **Author:** Name of the author (up to 30 characters).
*   **Price:** The cost of the book.
*   **Quantity:** Although defined in the structure, the primary operations focus on price and identification.

***
