# Student-Database-Part-1

A PostgreSQL relational database and Bash data-loading script built for the **Learn SQL by Building a Student Database: Part 1** module from the freeCodeCamp Relational Databases curriculum.

## Repository Contents

| File | Description |
| :--- | :--- |
| `insert_data.sh` | Bash script that resets and populates the database tables from the CSV files using `psql`. |
| `students.sql` | SQL dump generated with `pg_dump` containing the schema and data needed to rebuild the database. |
| `courses.csv` | Source CSV data for `courses` (`course`, `major`). |
| `students.csv` | Source CSV data for `students` (`first_name`, `last_name`, `major`, `gpa`). |
| `.gitattributes` | Enforces `LF` line endings for `.sh` scripts across platforms. |

## Database Structure Example

```
students=> \d students
                                          Table "public.students"
   Column   |         Type          | Collation | Nullable |                   Default
------------+-----------------------+-----------+----------+-----------------------------------------------
 student_id | integer               |           | not null | nextval('students_student_id_seq'::regclass)
 first_name | character varying(50) |           | not null |
 last_name  | character varying(50) |           | not null |
 major_id   | integer               |           |          |
 gpa        | numeric(2,1)          |           |          |
Indexes:
    "students_pkey" PRIMARY KEY, btree (student_id)
Foreign-key constraints:
    "students_major_id_fkey" FOREIGN KEY (major_id) REFERENCES majors(major_id)
```

## Prerequisites

- **PostgreSQL** (`psql` and `pg_dump`) installed and running.
- A **Bash** environment (Linux, macOS, WSL, or Git Bash on Windows).
- **Git** installed to clone the repository.

## Installation & Usage

1. Clone the repository and navigate into the project folder:
   
   ```bash
   git clone https://github.com/Flogdhooft/Student-Database-Part-1.git
   cd Student-Database-Part-1
   ```
2. Restore the `students` database from the SQL dump (make sure the `freecodecamp` role exists in PostgreSQL):
   
   ```bash
   psql -U postgres < students.sql
   ```

3. Make `insert_data.sh` executable and run it:
   
   ```bash
   chmod +x insert_data.sh
   ./insert_data.sh
   ```
