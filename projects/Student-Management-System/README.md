# Student Management System

A menu-driven Student Management System built with Python. The application supports student record management, marks entry, result generation, class reporting, and local JSON-based data storage.

## Features

- Add student records with input validation and unique student IDs.
- View all student records.
- Search students by ID, name, city, or course.
- Update student details and delete records with confirmation.
- Enter marks for Python, SQL, Excel, Power BI, and Statistics.
- Generate an individual student's total, percentage, and pass/fail status.
- Generate a class report with average, highest, and lowest percentages.
- Display a class summary of student counts, cities, courses, and genders.
- Save and load records using a JSON file.

## Project Structure

```text
Student-Management-System/
├── main.py
├── student.py
├── validators.py
├── result.py
├── report.py
├── file_manager.py
└── README.md
```

## Requirements

- Python 3.x
- No third-party packages are required.

## How to Run

1. Download or clone this repository.
2. Open a terminal in the `Student-Management-System` folder.
3. Run:

```bash
python main.py
```

## Data Storage

Choose **Save Data** from the application menu to save student records to `data/students.txt` in JSON format. Choose **Load Data** to load saved records. The data file is created locally when the application saves records.

## Notes

- Student records are stored locally; this project does not use a database server.
- The application is a command-line Python project.
