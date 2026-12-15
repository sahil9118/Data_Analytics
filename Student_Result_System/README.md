# Student Result Management System

A desktop GUI application built with Python (`tkinter`) and SQLite (`sqlite3`) for managing courses, students, and academic results.

## Features

- **User Authentication**: Registration (`register.py`) and login (`login.py`) backed by SQLite.
- **Dashboard (`dashboard.py`)**: Central hub displaying summary counts and navigation to all modules.
- **Course Management (`course.py`)**: Add, update, delete, and search courses with duration, charges, and description.
- **Student Management (`student.py`)**: Manage student records including roll number, contact details, course enrollment, and address.
- **Result Management (`result.py`)**: Add and calculate student marks and percentages.
- **Result Reports (`report.py`)**: Search and view student result reports by roll number, or delete result entries.

## Project Structure

```text
Student_Result_System/
├── create_db.py        # Initializes SQLite database (rms.db) and tables
├── login.py            # User login window
├── register.py         # User registration window
├── dashboard.py        # Main application dashboard
├── course.py           # Course management module
├── student.py          # Student management module
├── result.py           # Result entry module
├── report.py           # Result report & search module
├── requirements.txt    # Python dependencies
├── rms.db              # SQLite database
└── images/             # UI icons and assets
```

## Prerequisites

- Python 3.x
- `tkinter` (included with standard Python installations)
- `Pillow` (`>=9.0.0`)

## Setup & Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/sahil9118/Data_Analytics.git
   cd Data_Analytics
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Initialize the database (if `rms.db` is not already present or needs setup):
   ```bash
   python create_db.py
   ```

4. Run the application:
   ```bash
   python login.py
   ```
   *(Or run `python dashboard.py` directly if bypassing login.)*
