# Student-Database-Part-1

A PostgreSQL relational database and Bash data-loading script built for the **Learn SQL by Building a Student Database: Part 1** module from the freeCodeCamp Relational Databases curriculum.

## Repository Contents

| File | Description |
| :--- | :--- |
| `insert_data.sh` | Bash script that resets and populates the database tables from the CSV files using `psql`. |
| `students.sql` | SQL dump generated with `pg_dump` containing the schema and data needed to rebuild the database. |
| `courses.csv` | Source CSV data for courses (`course`, `major`). |
| `students.csv` | Source CSV data for students (`first_name`, `last_name`, `major`, `gpa`). |
| `.gitattributes` | Enforces `LF` line endings for `.sh` scripts across platforms. |

## Prerequisites

- **PostgreSQL** (`psql` and `pg_dump`) installed and running.
- A **Bash** environment:
  - **Linux / macOS :** Available natively in your default terminal.
  - **Windows :** Use **WSL (Ubuntu)** or **Git Bash** (included with Git for Windows). Native `cmd.exe` and PowerShell do not execute `.sh` scripts directly.
- **Git** installed to clone the repository.

## Installation

1. **Clone the repository and navigate into the project folder :**
   ```bash
   git clone https://github.com/Flogdhooft/Student-Database-Part-1.git
   cd Student-Database-Part-1
   ```
2. Restore the `students` database from the SQL dump :
   ```bash
   psql -U postgres < students.sql
   ```
   Note: Ensure the `freecodecamp` role exists in PostgreSQL before restoring, or adjust the username/role in `students.sql` to match your local setup.

3. Make `insert_data.sh` executable and run it :
   ```bash
   chmod +x insert_data.sh
   ./insert_data.sh
   ```
