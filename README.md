# Student Attendance System

A console-based attendance management system written in C++ for tracking student attendance records.

## Features

- **Teacher Dashboard** (password-protected): add students, mark attendance, view all records
- **Student Dashboard**: view personal attendance records by name
- Supports up to 100 students and 30 attendance records per student

## Getting Started

### Prerequisites

- A C++ compiler (g++, clang++, or MSVC)
- C++11 or later

### Compile & Run

```bash
g++ -o attendance main.cpp
./attendance
```

On Windows:
```bash
g++ -o attendance.exe main.cpp
attendance.exe
```

## Usage

On launch, you'll see the main menu:

```
--- Attendance System Main Menu ---
1. Teacher Dashboard
2. Student Dashboard
3. Exit
```

### Teacher Dashboard

Default password: `admin123`

| Option | Action |
|--------|--------|
| 1 | Add a new student |
| 2 | Mark attendance for all students on a given date |
| 3 | Display all attendance records |
| 4 | Logout |

**Date format:** `dd-mm-yyyy` (e.g., `26-04-2026`)  
**Attendance input:** `P` for Present, `A` for Absent

### Student Dashboard

Enter your full name (case-sensitive) to view your attendance history.

## Limitations

- Data is not persisted — all records are lost when the program exits
- Maximum 100 students, 30 records per student (compile-time constants)
- Student name lookup is case-sensitive and requires an exact match
- Password is hardcoded in plain text

## Project Structure

```
main.cpp    # All source code (single file)
```

## Known Issues

- No file I/O: restarting the program clears all data
- Admin password (`admin123`) is stored in plain text in the source code — change before use
- Student search uses linear recursion; performance degrades with large student counts

# Author
Brian Ngarega