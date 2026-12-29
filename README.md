# 📚 File-Based Library Management System

A C++ console-based Library Management System developed collaboratively as a team project for the **File Organization** course.

The system manages Books and Authors using binary file handling, Primary and Secondary Indexing, and file-space management techniques.

The project focuses on understanding how records are stored, accessed, updated, and deleted efficiently at the file level.

## 🚀 Features

The system provides the following operations for both Books and Authors:

- Add new records.
- Display all records.
- Display the top 5 records by ID.
- Search records by ID.
- Search records by title or author name.
- Update existing records by ID or name.
- Delete records by ID or name.

Additional file organization features:

- Variable-length binary records.
- Primary Indexing based on record IDs.
- Secondary Indexing based on book titles and author names.
- Avail List for managing deleted record spaces.
- First Fit strategy for reusing available storage space.

## ⚙️ How It Works

### 1. Binary File Storage

Records are stored in binary files using variable-length record structures.

Instead of allocating a fixed amount of space for every record, the system stores field lengths alongside the actual data, helping manage storage more efficiently.

### 2. Primary Indexing

The Primary Index maps each record's unique ID to its corresponding file offset.

- Index entries are maintained in sorted order.
- Binary Search is used to locate records by ID.
- This allows records to be accessed without scanning the entire data file.

### 3. Secondary Indexing

The Secondary Index maps searchable string keys to their corresponding record IDs.

- Book titles are used for book searches.
- Author names are used for author searches.

This provides an additional way to retrieve records without relying only on their IDs.

### 4. Deletion – Avail List

Deleted records are not necessarily removed physically from the file.

Instead, their storage spaces are tracked through an Avail List, which maintains information about available spaces for future reuse.

### 5. Insertion – First Fit Strategy

When a new record is inserted, the system searches the Avail List for the first available space large enough to hold the new record.

- If a suitable space is found, it is reused.
- Otherwise, the new record is appended to the end of the file.

This approach helps reduce wasted storage space.

## 🛠️ Technologies & Concepts

- C++
- Object-Oriented Programming
- Binary File Handling
- File Organization
- Primary and Secondary Indexing
- Binary Search
- Variable-Length Records
- Avail List
- First Fit Allocation Strategy
- Data Structures

## 📁 Project Structure

```text
File-Based-Library-Management-System/
│
├── Author.cpp
├── Author.h
├── Authors.txt
│
├── Book.cpp
├── Book.h
├── Books.txt
│
├── primaryindex.cpp
├── primaryindex.h
│
├── secondaryindex.cpp
├── secondaryindex.h
│
├── librarysystem_fileorg.cpp
├── librarysystem_fileorg.slnx
│
├── librarysystem_fileorg.vcxproj
├── librarysystem_fileorg.vcxproj.filters
│
└── README.md
```

## ▶️ Build & Run

**Requirements:**
- Windows
- Visual Studio 2026
- C++ Desktop Development workload

**Steps:**

1. Clone the repository:

   ```bash
   git clone https://github.com/mohamedyasserabdullah/File-Based-Library-Management-System.git
   ```

2. Open `librarysystem_fileorg.slnx` in Visual Studio 2026.

3. Build the solution.

4. Run the application.

**Note:** The project uses binary data files and index files. Run the application using the appropriate working directory so that the data files can be accessed correctly.

## 👨‍💻 My Role & Contributions

I worked on this project as the **Team Leader**, taking responsibility for both team coordination and technical contributions.

My contributions included:

- Organizing the team and distributing tasks among team members.
- Designing the Primary Index and Secondary Index structures.
- Designing the First Fit strategy for reusing deleted record spaces.
- Implementing core operations, including adding and deleting records.
- Supporting team members and helping resolve technical issues throughout development.

## 🤝 Team Members

This project was developed through teamwork and collaboration.

- **Mohamed Yasser Moftah** – Team Leader
- [Mayada Shaban] [https://github.com/mayadashaban]
- [Hala Hossam]   [https://github.com/halahossam22]

## 🎓 Project Context

Developed as part of the File Organization course at the Faculty of Computers and Artificial Intelligence, Fayoum University.

The project provided practical experience in binary file processing, indexing techniques, record management, and efficient storage-space reuse.
