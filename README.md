# User Info Submission Form

A simple web form built with Python, [Streamlit](https://streamlit.io/), and [PyMySQL](https://pymysql.readthedocs.io/) to submit student grade and name records into a MySQL database.

## Features

- Streamlit form (`user_form`) with `grade` and `name` text inputs.
- Connects to a local MySQL database (`manthanstudent`) via `pymysql`.
- Inserts submitted records into the `result` table (`rgrade`, `rname`) and displays success, warning, or error feedback.

## Project Structure

```text
user_info_submission_form/
├── main.py            # Streamlit form and MySQL insertion logic
├── requirements.txt   # Python dependencies
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

## Database Setup

Ensure you have a MySQL server running locally with a `manthanstudent` database and a `result` table containing `rgrade` and `rname` columns:

```sql
CREATE DATABASE IF NOT EXISTS manthanstudent;
USE manthanstudent;

CREATE TABLE IF NOT EXISTS result (
    rgrade VARCHAR(50),
    rname VARCHAR(100)
);
```

Update the MySQL connection settings (`host`, `user`, `password`, `database`) in `get_connection()` inside `main.py` to match your environment.

## Getting Started

### Prerequisites

- Python 3.8 or higher
- MySQL server (e.g., MySQL, WAMP, or XAMPP)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/manthandchauhan109-arch/user_info_submission_form.git
   cd user_info_submission_form
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the Streamlit app:
   ```bash
   streamlit run main.py
   ```
